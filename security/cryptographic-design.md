# Cryptographic design

This document lists every algorithm, key and encrypted store in Dossier and how they fit together. It describes the iPhone and Android apps at 2.2.1 (iPhone build 24, Android version code 17), HQ Server 2.2.1 and NexomCore's relay as updated on 20 December 2026 (closing a mailbox). Byte-level formats of requests and envelopes are in [protocol-specification.md](protocol-specification.md); fixed inputs and outputs are in [test-vectors.md](test-vectors.md); what each party can learn is in [threat-model.md](threat-model.md).

All of Dossier's cryptography is in one engine, written in Rust, shared by the iPhone and Android apps and by HQ Server on every platform. The platform apps add only the wrapping of their secret stores at rest (see [Data at rest on phones](#data-at-rest-on-phones)). The relay is a separate, small server; it verifies signatures and hashes but holds no key that opens anything.

Conventions: `‖` is concatenation. Text labels are UTF-8 without a terminator. "HKDF" is HKDF-SHA-256; "no salt" means HKDF's default (a zero-filled salt). IDs are UUIDs; where an ID is written in a label it is the uppercase hyphenated form unless stated. Times bound into seals are seconds since 1970 written as decimal text.

## Contents

1. [Primitives](#primitives)
2. [Keys](#keys)
3. [The secure channel to HQ Server](#the-secure-channel-to-hq-server)
4. [Pairing, moving to a new phone, and recovery](#pairing-moving-to-a-new-phone-and-recovery)
5. [End-to-end messages](#end-to-end-messages)
6. [Hidden notices in the message body (2.1.0, 2.1.1, 2.2.0)](#hidden-notices-in-the-message-body)
7. [Contacts outside a team](#contacts-outside-a-team)
8. [The relay](#the-relay)
9. [Notes, passwords and files](#notes-passwords-and-files)
10. [Data at rest on HQ Server](#data-at-rest-on-hq-server)
11. [Data at rest on phones](#data-at-rest-on-phones)
12. [Backups](#backups)
13. [Key rotation](#key-rotation)
14. [Who can decrypt what](#who-can-decrypt-what)
15. [Changes by version](#changes-by-version)

## Primitives

No custom primitive is used. The engine uses RustCrypto and dalek libraries.

| Purpose | Algorithm | Library (version in 2.2.1, unchanged from 2.2.0) | Parameters |
| --- | --- | --- | --- |
| Authenticated encryption | ChaCha20-Poly1305 (RFC 8439) | `chacha20poly1305` 0.10.1 | 256-bit key, 96-bit nonce, 128-bit tag, with associated data. Nonces are random per seal unless a counter or a KDF gives them (channel frames, file chunks, ratchet and sender-key messages), or the key is used only once (a sealed contact or team envelope, nonce zero) |
| Key agreement | X25519 | `x25519-dalek` 2.0.1 | Every Diffie-Hellman output is checked to be contributory; an all-zero result is refused |
| Post-quantum KEM | ML-KEM-768 (FIPS 203) | `ml-kem` 0.2.3 | Public key 1,184 bytes, ciphertext 1,088, shared secret 32; private keys kept as the 64-byte seed `d ‖ z` |
| Signatures | Ed25519 | `ed25519-dalek` 2.2.0 | Identities, prekeys, sender keys, relay requests, answers to a request for keys (2.1.1) |
| Password-authenticated key exchange | SPAKE2, Ed25519 group | `spake2` 0.4.0 | Adding a contact |
| Key derivation | HKDF-SHA-256 | `hkdf` 0.12.4 | Labels listed per use |
| MAC | HMAC-SHA-256 | `hmac` 0.12.1 | Double Ratchet and Sender Key chain steps; team deposit tokens (2.2.0) |
| Hashing | SHA-256; SHA-512 | `sha2` 0.10.9 | Transcripts, IDs, verifiers, token hashes; SHA-512 only for safety numbers |
| Passphrase stretching | PBKDF2-HMAC-SHA-256 | `pbkdf2` 0.12.2 | 600,000 rounds; only for HQ Server's recovery key and its optional key-file passphrase |
| Two-factor codes | TOTP (RFC 6238), HMAC-SHA-1/256/512 | `sha1`, `sha2`, `hmac` | Generating codes the person stores; not used for Dossier's own security |
| Randomness | Operating system CSPRNG | `rand_core` `OsRng` | Keys, nonces, tokens, codes |

A "sealed box" is `nonce (12) ‖ ciphertext ‖ tag (16)`. Secret values are held in zeroizing buffers in the engine's memory.

On the phones, the platform key stores add AES-256-GCM: Android Keystore (hardware-backed, StrongBox when the phone has one) and, on iPhone, CryptoKit with a key kept in the Keychain.

## Keys

### HQ Server's long-term keys

| Key | Type | Made | Opens or proves | Leaves HQ Server |
| --- | --- | --- | --- | --- |
| Vault key | 256-bit symmetric | Random, at first start | HQ Server's file index and stored files, its message store, agents' item backups, marks, contacts, photos; parent of the HQ Server notes key and message cache key | Only inside the HQ Server recovery key |
| HQ Server identity key | X25519 | Random, at first start | HQ Server's side of every channel; copies sealed for HQ Server; parent of the state key, cards key, HQ Server messaging identity, HQ Server ML-KEM key and (2.2.0) the team deposit token key; HQ Server's peer ID is derived from it | Public half in pairing codes; private half only in the recovery key |
| Relay identity | Ed25519 seed | Random, at first start | Signs HQ Server in to relays and accepts sessions; its relay ID is base64url(SHA-256(public key)) | Public half to relays; private half only in the recovery key |
| HQ Server prekeys | X25519 ring and ML-KEM-768 ring | Random, weekly | HQ Server's signed prekeys | Public halves in its bundle |
| HQ Server sender key | 32-byte chain key, Ed25519 signing seed, random 32-bit key ID | Random; replaced when an agent it was given to is removed | HQ Server's broadcasts to every agent | Chain key and public signing key, to each agent inside a ratcheted message |
| HQ Server messaging state | — | — | HQ Server's ratchet sessions, pins, held messages | Never |
| Rollback counters | Not secret | — | Detects older copies of stores | Never |

### A phone's keys

| Key | Type | Made | Opens or proves | Leaves the phone |
| --- | --- | --- | --- | --- |
| Device key | X25519 | Random at setup; replaced every 90 days or on request | The phone's side of the channel to HQ Server; protocol 1 messages; parent of the team mailbox key | Public half to HQ Server, which lists it to its agents |
| Replaced device keys | X25519 | At each replacement | Opening protocol 1 messages sealed before; up to 10 kept | Never |
| Identity | Ed25519 seed ‖ X25519 private key (64 bytes) | Random at setup | Who the agent is to other agents and to contacts; signs prekeys and answers to a request for keys; its X25519 half opens contact envelopes (2.1.1) and team envelopes (2.2.0) sealed to it | Public half (64 bytes) in its bundle and contact card; private half only in a move package or backup file |
| X25519 prekeys | Ring | Weekly | The signed prekey (and, for older peers, the protocol 1 message key) | Public half in its bundle. From 2.1.1 a key given to a contact (in a card or a notice) is kept as long as the agent is (see [Key rotation](#key-rotation)) |
| ML-KEM-768 prekeys | Ring of seeds | Weekly | The signed post-quantum prekey | Public half in its bundle; kept like the X25519 prekey once given to a contact |
| Agent key | 256-bit symmetric | Random at setup | Parent of the owner key: notes, passwords, codes, contacts, marks, classified file entries | Wrapped by the Recovery Code on HQ Server; inside a move code or backup file, sealed |
| Phone vault key (2.0.0) | 256-bit symmetric | Random | The index of the agent's files and photos kept on the phone | Only in a backup file |
| Contact mailbox seed (2.0.0) | 32 random bytes, used as an Ed25519 seed | Random | The agent's mailbox for contacts on its relay | Public key in its contact card; seed only in a move package or backup file |
| Deposit tokens (2.0.0) | 32 random bytes per contact, each way | At the invite exchange | Permission to deposit into a contact's mailbox | The token this phone made, to that one contact (in its card); its SHA-256, to this phone's relay |
| Team deposit tokens (2.2.0) | 32 bytes per ordered pair of agents, derived by HQ Server | Not made by the phone: HQ Server lists them | Permission to deposit into a teammate's relay mailbox | Received from HQ Server: the token for writing to each teammate, and the SHA-256 of each teammate's token for writing here, which it registers with its relay |
| Recovery Code secret | 16 random bytes | When the person turns recovery on | See [Recovery Code](#recovery-code) | Shown once to the person. Kept on the phone only when there is no HQ Server, to seal backup files |
| Messaging state | — | — | Kept messages, ratchet sessions, pins, held messages, sender keys received | Only inside a move package or backup file |

### Derived keys

All HKDF-SHA-256, 32 bytes unless stated.

| Key | Input key material | Salt | Info label |
| --- | --- | --- | --- |
| Owner key | Agent key | none | `dossier items v1` |
| Team mailbox key (Ed25519 seed) | Device key (private) | none | `dossier mailbox signing v1` |
| State key | HQ Server identity key (private) | none | `dossier device list v1` |
| Cards key | HQ Server identity key (private) | none | `dossier agent cards v1` |
| HQ Server messaging identity (64 bytes: Ed25519 seed ‖ X25519) | HQ Server identity key (private) | none | `dossier hq messaging identity v1` |
| HQ Server ML-KEM-768 seed (64 bytes) | HQ Server identity key (private) | none | `dossier hq kem v1` |
| HQ Server notes key | Vault key | none | `dossier hq notes v1` |
| HQ Server message cache key | Vault key | none | `dossier hq message cache v1` |
| Store subkey | That store's key | none | `dossier store v2\|<store name>` |
| Channel keys, one per direction | See [the secure channel](#the-secure-channel-to-hq-server) | Transcript hash | `dossier vault device->server`, `dossier vault server->device` |
| HQ Server copy key (classical) | X25519(ephemeral, HQ Server) | ephemeral public ‖ HQ Server public | `dossier share with hq v1` |
| HQ Server copy key (hybrid) | X25519(ephemeral, HQ Server) ‖ ML-KEM-768 secret | ephemeral public ‖ HQ Server public | `dossier share with hq v2` |
| PQXDH secret | `0xFF`×32 ‖ DH1 ‖ DH2 ‖ DH3 ‖ ML-KEM secret | 32 zero bytes | `DOSSIER_PQXDH_CURVE25519_SHA-256_ML-KEM-768` |
| Root key ‖ chain key (64 bytes) | Ratchet DH output | Current root key | `dossier ratchet v1` |
| Ratchet message key ‖ nonce (44 bytes) | Message key | 32 zero bytes | `dossier message keys v1` |
| Sender-key message key ‖ nonce (44 bytes) | Message key | 32 zero bytes | `dossier sender key v1` |
| Protocol 1 copy key, no prekey | X25519(e, R) ‖ X25519(S, R) | SHA-256(E ‖ S ‖ R) | `dossier message v1` |
| Protocol 1 copy key, with prekey | X25519(e, P) ‖ X25519(e, R) ‖ X25519(S, R) | SHA-256(E ‖ S ‖ R ‖ P) | `dossier message v2` |
| Recovery proof; recovery wrap key | Recovery Code secret | `dossier agent recovery v1` | `proof`; `wrap` |
| Contact invite key | SPAKE2 shared key | The invite's slot ID (text) | `dossier contact invite v1` |
| Contact card keys, one per direction | Contact invite key, used directly as the HKDF pseudorandom key | — | `inviter card`; `guest card` |
| Backup file key | Recovery Code secret | The file's 16-byte salt | `dossier backup file v1` ‖ the file's 41-byte header |
| Sealed contact envelope key (2.1.1) | X25519(ephemeral, recipient's identity X25519 key) | ephemeral public ‖ recipient's identity X25519 public | `Dossier contact envelope 1` (capital D) |
| Sealed team envelope key (2.2.0) | X25519(ephemeral, recipient's identity X25519 key) | ephemeral public ‖ recipient's identity X25519 public | `Dossier team envelope 1` (capital D) |
| Team deposit token key (2.2.0) | HQ Server identity key (private) | none | `dossier team deposit tokens v1` |

The label `dossier message v2` belongs to protocol 1's prekey form, not to protocol 2.

Passphrase-based keys (not HKDF): HQ Server's recovery key and, optionally, each of its key files, are locked with PBKDF2-HMAC-SHA-256 over the passphrase with a random 16-byte salt and 600,000 rounds.

### Short-lived secrets

| Secret | Size | Lifetime |
| --- | --- | --- |
| Pairing token | 32 random bytes | 10 minutes, single use; a new code cancels the old; 5 wrong Recovery Code tries void it |
| Move token and move key | 32 random bytes each, made by HQ Server | 5 minutes, single use |
| Move package key | 32 random bytes, made by the old phone | Only inside the move code |
| Channel ML-KEM key | One ML-KEM-768 key pair | One connection |
| Invite slot | 16 random bytes | 1 minute for a QR invite, 10 for a link invite (from iPhone 2.0.2 and Android 2.0.1), then 5 minutes for the exchange |
| QR invite secret; link invite code | 32 random bytes; 6 decimal digits (from 2.1.1 every code equally likely) | One invite |
| Guest secret | 32 random bytes | One invite (the relay keeps its hash to know the guest) |
| File key in a message | 32 random bytes | As long as the message |
| File fetch token (contacts) | 32 random bytes | Until the file is fetched (once) or 30 days |
| Sealed envelope ephemeral key (2.1.1; team envelopes 2.2.0) | X25519 | One envelope |
| Nonce of a request for keys (2.1.1) | 32 random bytes | Until that contact answers it; the same nonce is sent with every repeat of the request |

### Hierarchy

```text
HQ Server identity key (X25519)
  ├─ state key ───────────────────── device list, revoked keys, removed agents, groups, message files index
  ├─ cards key ───────────────────── contact cards
  ├─ HQ Server messaging identity ── protocol 2 with agents
  ├─ HQ Server ML-KEM-768 key ────── hybrid copies sealed for HQ Server
  ├─ team deposit token key ──────── a token per ordered pair of agents (2.2.0)
  └─ (itself) ────────────────────── channels; protocol 1; classical copies sealed for HQ Server
Vault key
  ├─ store subkeys ───────────────── file index, messages, item backups, marks, contacts
  ├─ HQ Server notes key ─────────── HQ Server's own notes
  ├─ message cache key ───────────── HQ Server's decrypted conversations
  ├─ photos subkey ───────────────── agent photos
  └─ (itself) ────────────────────── stored file chunks
Relay identity (Ed25519) ─────────── relay sign-in, sessions, HQ Server's GIF searches

Agent key ── owner key ───────────── notes, passwords, codes, contacts, marks, classified file entries
Device key
  ├─ (itself) ────────────────────── channel to HQ Server; protocol 1
  └─ team mailbox key (Ed25519)
Identity (Ed25519 + X25519) ── signs prekeys ── PQXDH ── Double Ratchet sessions (team and contacts)
  ├─ X25519 half ─────────────────── opens contact (2.1.1) and team (2.2.0) envelopes sealed to it
  └─ Ed25519 half ────────────────── signs answers to a request for keys (2.1.1)
Contact mailbox seed (Ed25519) ───── contacts' mailbox; invite slots; mute requests; contacts' GIF searches
Recovery Code secret
  ├─ proof and wrap key ──────────── with HQ Server
  └─ backup file key ─────────────── without HQ Server
```

## The secure channel to HQ Server

Every connection between a phone and HQ Server runs one mutually authenticated handshake, on every route: the local network, a VPN, or a relay. Through a relay, the phone opens a WebSocket over TLS and the same handshake runs inside it, so the relay sees only ciphertext.

The handshake mixes an ephemeral X25519 exchange (forward secrecy) with a static-static exchange (authentication). The current form, DSV2, adds ML-KEM-768.

**DSV2:**

1. Phone → HQ Server: `"DSV2"` ‖ device static public (32) ‖ device ephemeral public (32) ‖ a fresh ML-KEM-768 public key (1,184). 1,252 bytes.
2. HQ Server → phone: `"DSV2"` ‖ HQ Server ephemeral public (32) ‖ ML-KEM-768 ciphertext (1,088). 1,124 bytes.
3. HQ Server → phone: the first sealed frame, the text `dossier-vault-ready`. The phone refuses the connection unless it opens: only the holder of the HQ Server identity key from the pairing code can produce it.
4. HQ Server checks the device's static key: an unknown key may only pair or restore with a valid code; a revoked key is told so; while HQ Server's device list or revoked keys have been rolled back to an older copy, every device is refused until the owner confirms.

```text
salt  = SHA-256("DSV2" ‖ Ds ‖ De ‖ Hs ‖ He ‖ kem_public ‖ kem_ciphertext)
ikm   = X25519(De, He) ‖ X25519(Ds, Hs) ‖ ML-KEM shared secret
k_d→h = HKDF(salt, ikm, "dossier vault device->server")
k_h→d = HKDF(salt, ikm, "dossier vault server->device")
```

The KEM key and ciphertext are in the transcript, so neither can be replaced or stripped. A changed ciphertext gives a different ML-KEM secret (ML-KEM decapsulation does not fail; it returns an unrelated secret), so the confirmation frame does not open.

**DSV1** is the same without the KEM: a 68-byte hello and 36-byte reply, salt = SHA-256(`"DSV1"` ‖ Ds ‖ De ‖ Hs ‖ He), ikm = X25519(De, He) ‖ X25519(Ds, Hs). HQ Server accepts both. A phone uses DSV2 when its pairing code says so (every code from a current HQ Server does) or once HQ Server's peer list says it speaks protocol 2, and from then on it refuses a DSV1 reply.

**Frames:** ChaCha20-Poly1305 under the direction's key; nonce = 4 zero bytes ‖ 64-bit big-endian counter, from 0 in each direction; on the wire `u32 length ‖ ciphertext ‖ tag`, the nonce never sent. A replayed, reordered, dropped or changed frame fails the next tag check and ends the connection. Frames are at most 4 MB. There is no rekeying within a connection.

**Properties:** forward secrecy from the ephemeral keys; resistance to "harvest now, decrypt later" from ML-KEM (DSV2); HQ Server authenticated explicitly by the confirmation frame; the device authenticated implicitly (HQ Server can open its first request only if the device holds its private key).

**Limits:** the hello must arrive within 15 seconds; idle connections close after 15 minutes; at most 512 connections at once.

## Pairing, moving to a new phone, and recovery

### Pairing with HQ Server

- The pairing code (`dossier://pair?d=<base64url JSON>`) carries HQ Server's addresses and relays, its relay ID, its X25519 public key, whether it speaks the post-quantum handshake, a 32-byte token and its expiry. The phone's first connection already refuses an impostor HQ Server.
- Anyone who sees the code within its 10 minutes could pair in place of the intended phone. Each code pairs one device. HQ Server shows each device's agent name for comparison.
- A pairing link that opens the app from elsewhere is paired only after the person confirms, with HQ Server's name and address shown. Scanned and pasted codes pair straight away.
- From 2.0.0 a phone can start without HQ Server and connect later; it then keeps its own agent ID, identity and keys.
- **HQ Server pins each agent's identity** (from HQ Server 2.2.1): the first prekey bundle an agent sets fixes its identity; a later bundle with another identity is refused. A Restore or a move clears the pin, and the new phone's first bundle sets it again.
- **Coming back as the same agent** (from 2.2.1, phone and HQ Server). An agent HQ Server still lists, or holds after it left with its data (it disconnected, or HQ Server removed it letting it keep its data, within the 30 days a removed agent is held), may pair again with a fresh pairing code whose invite says `rejoin`. The phone signs, with its identity's Ed25519 key, the statement `"dossier rejoin v1"` ‖ HQ Server's public key ‖ the code's token ‖ the agent ID ‖ the new device public key, each part preceded by its length (u32, big-endian). HQ Server verifies it strictly (no small-order keys, no non-canonical signatures) against the identity it pinned for that agent. A wrong or missing proof is refused as before; a proof can't be replayed, because the token is single use and the statement names it, this HQ Server and the new device key. A device key HQ Server revoked, or one that left, never rejoins. On success it is a move: the new device key replaces the old, the old one is marked as left (so whoever still has it keeps their own data), and the agent keeps its ID, name and backup. An agent removed as lost isn't held as left: it needs the Recovery Code.
- **Finding HQ Server at home** (from 2.2.1). When HQ Server can't be reached at its stored addresses, the phone may look for the Bonjour service `_dossiervault._tcp` (Android: NSD), at most once a minute, but only on HQ Server's home network: when the phone shares a private IPv4 /24 or IPv6 /64 with one of HQ Server's stored addresses, or has reached HQ Server on this network's home route before (kept as a hash of the network's prefixes, in memory). What it finds is used only if it's a private address (RFC 1918, IPv4 link-local, IPv6 link-local with its interface, or `fd00::/8`; Tailscale's `100.64.0.0/10` only when HQ Server is already reached that way), with a port. Every such connection runs the full handshake against HQ Server's pinned key, so anything else fails it. Addresses found nearby are never stored: at most 8 are kept in memory, 3 per service name, and dropped when they don't answer. HQ Server 2.2.1 reports the port it listens on in its peer list, and only that port is stored. On iPhone the look stays in `local.` and resolves addresses without connecting.

### Moving to a new phone (the old phone is available)

1. The old phone asks HQ Server for a move. HQ Server returns a single-use token for this agent and a random 32-byte move key, valid 5 minutes.
2. The old phone seals its agent key with ChaCha20-Poly1305 under the move key (associated data `agent transfer`) and puts it in the move code. The move key itself is not in the code.
3. The old phone builds a **move package**: its identity, both prekey rings, its kept messages and ratchet state, its read state and, from 2.0.0, the agent's own items, contacts outside a team and their conversations, sessions and outbox, its contact mailbox seed, blocked list and read-ticks setting. It seals the package in 256 KB chunks (the file format in [Files in messages](#files-in-messages)) under a fresh random 32-byte key and uploads it to HQ Server. The package's ID and key travel only in the move code.
4. The new phone pairs with the token. HQ Server moves the agent to the new device key, revokes the old one and returns the move key. The new phone opens the agent key and the package.
5. The old phone is told it was removed and erases itself.

HQ Server never holds the sealed agent key together with the move key, nor the package key. Anyone who photographs the move code and uses it first takes over the agent. Because the identity moves, other people's sessions and pins continue.

### Recovery Code

- The phone makes 16 random bytes and shows them as 28 base32 characters; the last character is a check, SHA-256(`dossier agent code` ‖ secret)\[0\]. Typing accepts 0, 1 and 8 for O, I and B.
- With HQ Server, HQ Server receives only the **verifier** = SHA-256(`dossier agent verifier` ‖ proof) and the **wrapped agent key** = ChaCha20-Poly1305(agent key, wrap key, associated data `agent key`), where proof = HKDF(secret, salt `dossier agent recovery v1`, info `proof`) and wrap key = HKDF(same salt, info `wrap`).
- To restore, a new phone pairs with a fresh HQ Server code and sends the agent name and the proof. HQ Server compares verifiers; after 5 wrong tries the pairing code is void. On a match it moves the agent to the new device key and returns the wrapped key.
- HQ Server cannot unwrap the agent key: the wrap key needs the code. The code carries 128 random bits, so no slow hash is needed against offline guessing.
- A restore from HQ Server brings back the agent key and what was backed up there, not the identity or conversations: the phone makes a new identity, and other people see "security code changed".
- Without HQ Server, the code seals the [backup file](#the-backup-file) instead, and the phone keeps the 16-byte secret in its secret store so it can write backups.

### HQ Server recovery key

- Contents: a version byte, a flag, the vault key, the HQ Server identity key and the relay identity.
- Shown only locked: `DSP1-` and base32 of `version ‖ salt (16) ‖ rounds (u32, big-endian) ‖ nonce ‖ ChaCha20-Poly1305(contents, PBKDF2-HMAC-SHA-256(passphrase, salt, rounds), associated data = the header) ‖ first 4 bytes of SHA-256 of the rest`, in groups of five. The passphrase needs at least 12 characters; readers accept 100,000 to 10,000,000 rounds; it is written with 600,000. The checksum catches typing mistakes before the passphrase is tried.
- Restoring puts the three keys back, so paired phones trust the replacement HQ Server without pairing again, and the safety numbers with HQ Server stay the same (its messaging identity and ML-KEM key are derived from the identity key). Sessions, prekeys and the sender key are not in it; phones start new sessions.

## End-to-end messages

Protocol 2 (PQXDH, then the Double Ratchet) is used with every team agent that publishes a prekey bundle and always with contacts. Protocol 1 remains for team agents on apps that don't publish one.

### The envelope and its context

An envelope's plaintext fields are: `id`, `from`, `to`, `sentAt` (rounded to the second), optional `expiresAt`, HQ Server's sequence number, the `urgent` and `viewOnce` flags, a file ID when a file is attached, HQ Server's `opened` and `seenBy` state for team messages, and one of: `ratchet` (protocol 2), `group` with `readers` (Sender Keys), or `copies` (protocol 1). Everything a person wrote, and every hidden notice, is inside the sealed body.

Every seal binds the envelope's **context**:

```text
context = "<id>|<from>|<to>|<sentAt>|<expiresAt or ->"
```

So no one carrying the envelope can change its sender, recipient, time or expiry, or move the ciphertext to another envelope, without the tag failing.

### Identities, bundles, pins and safety numbers

- **Identity:** an Ed25519 signing key and an X25519 key; public form `signing (32) ‖ x25519 (32)`. A public identity is accepted only if its Ed25519 half is a valid point.
- **Bundle:** `{identity, prekey: {id, public, signature}, kemPrekey: {id, public, signature}}`. Each signature is Ed25519 by the identity over `dossier prekey v2|<kind>|<id>|` ‖ public key, where kind is `x25519` or `ml-kem-768`. Verification also checks key lengths and that IDs are 1 to 64 bytes. Prekey IDs are 8 random bytes in hex.
- **No one-time prekeys** (PQXDH allows this; see the [threat model](threat-model.md#limitations)).
- **Pins:** each phone pins the first identity it sees for each peer, with the time and whether the person marked it verified. In a team, the pin comes from HQ Server's list when this phone writes first, or from the first message received, which must carry the identity HQ Server lists for that agent; otherwise it is held and shown as a changed security code. Contacts are pinned at the invite exchange and marked verified.
- **Changed identity:** a different identity in HQ Server's list or in an incoming first message is recorded as a change. Nothing is sealed to that peer until the person accepts it; what arrives from it is held (up to 200 envelopes) and opened only after acceptance. "Verified" never carries over to a new identity.
- **Safety number:** Signal's numeric fingerprint, version 0. Per side: `h = 0x0000 ‖ identity (64) ‖ agent ID (16 raw bytes)`, then 5,200 times `h = SHA-512(h ‖ identity)`; the first 30 bytes as six 5-byte big-endian numbers, each mod 100,000, five digits each. The two 30-digit halves are joined with the numerically smaller first: 60 digits, shown in twelve groups of five.

### PQXDH

From A to B, after B's bundle verifies:

```text
(ct, ss) = ML-KEM-768.Encaps(PQSPK_B)
DH1 = X25519(IK_A, SPK_B)    DH2 = X25519(EK_A, IK_B)    DH3 = X25519(EK_A, SPK_B)
SK  = HKDF(salt = 0x00×32, ikm = 0xFF×32 ‖ DH1 ‖ DH2 ‖ DH3 ‖ ss,
           info = "DOSSIER_PQXDH_CURVE25519_SHA-256_ML-KEM-768")
AD  = IK_A ‖ IK_B            (the two 64-byte public identities)
```

B's signed prekey is B's first ratchet public key. Every message A sends before B's first reply carries the header `pqxdh = {identity, ephemeral, prekeyId, kemId, kemCiphertext}`, so B can start the session from any of them. If B has a pin for A, the header's identity must match it. If a prekey it names has been deleted, the message cannot be opened; from 2.1.1 a prekey given to a contact is never deleted (see [Key rotation](#key-rotation)), so a session a contact starts from it, for example after restoring a backup, can always be opened.

### Double Ratchet

As in Signal's Double Ratchet specification:

- `KDF_RK(rk, dh) = HKDF(salt = rk, ikm = dh, "dossier ratchet v1", 64 bytes)` → new root key ‖ chain key.
- `KDF_CK(ck)`: message key = HMAC-SHA-256(ck, `0x01`); next chain key = HMAC-SHA-256(ck, `0x02`).
- Each message key → HKDF(salt = 32 zero bytes, mk, `dossier message keys v1`, 44 bytes) = ChaCha20-Poly1305 key (32) ‖ nonce (12).
- Header `{dh, pn, n}`, encoded for the associated data as `dh (32) ‖ pn (u32, big-endian) ‖ n (u32, big-endian)`.
- Associated data = `AD ‖ header ‖ context`.
- Skipped message keys: at most 1,000 ahead in one chain; at most 2,000 kept per session state, oldest dropped first.
- A session keeps up to 10 states, current first, so two people who start at the same moment still talk.
- Decryption works on a copy of the state, kept only on success, so a damaged, replayed or misdirected message changes nothing.
- A protocol 2 envelope has no copy for the sender: the sender's own text stays on the sender's phone.
- After a restore (a backup file, a move, or from 2.1.1 iPhone data back from a device backup), sessions never send on their old chains: see [Restoring never reuses message keys](#restoring-never-reuses-message-keys-211).

### Sender Keys: HQ Server's broadcasts and team groups

HQ Server's messages to every agent, and each member's messages in a team group, use Sender Keys.

- A sender keeps one chain: a random 32-byte chain key, a random Ed25519 signing key and a random 32-bit key ID. It hands each reader `{keyId, iteration, chain, signing public key}` inside an ordinary ratcheted message, which the app never shows.
- Each message is sealed once: message key and next chain key as `KDF_CK`; key and nonce = HKDF(salt = 32 zero bytes, mk, `dossier sender key v1`, 44 bytes); associated data = the context. It is signed with Ed25519 over `dossier group v1|<keyId>|<iteration>|` ‖ ciphertext ‖ context.
- Receivers verify the signature before decrypting; refuse iterations behind the chain or more than 1,000 ahead; keep at most 1,000 skipped keys and at most 256 chains per sender. A group message opens only with the chain of the envelope's `from`, so one member can't write as another. Broadcasts open only from the peer HQ Server's list marks as HQ Server.
- **Membership changes:** a sender starts a new chain as soon as anyone it gave the chain to is no longer a member (for HQ Server, no longer paired), so they can't read what follows. A new member receives each chain as it is then and can't read earlier messages.
- The chain is saved before each message leaves, so a step is never reused after a crash.
- After a restore, a phone drops its own sending chains and makes new ones (from 2.1.1), so a chain restored from an older copy is never stepped again.
- HQ Server keeps each group's name, members and admins, sealed under the state key, and delivers a group message only to current members.

### Protocol 1 (older team apps)

Used only when a team recipient publishes no bundle, or this side has no identity yet. Each message is sealed separately for the recipient and for the sender, each copy from a fresh ephemeral key `e`, the sender's device key `S`, the reader's device key `R` and, when HQ Server lists one, the reader's weekly message key `P` (see the derived-keys table), with a random nonce and the context as associated data. Its authenticity rests on HQ Server's peer list. A phone that has met an agent on protocol 2 never seals protocol 1 to it, protocol 1 to another agent requires that agent's message key `P`, and protocol 1 from a pinned agent sent after the pin is refused (an SOS still shows). HQ Server itself still writes protocol 1 to older apps.

### Files in messages

- The sender seals the file under a fresh random 32-byte key, in 256 KB chunks. Chunk nonce = 4 zero bytes ‖ chunk index (u64, big-endian). Associated data = `dossier file v1|<FILE ID>|<index>|last` or `…|more`, so a file can't be reordered, cut short or mixed with another.
- The key, name, size, type and view-once flag travel only in the sealed body. On receipt the name is reduced to one safe file name before any path is built with it.
- In a team, HQ Server stores the sealed bytes, serves them only to that message's sender and readers, and deletes them with the message. With contacts, see [Files between contacts](#files-between-contacts).
- **Streaming (from 2.2.1).** Files and voice messages are sealed and opened a few 256 KB chunks at a time, in exactly the format above, so memory use doesn't grow with the file's size. An opened file is written to a part file with a unique random name beside its destination (created new, owner-only on Unix), and renamed into place only after its last chunk has authenticated and its size matches the sealed body; otherwise the part file is removed. Nothing ever reads a file that didn't open. An upload cut off after bytes went out is never sealed again and resent. The library is the same `chacha20poly1305`, used in place, with its NEON code on 64-bit ARM, and checked by an RFC 8439 known-answer test.
- **Voice messages (2.2.0)** are files like any other (AAC in an M4A file, named `Voice message.m4a`), sealed and sent the same way. Inside the sealed body the file also carries `voice`: its length in seconds, as the sender says. The sending engine refuses a recording over 300 seconds or 4 MiB; a received one claiming more, or larger than 4 MiB, is shown as a plain file. **Listen once** is the view-once flag on a voice message, offered only to one agent or contact whose app says it plays voice messages (never a group, everyone or HQ Server).

### SOS, deletes and expiry

- **SOS:** a message whose body carries latitude, longitude, accuracy and time, marked urgent. With HQ Server it goes to HQ Server; when HQ Server is unreachable, it is also sealed for each other agent and deposited in their relay mailboxes with an urgent wake. From 2.2.0 its envelope is sealed as a whole like other team deposits, but it is still signed with the sending phone's mailbox key rather than written with a token (see [Sealed team envelopes and deposit tokens](#sealed-team-envelopes-and-deposit-tokens-220)). It also goes to the contacts the person chose as SOS contacts.
- **Delete for everyone and expiry:** the copies are deleted (HQ Server deletes the envelope; phones drop theirs; with contacts, a hidden `deletes` notice). This is deletion, not cryptographic erasure: a reader keeps what it already decrypted.
- **View once** is enforced by the recipient's app; the file key is wiped from the phone once opened.

### Edits (2.2.0)

- Only a message's sender can change its text (a message, or a file's caption), within **15 minutes** of sending. Not an SOS, a view-once file, a hidden notice, or a message that was deleted or has expired.
- The edit is a hidden notice: a body with empty `text` and `edit = {to: message ID, text: new text, at: when}`, sealed in the same conversation as any message (the Double Ratchet between two parties, the sender's chain in a group). It carries the edited message's expiry, so it goes when the message does. It never notifies: between contacts and through the relay it is deposited without a wake, and through HQ Server its envelope carries `quiet: true` in clear, so HQ Server sends no push for it. HQ Server learns from that flag that an envelope is an edit, not its text.
- The receiving phone applies an edit only if the edit's sender is the message's sender, in the same conversation, the message can still take edits, `at` is no more than 2 minutes before the message's `sentAt` and no more than 15 + 2 minutes after it (both times are the sender's clock), and `at` is later than any edit already applied. The new text follows the same rules as a message: trimmed, cut to the length limit, and not empty unless there is a file.
- **No history.** The edited text replaces the old one in the phone's kept copy; only the latest text and when it was edited are kept. HQ Server does the same in its own conversations. For messages between agents, HQ Server (and the relay while HQ Server is away) holds the sealed original and the sealed edit until they expire or are deleted; it can open neither.
- An edit that arrives before its message is held, at most 200 and at most a day, and applied when the message comes; never to a message deleted or gone here.
- Edit is offered only when every recipient's app says it understands edits (`features`, below). The window is a rule for honest apps, not a security boundary: anyone can always send a new message.

## Hidden notices in the message body

Conversations with contacts carry control information as fields of the same sealed message body, in ordinary protocol 2 envelopes. From 2.2.0 team conversations carry `edit` the same way. A notice is indistinguishable from a message by its encryption; the relay can tell them apart only by their size, timing and the fact that notices never ask to wake the phone (see the [threat model](threat-model.md#nexomcores-relay-and-its-operator)). From 2.1.1 the whole envelope is also sealed between phones that both open sealed envelopes ([Sealed contact envelopes](#sealed-contact-envelopes-211)).

| Body field | Meaning | Since |
| --- | --- | --- |
| `deletes` | List of the sender's own message IDs, deleted for everyone | 2.0.0 |
| `opened` | List of the other side's view-once message IDs opened here | 2.0.0 |
| `removed` | The sender removed this contact | 2.0.0 |
| `renamed` | The sender's new name | iPhone 2.0.4, Android 2.0.3 |
| `replyTo` | On a written message: the ID of the message it answers, never its text | 2.1.0 |
| `reaction` | `{to: message ID, emoji?}`: one emoji on a message; none takes it back | 2.1.0 |
| `received` | List of the other side's message IDs now on this phone (delivered ticks) | 2.1.0 |
| `seen` | List of the other side's message IDs read here (read ticks) | 2.1.0 |
| `seals` | `true`: this phone opens envelopes sealed as a whole, so they may be sent to it that way. Carried on every message a 2.1.1 phone sends to a contact, and on a hidden notice sent once to each contact that didn't get a 2.1.1 card from it | 2.1.1 |
| `keys` | The sender's current signed prekey bundle, sent with that notice. The receiver keeps it as the bundle to start a new session from; the sender keeps those prekeys for as long as the agent exists | 2.1.1 |
| `edit` | `{to: message ID, text, at}`: the sender changed the text of one of its own messages (see [Edits](#edits-220)). Contacts and team | 2.2.0 |
| `features` | What the sender's app can do: `edits`, `voice`. Carried on every message to a contact (as `seals` is), in the card, and in a one-off hidden notice to each contact not yet told; the receiver keeps at most 16 names of at most 32 characters. Team phones tell HQ Server instead (see [Sealed team envelopes and deposit tokens](#sealed-team-envelopes-and-deposit-tokens-220)) | 2.2.0 |

Rules the receiving phone enforces:

- An envelope is considered only if `from` names a contact kept on this phone and it opens with that contact's pinned identity. Anything else is dropped.
- `seals` and `keys` are read from any body that opens, whatever else it carries. `keys` is kept only if its identity is exactly the contact's pinned identity and both prekey signatures verify. Once a contact has said `seals`, this phone seals every later envelope to it (it never goes back).
- `deletes` removes only messages that contact sent, in that conversation. `opened`, `received` and `seen` mark only this phone's own messages to that contact. `reaction` applies only to a message in that conversation that can take one (not an SOS, not Dossier's own notes, not one that was never sent), and only if the value is exactly one emoji from Unicode's emoji list.
- **Replies carry only the ID.** Each phone shows the quoted message from its own copy, looked up only within the same conversation. If the original was deleted, has expired, or is a view-once file, the reply shows that it is no longer there (or only "Photo" or "Video"), so a reply never keeps alive what is gone.
- **Receipts are never answered.** Only written messages (text or a file) create an obligation to send `received` and `seen`; notices never do, so two phones can't keep answering each other.
- **No receipts for blank or very short-lived messages.** A message that is empty, or only whitespace, control or invisible characters, with no file, or one that expires within 60 seconds of arrival, is never acknowledged: answering it would tell its sender when this phone is online for a message nobody could see.
- **Read ticks off:** while the setting is off, `seen` is not sent, not even later once it is turned on again, and `seen` notices that arrive are not recorded. Delivered ticks (`received`) are still sent and shown. While the phone is locked and the setting can't be read, it counts as off.
- **Notices never wake the other phone:** they are deposited with no wake request (from 2.1.0, also when sent later from the queue), and the relay doesn't count them in the badge.
- Notices are queued behind any message still waiting to go to that contact, so a delete, receipt or reaction never arrives before the message it is about. Receipts are sent in batches of at most 500 IDs.

**What stays on the phone only** (from 2.1.0): a contact's **favourite** and **classified** marks, the **muted** flag, and **unsent drafts** are kept in the phone's sealed secret store and are never sent to the contact, the relay (except the muted list, below) or HQ Server. Favourite, classified and muted are fields of the contact list, so they travel inside a sealed move package and backup file. Drafts do not: they are left out of backup files and move packages. The read-ticks setting is in backup files and move packages. Classified contacts are hidden in lists (the engine withholds their photo and last message) and the apps ask for Face ID, a fingerprint or the screen lock to open them or to remove the mark.

**Mute** (from 2.1.0) is not a notice to the contact: it is a separate request to the phone's own relay, described under [Contacts' mailboxes](#contacts-mailboxes).

## Contacts outside a team

From 2.0.0, people can add each other without HQ Server. Their messages go through the relay only, never through HQ Server.

### The contact mailbox

Each agent has one mailbox for contacts on one relay (NexomCore's unless the build names another). Its key is an Ed25519 key from a random 32-byte seed kept in the phone's secret store. Unlike the team mailbox key, it is not derived from the device key, so it survives device-key replacement. The mailbox ID is base64url(SHA-256(public key)).

### Adding someone: the invite exchange

1. A (the inviter) opens a slot on its relay, signed by its mailbox key: 16 random bytes, at most 30 opens an hour per key.
2. A shows `dossier://add?s=<slot>` (plus `&r=<relay>` only for a relay other than NexomCore's), with either `&k=<32 random bytes>` (a QR code, in person) or no secret and a 6-digit code to say aloud (a link). The code is drawn by rejection sampling: a random 32-bit number from the operating system is drawn again while it is 4,294,000,000 or more, then taken mod 1,000,000, so every code is equally likely (from 2.1.1; before, the plain remainder made the lowest 967,296 codes very slightly likelier).
3. Both run SPAKE2 over the Ed25519 group with password `"qr:" ‖ secret` or `"code:" ‖ code`, identities `dossier contact inviter` (A) and `dossier contact guest` (B). The shared key becomes the invite key (HKDF, salt = slot ID, info `dossier contact invite v1`), then one key per direction (`inviter card`, `guest card`). The two forms can't be confused (different prefixes).
4. B sends its SPAKE2 message with a 32-byte guest secret; the relay keeps the secret's hash and from then on accepts only that guest on the slot. B must answer within 1 minute of opening for a QR invite, 10 for a link invite; the exchange then has 5 minutes.
5. On A's SPAKE2 message B finishes and sends its **contact card**, sealed with ChaCha20-Poly1305 under B's direction key, random nonce, associated data `dossier contact|<slot>`. A card that opens is the key confirmation: B knew the secret.
6. A opens B's card. A card that doesn't open, a second SPAKE2 message, or a blocked identity closes the invite. A sees B's name and photo and taps Accept or Decline. Only after Accept does A's card go to B, sealed the same way.
7. Each side keeps the other's card and pins its identity as verified. Each computes the other's ID, used as `from` and `to` on envelopes, from the first 16 bytes of SHA-256(the 64-byte public identity), with the UUID version and variant bits set (see [protocol-specification.md](protocol-specification.md#3-identities-prekeys-and-safety-numbers)). If both cards say `seals`, every envelope between them is sealed as a whole from the first one.
8. B then sends a hidden, empty first message (PQXDH), so the session starts while the card's prekeys are fresh.

**Guessing:** A sends nothing that depends on the key before B's card opens, and the slot takes one guest, so someone with the link but not the code, or a relay playing either side, gets one online guess per invite (one in a million). A QR secret (256 bits) can't be guessed.

**Card:** `{name (1–40 characters), photo? (≤ 64 KB), identity (64 bytes), bundle?, relay (ws:// or wss://), mailbox (32-byte public key), token (32 bytes), seals?, features?}` (`features` from 2.2.0). `seals: true` (2.1.1) says the phone opens sealed envelopes; a 2.1.1 phone also keeps the prekeys of the bundle it puts in its card for as long as the agent exists. Photos are decoded at most 512 pixels on a side and refused above 20,000.

### Deposit tokens

Each side makes a random 32-byte token for the other and puts it in its card. It registers only the token's SHA-256 with its own relay, inside its signed collect request. A deposit carries `{to, token, blob, wake?}` and no signature: the token is the permission. The relay answers 200 (kept), 403 (the mailbox exists and has a token list without this token: the contact removed or blocked this phone, or the relay refuses), 410 (the relay doesn't know the mailbox; the sender keeps the message and tries again) or 507 (the mailbox is full for this sender; it keeps the message and tries again later, in order).

On a 403, a 2.1.1 phone shows the contact as **not delivered** and marks what was waiting for it as not sent; writing stays possible, and the mark clears as soon as a deposit to that contact is accepted. Before 2.1.1 a 403 marked the contact "removed you" for good and nothing more was sent, so a dishonest relay could cut two people apart. From 2.1.1 "removed you" comes only from the contact's own sealed `removed` notice.

Removing or blocking re-registers the list without that token; the relay then drops what that token left waiting and its files. Remove also sends a hidden `removed` notice; Block sends nothing. A blocked identity can't be added again.

### Messages between contacts

They are protocol 2 envelopes as between team agents (PQXDH, then the Double Ratchet), sealed for the contact's pinned identity, with sessions kept apart from the team's. The deposited blob is base64 of either the sealed envelope below (from 2.1.1, to a contact that said `seals`) or the envelope as JSON, whose plaintext fields (see [The envelope and its context](#the-envelope-and-its-context)) are then visible to the relay.

### Sealed contact envelopes (2.1.1)

Before 2.1.1 the relay could read every contact envelope's `from` and `to` (derived from each person's identity, the same in all their conversations), its times and flags, the ratchet header and, on a conversation's first messages, the sender's public identity. From 2.1.1, a phone seals the whole envelope to the recipient's identity before depositing it:

```text
e      = fresh X25519 key pair, one per envelope
R      = X25519 half of the recipient's pinned identity
key    = HKDF(salt = e.public ‖ R, ikm = X25519(e, R), info = "Dossier contact envelope 1", 32 bytes)
aad    = "DSE1" ‖ e.public ‖ R
sealed = "DSE1" ‖ e.public (32) ‖ ChaCha20-Poly1305(key, nonce = 12 zero bytes, envelope JSON, aad)
```

The nonce is zero because each key is used once (a fresh ephemeral key per envelope). The recipient refuses a non-contributory X25519 result. The outer seal is anonymous: it says nothing about the sender, and authenticity still comes from the envelope inside, which must open with the session of the contact its `from` names, under that contact's pinned identity. A sealed deposit is 52 bytes longer than the envelope (4 + 32 + 16).

**Who gets sealed envelopes.** A phone seals for a contact only once that contact has said it opens them: `seals: true` in its card (contacts added between two 2.1.1 phones, sealed from the first message), or in the body of any message or notice from it. A 2.1.1 phone tells each contact that didn't get a 2.1.1 card from it once, in a hidden notice (with its current keys), and repeats `seals` on every message it sends, so one lost notice changes nothing. A 2.1.1 phone still reads envelopes in clear, and keeps sending in clear to contacts that haven't said `seals` (2.1.0 apps), so 2.1.0 and 2.1.1 keep talking. Between two 2.1.1 phones that became contacts before 2.1.1, envelopes are in clear until each has received a message or the notice from the other.

**Collecting.** A deposit beginning with `DSE1` is opened with this phone's identity; anything else is read as an envelope in clear. A 2.1.1 phone deletes from its mailbox every deposit it can't decode, open or read as an envelope or a key notice, so contacts can't fill a mailbox with junk; a sealed deposit is only left for later if the identity can't be read at that moment (the phone locked).

### Asking a contact for its keys after a restore (2.1.1)

After a restore, a phone's sessions start afresh (see [Restoring never reuses message keys](#restoring-never-reuses-message-keys-211)), from the prekey bundle it holds for each contact. A contact added before 2.1.1 may have deleted the prekeys in that bundle long ago (2.1.0 deleted a replaced prekey after 14 days), and a message sealed to them could never be opened. So a restored phone treats each contact whose phone isn't known to keep those prekeys (its card didn't say `seals`, and no `keys` came from it since) as **awaiting keys**:

- What the person writes to that contact (a message, a file, an SOS) is **held**: shown as waiting, nothing sealed or sent. Receipts, renames and the removal notice to that contact are skipped meanwhile.
- The phone deposits a **key notice** asking for the contact's current keys: `{keysFrom: <own contact ID>, ask: true, nonce: <32 random bytes>}`, sealed to the contact's identity exactly like an envelope (`DSE1`), with no wake. The same nonce is used for every repeat until an answer comes. It asks at most once every 10 minutes, and three times in all; for a contact known to run 2.1.1 (it has said `seals`) once more for each further day the messages have waited.
- A 2.1.1 contact answers (at most once every 10 minutes to the same contact) with `{keysFrom, keys: <its current bundle>, nonce: <the ask's nonce>, signature}`, sealed to the asker's identity, no wake. The signature is Ed25519 by the answerer's identity over:

```text
"dossier keys answer v1|" ‖ answerer's contact ID ‖ "|" ‖ asker's contact ID ‖ "|" ‖ base64url(nonce)
  ‖ "|" ‖ base64url(bundle identity) ‖ "|" ‖ prekey ID ‖ "|" ‖ base64url(prekey public)
  ‖ "|" ‖ ML-KEM prekey ID ‖ "|" ‖ base64url(ML-KEM prekey public)
```

Contact IDs are written as uppercase UUIDs, and base64url is without padding. The text covers the bundle's fixed fields, not its JSON, so a later version adding a field doesn't break the check.

- An answer is accepted only while this phone is awaiting that contact's keys, only if it carries the nonce of the last ask, only if the signature verifies with the contact's **pinned** identity, only if the bundle's identity is that pinned identity and both prekey signatures verify. Then the bundle replaces the one kept for the contact and what was held is sealed and sent, once (held messages are claimed under a lock first). A replayed older answer, or one for another contact, changes nothing.
- The phone also stops waiting when a message from the contact has given the session fresh keys of its own. For a contact **not** known to run 2.1.1, held messages wait at most a day; then they are sent from the bundle in its card, as 2.1.0 did (if that phone deleted those prekeys, they are lost as they would have been in 2.1.0). A contact known to run 2.1.1 is waited for.
- If the contact's relay refuses an ask (403), what was held shows as not delivered.

A 2.1.0 phone can't open a key notice and leaves it on its relay (until the relay drops it after 30 days); this is why asks are capped. 2.1.1 phones also send each other their current keys once, unasked, in the `seals` notice, so they rarely need to ask.

### Files between contacts

The sender seals the file as in [Files in messages](#files-in-messages), uploads it to the contact's relay with the contact's deposit token and the SHA-256 of a fresh 32-byte fetch token, and puts the file key, the relay's file ID and the fetch token inside the sealed message. The recipient fetches it once with the fetch token, and the relay then deletes it (or after 30 days). Received files are kept on the phone in their sealed form. An upload the relay refuses (403) shows as not delivered (from 2.1.1; before, "removed you"). An upload cut short gives back the room it held on the relay (from 10 December 2026), so unfinished uploads can't fill the file store.

### SOS to contacts

An SOS goes to each contact marked as an SOS contact, sealed like any message, deposited with an urgent wake. An urgent wake notifies whether the contact is muted or not, up to the relay's limit of 3 an hour per contact (see [Contacts' mailboxes](#contacts-mailboxes)); past it the SOS is still delivered but doesn't wake the phone. From 2.1.1 the recipient's SOS alert shows the time the SOS was raised (the earlier of the location's time and the envelope's), not when it arrived.

### Reports

Report sends the reported contact's mailbox ID, a note of up to 2,000 characters and only the messages the reporter chose, **in readable form**, to that contact's relay, then blocks the contact. The relay keeps reports 90 days for its operator. There is no message franking, so a report cannot prove what was sent.

## The relay

The relay is not trusted with content. It authenticates HQ Server and mailbox owners with Ed25519 and contacts by deposit-token hash.

### Request binding

Every signed text is `dossier relay v2|<relay name>|<text>`, and the request carries `"v": 2`. The relay name is the relay URL's host in lower case, with the port only when the URL names one. The relay checks against the name its operator configures; if none is configured, against the request's `Host` header, which a dishonest relay could set to another relay's name. Older apps' unbound signatures are accepted unless the operator turns them off. Every signed request also carries a timestamp (accepted within ±300 seconds) and a single-use random nonce (16–64 base64url characters, remembered for 10 minutes). Only the canonical base64url spelling of a key is accepted, so a key can't be re-spelled to replay a request.

### HQ Server sign-in and sessions

- HQ Server connects with its relay public key; the relay sends a random challenge; HQ Server signs `host:<challenge>`. The relay registers the relay ID. A newer sign-in replaces an older one.
- A phone opens a session for that relay ID; the relay tells HQ Server, which accepts by signing `accept:<session ID>`; the relay then passes frames both ways, and the secure channel runs inside.

### Team mailboxes

Used when HQ Server is unreachable. A team mailbox's key is derived from the device key; HQ Server lists each agent's mailbox key only to its other agents.

- **Collect** (owner) signs `collect|<ts>|<nonce>|<push or ->|<allow or ->`, where `allow` is the sorted list of mailbox keys allowed to deposit; it may also register a push token.
- **Deposit** (sender) signs `deposit|<ts>|<nonce>|<to>|<base64url(SHA-256(blob))>|<wake or ->` and is refused unless the sender's key is on the owner's allow list.
- **Acknowledge** (owner) signs `ack|<ts>|<nonce>|<ids>`; acknowledged items are deleted.

Before 2.2.0 every team deposit was the envelope in clear (agent IDs, times, flags; on a session's first messages the sender's identity key), signed with the sending phone's mailbox key, so the relay could also link one phone to every mailbox it writes to. 2.2.0 changes that between up-to-date phones, below.

### Sealed team envelopes and deposit tokens (2.2.0)

**Tokens.** HQ Server derives one token for each ordered pair of agents, bound to the sending phone's current device key:

```text
K           = HKDF(ikm = HQ Server identity key (private), no salt, info = "dossier team deposit tokens v1", 32 bytes)
token(a→b)  = HMAC-SHA-256(K, "dossier team deposit v1|" ‖ a ‖ "|" ‖ b ‖ "|" ‖ device public key of a's phone)
```

`a` and `b` are agent IDs as uppercase UUIDs. Nothing is stored: the tokens are the same after HQ Server restarts, differ per pair and direction and between HQ Servers, and change when a phone's device key changes (a move, a Recovery Code restore, a replaced key), so a replaced phone can't write with what it kept. If HQ Server's identity key ever changed, every token would change with it.

**Who gets them.** A phone says it takes sealed team deposits with `seals: true` in its `setMailbox` request; HQ Server keeps that per device. Only between two phones that have said so does HQ Server's peer list carry, for each such teammate, `depositToken` = token(me→teammate), and `myTokens` = base64url(SHA-256(token(teammate→me))) for each such teammate. `mySeals` tells a phone whether HQ Server has it on record (it says so again if not). Tokens are never sent to anyone but the two phones of the pair, and never reach the app's screens.

**Depositing.** To a teammate with a token, a phone seals the whole envelope to the teammate's identity, as contacts' envelopes are sealed but with its own label, so a team envelope can't be replayed into a contact's mailbox or the other way round:

```text
key    = HKDF(salt = e.public ‖ R, ikm = X25519(e, R), info = "Dossier team envelope 1", 32 bytes)
aad    = "DST1" ‖ e.public ‖ R
sealed = "DST1" ‖ e.public (32) ‖ ChaCha20-Poly1305(key, nonce = 12 zero bytes, envelope JSON, aad)
```

`R` is the X25519 half of the teammate's identity from its bundle in HQ Server's list. It is deposited with the token, unsigned, as contacts' deposits are. Only where a relay doesn't take the token (a relay older than 2.0, or the teammate hasn't yet registered its tokens) does it fall back to a deposit signed with the phone's mailbox key, still sealed; a deposit the relay refuses (403), or can't take because the mailbox is full or the relay is busy, waits instead, so the fallback can't be forced by a refusal. Hidden notices and edits are deposited without a wake.

**SOS (a deliberate choice).** A team SOS through the relay is sealed the same way but deposited signed with the sending phone's mailbox key, as before, so it always wakes the phone (urgent wakes by token are limited to 3 an hour per token). For this each phone still registers its teammates' mailbox keys in its allow list, so the relay still learns which phones are in one team, and which phone sent an SOS to which mailbox. Ordinary messages between up-to-date phones are not linked to a phone's key.

**Collecting.** A phone registers both its allow list and the token hashes from `myTokens` in its signed collect. A deposit beginning with `DST1` is opened with the phone's identity; while the identity can't be read (locked after a restart), sealed deposits are left on the relay for later. A deposit that can't be decoded, opened or read as an envelope is deleted. What opens is then checked exactly as before: from a known agent, to this phone, and it must open in the ratchet against that agent's pinned identity, so a token alone can't forge anything. When an agent is removed, HQ Server stops listing its tokens and each phone's next collect registers the list without them, so the relay refuses that agent's token.

**Compatibility.** With an older app on either side, or an HQ Server before 2.2.0 (which hands out no tokens), team deposits are as before: in clear and signed with the phone's mailbox key. The relay is unchanged.

**What HQ Server passes on (2.2.0).** In `setMailbox` a phone also says what its app can do (`features`: `edits`, `voice`). HQ Server keeps at most 16 short plain names per device and lists them to the other phones as each peer's `features`; for itself it lists `edits` and `voice`. Edit and listen once are offered only when the other side lists the feature.

### Contacts' mailboxes

- **Collect** signs `collect|<ts>|<nonce>|<push or ->|-|<sorted token hashes>`: the owner registers the hashes of the tokens it gave its contacts, replacing the list each time. (A team mailbox's collect from 2.2.0 sends its allow list and its team token hashes together.) From 2.1.1 the owner acknowledges (so deletes) every deposit it can't read, as above.
- **Deposit** by token, as above.
- **Close** (from 2.2.1, NexomCore's relay from 20 December 2026): when Dossier is erased, the phone signs `mailbox-close|<ts>|<nonce>|` with the mailbox's own key, so nobody else can close it. The relay deletes what waits there (messages, files, the push token) and keeps a mark for a year: the mailbox ID, the close's signed time and the hashes of the tokens allowed at that moment. Only those tokens are then told "closed"; anyone else gets the answer for a mailbox that doesn't exist. A close signed before the owner's last collect is refused (stale or replayed), and a collect signed before the close never reopens it; a collect signed after it (a restored backup) does. A close counts against the per-address new-mailbox limit only when it leaves a mark. A relay without `/mailbox/close` (404) is instead sent a collect with an empty token list, which drops what contacts left waiting and refuses what they write. A phone told "closed" marks that contact as no longer here; adding someone of the same name later offers to replace the old contact only if it's no longer here or removed you, shows the new safety number, never merges keys and never carries the SOS mark over.
- **Mute** (from 2.1.0): the owner signs `mute|<ts>|<nonce>|<sorted, comma-joined SHA-256 hashes of the muted contacts' deposit tokens>` and sends the list. Each request replaces the whole list. The relay stores it with the mailbox and drops a hash when its token leaves the token list. A deposit by a muted token with a `message` wake is stored and counted in the badge but sends no notification; an `urgent` wake always notifies. The phone sends the list when it changes and when Dossier starts (if anyone was ever muted), and retries after 10 minutes if the relay refused or couldn't be reached.

**Urgent wakes** (from 10 December 2026 on NexomCore's relay): a deposit by token with an `urgent` wake wakes the phone at most 3 times per contact token per clock hour; past that it is kept and delivered but wakes nobody. Otherwise an `urgent` flag, which a modified app can put on any message, would get round Mute without limit. Team deposits signed with a phone's key (older apps, and every team SOS) aren't limited this way; team deposits by token are.

**Limits** that bear on security: 96 KB per item; for contacts, nothing is dropped: past 500 messages or 16 MB waiting per contact, or 2,000 messages or 64 MB per mailbox, the relay answers "mailbox full" and the sender keeps the message; 60 deposits a minute per contact; items kept at most 30 days; a mailbox nobody collects for 30 days is dropped (a year for one with contacts' tokens); 120 requests a minute and 20 new mailboxes an hour per address (an IPv6 address counts by its /64). Team mailboxes: 50 waiting and 20 a minute per sender, 200 items and 4 MB per mailbox (the busiest sender's oldest makes room).

### Push

The relay wakes phones through Apple's and Google's push services, from HQ Server's request or from a mailbox's registered push token. Apple receives only a fixed alert (by kind: `message`, `broadcast`, `urgent`, `sos`, `test`), a thread category, a sound, and a badge number: for a mailbox, the count of waiting items that are not hidden notices. Google receives only the kind. Limits: 20 a minute per mailbox, 60 an hour per push token, 3,000 a minute in all, and the urgent limit above.

### GIF search

Optional. A search is signed by a mailbox key (or HQ Server's relay key) over `gif|<ts>|<nonce>|<offset>|<query>`; the relay queries GIPHY with its own key and returns only GIFs on GIPHY's media hosts, which it then fetches for the phone. The chosen GIF is sent as an ordinary sealed file. GIPHY sees the relay's address and the query, not the phone; the relay sees the query with the signing mailbox key.

## Notes, passwords and files

### Items

Notes, passwords, two-factor codes, the agent's own contacts and marks are **items**, sealed on the phone with the owner key before they leave it.

- **Owner copy:** ChaCha20-Poly1305(owner key, JSON, associated data = context), with context `item2|<ID>|<kind>|<modified>|<audience>` and audience `private`, `hq` or `general`. At most 256 KB per item and 5,000 items per agent.
- **HQ Server copy** (when shared with HQ Server, or General): a fresh ephemeral X25519 key with HQ Server's identity key and, when HQ Server publishes its ML-KEM key, an ML-KEM-768 encapsulation; the copy key is the hybrid or classical HQ Server copy key from the table above. Same plaintext and context.
- **Audience binding:** changing the General flag or removing HQ Server's copy changes the context, so the item no longer opens.
- **Versions:** an item's modified time is its version; a copy is accepted only if newer.
- **Codes** (the authenticator) are never sealed for HQ Server.
- HQ Server sees item IDs, kinds, sizes, times, flags and sync cursors.

### Classified files

An agent's file is sealed on the phone under a fresh per-file key, in the chunk format bound to its entry ID. The entry's secret (real name, file key, size) is sealed with the owner key, associated data `dossier vault entry v1|<ID>|owner`. **Classified:** no other copy. **Shared with HQ Server:** an HQ Server copy, associated data `dossier vault entry v1|<ID>|hq`, sealed like an item's. **Unclassified:** the HQ Server copy plus a flag; HQ Server opens it and streams it to other agents over their channels.

From 2.0.0 the agent's own files and photos kept on the phone use the same sealed entries, with the index sealed under the phone vault key, so a backup to HQ Server copies them as they are and HQ Server still cannot open them.

## Data at rest on HQ Server

Every whole-file store uses one format:

```text
file  = "DSS2" ‖ counter (u64, big-endian) ‖ nonce ‖ ChaCha20-Poly1305(k_store, plaintext, AAD)
k_store = HKDF(key, no salt, "dossier store v2|<store>")
AAD   = "DSS2|<store>|<counter>"
```

The nonce is random per write; files are written to a temporary file and renamed.

| Store | Key |
| --- | --- |
| File index, messages (as sent), agents' items, marks, contacts | Vault key |
| HQ Server's own notes | Vault key outside; HQ Server notes key on each item |
| HQ Server's decrypted conversations | HQ Server message cache key |
| Device list, revoked keys, removed agents, devices allowed to keep their data, groups, message files index | State key |
| Contact cards | Cards key |
| Agent photos | One sealed box each, AAD `photo\|<agent ID>`, under the photos subkey of the vault key |
| File contents | Repeated `u32 length ‖ sealed box` of 256 KB chunks under the vault key, random nonces, AAD = file ID (16 bytes) ‖ chunk index (u64); the chunk count is kept in the sealed index |
| Files in team messages | Stored as the sender sealed them |

**Checks:** the file index must authenticate or HQ Server does not start. Each chunk opens only with its expected file ID and position, and the chunk count comes from the sealed index, so swapped, reordered or truncated files fail. Each store's highest counter is kept in the key store, outside the data folder and its backups; a lower counter, or a missing store that was written before, is reported as an older copy, and while the device list or revoked keys are affected HQ Server refuses every device until the owner confirms. Access rules are checked before anything is decrypted.

**Where HQ Server's keys are:**

| HQ Server on | Key store | Protection |
| --- | --- | --- |
| Mac | Keychain | Available after first unlock, this device only (so HQ Server serves while the screen is locked); not synced |
| Linux | One file per key | Created owner-only (0600) in an owner-only (0700) folder. With an admin passphrase, each file is also sealed: `salt (16) ‖ rounds (u32) ‖ nonce ‖ ChaCha20-Poly1305(PBKDF2(passphrase), AAD = the key's name)`; stored rounds above 2,400,000 are refused |
| Windows | The same files, each also protected with DPAPI | Machine scope, additional entropy `Dossier HQ keys v1`; the data folder limited to the service account, SYSTEM and administrators |

## Data at rest on phones

The engine keeps a phone's secrets and data through the app's secret store. Every value is encrypted by the platform before it is written.

### iPhone

- Values are Keychain items, "when unlocked, this device only", not synced, or files sealed under a key that is such an item. Which store is which is decided in the shared engine, in three lists, and a test fails if any store the engine uses is in none of them or in more than one.
- **Keychain items that also require user presence** (Face ID or the passcode) when the phone has a passcode: `agent-key`, `identity`, `phone-vault-key`, `backup-secret`, `engine-files-key`, and from 2.1.1 `gallery-cache-key` (the key of the photo gallery's cache), plus the app's own `marks-key` and `offline-files-key`. They are read with the context of the app's unlock.
- **Sealed files**, each sealed with AES-256-GCM (CryptoKit, associated data = the value's name) under `engine-files-key`, with file protection Complete: team conversations and ratchet sessions (`messages-kept`), `item-cache`, `org-notes`, `marks`, `contacts`, the agent's photo, and from 2.1.1 everything about contacts outside a team: their conversations (`contact-messages`), the contact list with its favourite, classified and SOS marks (`relay-contacts`), their ratchet sessions (`contact-secure`), the contact mailbox seed, unsent drafts, the outbox, SOS alerts, the blocked list and the muted list. 2.1.0 kept these as Keychain items readable whenever the phone was unlocked. On the first read after updating, each is moved into its sealed file, and the Keychain copy is deleted only once the file reads back the same; before Face ID a store that hasn't moved yet counts as locked, never as empty. Once read after Face ID, `engine-files-key` is held in the app's memory while the app runs.
- **Plain Keychain items** ("when unlocked, this device only", no Face ID) hold nothing private on their own: the device key and replaced device keys, HQ Server's record, the agent's ID, name and card, prekey rings (useless without the identity), read state, the read-ticks setting, the contact relay setting, push token and flags.
- The engine starts only after the phone's first unlock, so locked data is never taken for empty.
- **Install mark (2.1.1).** The sealed files are not excluded from iPhone backups (iCloud or a computer), and a backup put back on the same iPhone can bring them back older than what the phone has since sent. So the app keeps a random mark for this installation in a file inside a folder excluded from backups (the folder is excluded before the mark is written), and the engine keeps a copy among its sealed files. Before the agent is opened, the two are compared; if they differ, the data came back from a device backup, and the phone does exactly what it does after restoring a backup file (see [Restoring never reuses message keys](#restoring-never-reuses-message-keys-211)). The first time (after installing or updating to 2.1.1) the mark is only kept. Nothing is checked while the phone is locked.

### Android

- Each value is a file in the app's no-backup storage, sealed with AES-256-GCM (12-byte IV, 128-bit tag, associated data = the value's name) under a 256-bit Keystore key, StrongBox-backed when the phone has StrongBox, otherwise in the phone's trusted execution environment, created with "unlocked device required". Nothing opens while the phone is locked.
- The exception is the caller book (names only, without classified agents), under a second key that works after the first unlock, so caller ID works on a locked phone.
- **From 2.1.0,** values once decrypted are kept in the app's memory while the phone stays unlocked, because Keystore (especially StrongBox) is slow and the engine reads the same values every few seconds. Every read first checks whether the phone is locked and, if it is, drops them all; they are also dropped when the screen turns off. Values are never kept in memory while the phone is locked. **From 2.1.1** each kept value is overwritten with zeros when it is replaced, removed or dropped, rather than only released; reads get a copy, under one lock, so a read never sees a value half overwritten. Copies already handed to the engine are not overwritten by this (the JVM gives no such guarantee for them).
- Contacts' data is sealed under the same Keystore key as everything else: it needs the phone unlocked, and the app's own lock, but not a biometric check at the key level.
- App backups and device-to-device transfer are turned off.

### What a phone holds in readable form once unlocked

Kept messages (the only copy of protocol 2 history), ratchet sessions including skipped message keys, pins, held envelopes, sender keys received, items, contacts and their conversations, drafts.

### Voice recordings and search (2.2.0)

- A voice message is recorded into a folder in the app's own temporary storage (on iPhone with file protection Complete; on Android the app's cache), never the photo library or shared storage. It is deleted once it has been sealed and sent, or when recording is cancelled; one that couldn't be sent is kept to try again; anything left when the app stopped is deleted the next time. The microphone is used only while recording.
- Search reads only what the phone already holds (team messages in memory, contacts' sealed store read as for showing). Nothing is sent anywhere, no index is written, and queries aren't kept. Classified contacts and agents are left out unless the person unlocks them for that search with Face ID, a fingerprint or the phone's lock. An edited message is found only by its latest text; view-once files' names aren't searched.

## Backups

### Backup to HQ Server (with a team)

While it is on, the agent's notes, passwords, two-factor codes, contacts and marks sync to HQ Server as sealed items (HQ Server can read only the HQ Server copies the agent chose to make; codes never have one), and the agent's files and photos kept on the phone are copied as the sealed entries and chunks the phone already holds. Team conversations and everything about contacts outside the team are never backed up to HQ Server; they travel only in a move package or a backup file. While it is off, only what the agent shares goes to HQ Server.

### The backup file

From 2.0.0, an agent without HQ Server can save one file that holds the agent.

```text
header = "DSBACKUP" ‖ version (1) ‖ salt (16 random bytes) ‖ file ID (16 random bytes)     (41 bytes)
key    = HKDF(ikm = Recovery Code secret (16 bytes), salt, info = "dossier backup file v1" ‖ header)
body   = 256 KB chunks sealed as a message's file, bound to the file ID, the chunk's index and whether it is the last
```

- Contents are records: kind (1 byte: value, file, or end), name length (u16) and name, length (u64) and bytes. A file cut short, reordered, changed, or without its end record fails; a wrong code fails on the first chunk.
- Values are restored only for names on a fixed list; files only as UUID-named entries of the phone's sealed files and contacts' sealed files. Anything else fails the restore, so a file can't write outside its folder. A restore is refused if an agent is already on the phone, and makes a new device key.
- It holds the agent ID and name, agent key, identity, prekeys, kept messages and read state, items, marks, phone contacts, the agent's card and photo, the phone vault key, the contact mailbox seed, contacts (with their favourite, classified and muted marks), contact sessions and conversations, the blocked list, the read-ticks setting, from 2.1.1 the contact relay setting when it names a relay of one's own, and the phone's sealed files, photos and contacts' files. It does not hold unsent drafts or the outbox. A move package carries the same contact data plus the outbox (emptied on arrival, below) and, from 2.1.1, the contact relay setting.
- The Recovery Code carries 128 random bits, so HKDF without stretching is enough. Whoever has the file and the code has the agent.
- A backup file is offered only to an agent not paired with HQ Server.

### Restoring never reuses message keys (2.1.1)

A backup file holds each conversation's ratchet state as it was when the file was made. Before 2.1.1, a phone restored from an older file carried on from that state, and so sealed new messages with message keys and nonces it had already used after the file was made: anyone who had kept those earlier ciphertexts (a relay operator, for example) could recover plaintext and forge messages. The same applied to a move package and, on iPhone, to data back from a device backup.

From 2.1.1, whenever a phone takes its conversations from a backup file, a move package, or (iPhone) a device backup noticed by the install mark:

- **Sessions stop sending.** Every session, team and contacts, keeps its receiving chains (so messages already on their way still open) but loses its sending chains. The next message to each party starts a new session with PQXDH. Identities, pins, verified marks and safety numbers stay as they are.
- **Group chains are renewed.** The phone's own Sender Keys chains for its groups are dropped; the next group message starts a new chain, handed to each member again.
- **Nothing old is sent again.** Messages to contacts that were waiting when the copy was made show as **not sent** (the person can send them again), and the restored outbox of sealed envelopes is emptied, so an old message (an old SOS, for instance) never goes out as new.
- **Contacts whose phones may have dropped the kept keys are asked for new ones**, and messages to them are held meanwhile: see [Asking a contact for its keys after a restore](#asking-a-contact-for-its-keys-after-a-restore-211).

## Key rotation

- **Device keys:** every 90 days, or on request. The new key is saved first, then sent to HQ Server over a channel opened with the old key. HQ Server refuses the old key from then on, lists it as a previous key for 30 days, and closes the connection. An interrupted replacement is finished or undone at the next refresh. The team mailbox key changes with it. The phone keeps up to 10 replaced keys. From 2.1.1, connecting a phone to HQ Server later (an agent that started without one, or one that HQ Server let go) always uses a fresh device key, saved before HQ Server hears of it and reused if that connection is cut short, so a key HQ Server has removed is never offered again.
- **Prekeys:** both rings replace their current key once it is 7 days old and delete a replaced key 14 days later. Nothing changes while the store can't be read. **From 2.1.1** a prekey that has been given to a contact (in a contact card, in the `keys` notice, or in an answer to a request for keys) is kept, after it is replaced, for as long as the agent exists, as a last-resort key: a contact may start a session from it at any time, for example after restoring a backup. At most one X25519 and one ML-KEM prekey a week are kept this way. Team prekeys that were never given to a contact are deleted as before.
- **Identity:** never rotated while the agent keeps its phone; it moves with a move package or backup file, and is new after a Recovery Code restore from HQ Server.
- **Contact mailbox seed and deposit tokens:** not rotated; a token is withdrawn by removing or blocking that contact.
- **HQ Server identity key:** never rotated (see the [threat model](threat-model.md#limitations)).
- **Vault key:** on request. Every file sealed with it is written again beside the original, a marker is written, then the new key is saved and the copies moved into place; an interrupted replacement is finished or undone at start. Earlier HQ Server recovery keys stop working.
- **Sender keys:** a new chain when a member it was given to leaves; otherwise the chain only steps forward.

## Who can decrypt what

"Yes" means that party holds a key that opens it. "—" means it holds none. The relay holds no key that opens anything listed.

| Data | Owner's phone | HQ Server | Another agent or contact | Relay |
| --- | --- | --- | --- | --- |
| Message between two team agents (protocol 2) | Sender: its own kept text | — | Only the recipient | — |
| Message between two team agents (protocol 1, older apps) | Yes | — (but see the threat model) | Only the recipient | — |
| Message between contacts, its files and hidden notices | Sender: its own kept copy | — | Only that contact | — |
| Sealed contact envelope (2.1.1): who it's from and to, times, ratchet header | Sender | — | Only that contact | — (before 2.1.1, and with 2.1.0 contacts: readable, though the body isn't) |
| Request for keys and its answer (2.1.1) | Yes | — | Only that contact | — |
| Sealed team envelope through the relay (2.2.0): agent IDs, times, flags, ratchet header | Sender | — (it never receives these; HQ Server gets its own copy of a team message directly) | Only the recipient | — (before 2.2.0, and with older apps or HQ Server: readable, though the body isn't) |
| Edit of a message (2.2.0) | Sender | Only if it can read the message (its own conversations, groups it's in) | The message's readers | — |
| Voice message (2.2.0) | Sender and recipient | — (stores it sealed in a team) | Only the recipient | — (stores it sealed for contacts) |
| Message or SOS to HQ Server | Sender's kept text | Yes | — | — |
| SOS to contacts | Sender's kept text | — | Each SOS contact | — |
| HQ Server's broadcast | — | Yes | Every agent given the chain (or a protocol 1 copy) | — |
| Team group message | Sender's kept text | Only if a member | Members given the sender's chain | — |
| File in a team message | Sender and recipient | — (stores it sealed) | Only the recipient | — |
| Move package | The new phone | — | — | — |
| Backup file | With the Recovery Code | — | — | — |
| Private note, password, code | Yes | — | — | — |
| Note or password shared with HQ Server | Yes | Yes | — | — |
| General note | Yes | Yes | Every agent (from HQ Server) | — |
| The agent's own contacts and marks | Yes | Only while shared | — | — |
| Contacts outside a team, their marks, muted flags, drafts | Yes | — | — | Muted list as token hashes only |
| Classified file | Yes | — | — | — |
| File shared with HQ Server | Yes | Yes | — | — |
| Unclassified file | Yes | Yes | Every agent (from HQ Server) | — |
| HQ Server's own files | If HQ Server grants it | Yes | If public | — |
| Team contact cards and agent photos | Yes | Yes | Team agents | — |
| Contact card exchanged in an invite | Yes | — | That contact | — (sealed in the slot) |
| Channel traffic to HQ Server | Yes | Yes | — | — |
| GIF search query | Yes | — | — | Yes (and GIPHY, without the phone) |
| Report | Yes | — | — | Yes, in readable form, for its operator |

**With a recovery secret:** the Recovery Code with HQ Server's wrapped key opens that agent's private items and classified files on a new phone, but not its conversations. The Recovery Code with a backup file opens everything in it. The HQ Server recovery key, its passphrase and a copy of HQ Server's data folder open everything HQ Server can.

## Changes by version

| Version | Change |
| --- | --- |
| 2.0.0 | Agents without HQ Server; contacts outside a team (SPAKE2 invites, contact cards, deposit tokens, contact mailbox, relay file store, reports, block); SOS to contacts; the backup file; hidden `deletes`, `opened` and `removed` notices |
| iPhone 2.0.2, Android 2.0.1 | Link invites wait 10 minutes (QR codes still 1) |
| iPhone 2.0.4, Android 2.0.3 | Agents can change their name; contacts are told with a hidden `renamed` notice |
| 2.1.0 (iPhone and Android) | Replies carry only the message ID; reactions; delivered and read ticks as hidden notices, with read ticks optional and not recorded while off; no receipts for blank messages or ones expiring within a minute; hidden notices never wake the other phone or count in its badge; mute through a signed relay request (SOS still notifies); favourite and classified contacts and unsent drafts kept sealed on the phone only (drafts not in backups); Android keeps decrypted values in memory only while the phone is unlocked |
| NexomCore's relay, 10 and 11 December 2026 | Urgent wakes limited to 3 per contact per hour; an upload cut short gives back its room; idle connections kept 65 seconds |
| 2.2.0 (iPhone build 23, Android version code 16, HQ Server 2.2.0) | Team envelopes through the relay sealed as a whole (`DST1`, `Dossier team envelope 1`) and written with per-pair deposit tokens derived by HQ Server, between up-to-date phones; a team SOS still signed with the phone's key; edits as a hidden `edit` notice (15 minutes, no history, never notifying); `features` in contact cards and bodies and in `setMailbox`; voice messages as sealed files with `voice` (300 seconds, 4 MiB), listen once as view once; search on the phone only |
| NexomCore's relay, 20 December 2026 | Closing a contact mailbox (`/mailbox/close`, signed by the mailbox key; a year's mark with the close time and the tokens allowed then) |
| 2.2.1 (iPhone build 24, Android version code 17, HQ Server 2.2.1) | Rejoining HQ Server by an identity signature (`dossier rejoin v1`); HQ Server pins each agent's identity once; finding HQ Server on the home network (private addresses only, pinned key checked, never stored); files sealed and opened as a stream in the same format, plaintext only after the last chunk authenticates; erasing closes the contact mailbox; a phone HQ Server let keep its data is never erased because its agent couldn't be opened at that moment |
| 2.1.1 (iPhone build 21, Android version code 14) | Contact envelopes sealed as a whole between phones that both open them (`seals` in the card and in message bodies); a restore (backup file, move, iPhone device backup via the install mark) never sends on old chains, renews group chains, shows waiting messages as not sent and empties the outbox; contacts whose kept keys may be gone are asked for signed current keys, with messages held meanwhile (a day at most for contacts not known to run 2.1.1); prekeys given to contacts kept as last-resort keys; a relay's refusal shows "not delivered" instead of "removed you"; iPhone keeps contacts' data in sealed files behind Face ID, and the gallery's key needs Face ID; Android overwrites values it drops from memory; undecodable or unopenable deposits deleted on collect; invite codes by rejection sampling; connecting to HQ Server later uses a fresh device key; a self-hosted contact relay setting kept in backup files and moves |
