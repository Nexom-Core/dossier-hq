# Dossier protocol specification

This document describes what Dossier's apps, HQ Server and relays send each other, precisely enough to check the design or write a compatible implementation. It describes the apps from **2.2.1** (iPhone 2.2.1 build 24, Android 2.2.1 version code 17), HQ Server 2.2.1 and NexomCore's relay as updated on 20 December 2026 (closing a mailbox), and says where something was added in an earlier version.

The source code isn't public. Everything here was checked against the code of those versions. For why the design is the way it is, and what it protects against, see [threat-model.md](threat-model.md) and [cryptographic-design.md](cryptographic-design.md). Known inputs and outputs to test an implementation against are in [test-vectors.md](test-vectors.md).

## Contents

1. [Parties and paths](#1-parties-and-paths)
2. [Encoding rules](#2-encoding-rules)
3. [Identities, prekeys and safety numbers](#3-identities-prekeys-and-safety-numbers)
4. [Message envelopes](#4-message-envelopes)
5. [Message bodies and hidden notices](#5-message-bodies-and-hidden-notices)
6. [Contacts: invites (QR code, or link and code)](#6-contacts-invites-qr-code-or-link-and-code)
7. [Contacts: mailboxes, delivery and receipts](#7-contacts-mailboxes-delivery-and-receipts)
8. [Files in messages](#8-files-in-messages)
9. [Deleting, expiry and view once](#9-deleting-expiry-and-view-once)
10. [Relay requests](#10-relay-requests)
11. [HQ Server: the connection and its requests](#11-hq-server-the-connection-and-its-requests)
12. [Pairing, moving to a new phone, Recovery Code](#12-pairing-moving-to-a-new-phone-recovery-code)
13. [The backup file](#13-the-backup-file)
14. [Older apps and unknown fields](#14-older-apps-and-unknown-fields)

Notation: `‖` joins byte strings. `"text"` is the UTF-8 bytes of the text. `u32be`, `u64be` are big-endian unsigned integers. `HKDF(ikm, salt, info, n)` is HKDF-SHA-256 giving `n` bytes; "no salt" means HKDF's default of 32 zero bytes. `AEAD` is ChaCha20-Poly1305 (RFC 8439) with a 12-byte nonce and a 16-byte tag appended to the ciphertext. A "sealed box" is `nonce (12) ‖ ciphertext ‖ tag (16)` with a random nonce.

## 1. Parties and paths

| Party | What it is |
| --- | --- |
| **Agent** | One person's Dossier app on one phone (iPhone or Android). It holds all of its own keys. |
| **Contact** | Another agent added by QR code or by invite link and code (from 2.0). Contacts reach each other through a relay only. |
| **HQ Server** | Optional server a family or team runs (Mac, Windows or Linux). Agents paired with it form a team: team chat, groups, a shared vault, backups. |
| **Relay** | A server that holds sealed messages and files for contacts, carries the encrypted connection between a phone and its HQ Server when they can't reach each other directly, and sends push notifications. NexomCore runs one ("NexomCore's relay"); a relay of one's own can be used instead. A relay is never trusted with content. |

Messages between contacts use protocol 2 (PQXDH, then the Double Ratchet) and travel only through the relay. Team messages travel through HQ Server, and through relay mailboxes when HQ Server can't be reached.

## 2. Encoding rules

Messages are JSON, encoded as Swift's default `JSONEncoder` does (the first apps were written in Swift; today every app uses one shared engine that keeps these rules).

| Value | Encoding |
| --- | --- |
| Date | JSON number: seconds since **1 January 2001 00:00 UTC**, not Unix time. Fractions allowed. Unix time = value + 978307200 (one double-precision addition). |
| Binary data | String: standard Base64 (`+`, `/`) **with** `=` padding. |
| UUID | String, uppercase (`A1B2C3D4-0000-4000-8000-000000000001`). Readers accept either case. |
| Optional value | Left out when absent. A missing key means absent. |
| Unknown keys | Ignored by every reader (see [section 14](#14-older-apps-and-unknown-fields)). |
| Enum with values (HQ Server requests) | An object with one key, the case name: `{"setName": {"_0": "Night Owl"}}`, `{"peers": {}}`. |

Exception: relay requests and invite links use **URL-safe Base64 without padding** ("base64url") where this document says so.

**Never sign or hash JSON text.** Key order isn't fixed. Everything that is signed or bound into a seal is a text built from fields, as given below.

**Dates in signed or sealed text** are written as Unix time in Swift's `Double` description: the shortest decimal that reads back as the same double; plain notation with at least one decimal (`1763307200.0`, `1763307200.123456`) when `1e-4 ≤ |x| < 1e16`; otherwise exponent form with a sign and at least two exponent digits (`1e-05`, `1e+16`). Zero is `0.0`.

## 3. Identities, prekeys and safety numbers

**Identity.** Each agent has an Ed25519 signing key and an X25519 key. Its public identity is 64 bytes: `Ed25519 public (32) ‖ X25519 public (32)`. A public identity is accepted only if its Ed25519 half is a valid point.

**Prekey bundle** (JSON):

```json
{
  "identity": "<64 bytes, Base64>",
  "prekey":    {"id": "<1-64 bytes>", "public": "<32-byte X25519 key>",   "signature": "<64 bytes>"},
  "kemPrekey": {"id": "<1-64 bytes>", "public": "<1,184-byte ML-KEM-768 key>", "signature": "<64 bytes>"}
}
```

Each signature is Ed25519 by the identity over `"dossier prekey v2|" ‖ kind ‖ "|" ‖ id ‖ "|" ‖ public key bytes`, with `kind` `x25519` or `ml-kem-768`. A bundle is used only if both signatures verify and the lengths and IDs are as above. Prekeys are replaced every 7 days; a replaced one is kept 14 more days to open messages already sealed to it, then deleted, except (from 2.1.1) one that was given to a contact in a card, a `keys` notice or an answer to a request for keys: that one is kept for as long as the agent exists, so a contact can always start a session from it. There are no one-time prekeys.

**Pins.** An agent keeps the first identity it sees for each party (for a contact: the identity in the card from the invite, pinned as verified). A message whose PQXDH header names a different identity is held, not opened, and the party is shown as having a changed security code; nothing is sealed to them until the person accepts the new identity.

**Contact IDs.** Contacts share no account or agent IDs. Each side derives the other's ID, and its own, from the public identity:

```
contactID(identity) = UUID from SHA-256(identity)[0..16], with the version set to 4 and the RFC 4122 variant bits set
```

This ID is the conversation's ID and the `from`/`to` of envelopes between contacts. It is the same in every conversation that person has, which is why, from 2.1.1, envelopes between contacts are sealed as a whole ([section 7](#7-contacts-mailboxes-delivery-and-receipts)). A vector is in [test-vectors.md](test-vectors.md).

**Safety number** (Signal's numeric fingerprint, version 0). For each side: `h = 0x0000 ‖ identity (64) ‖ ID (16 raw UUID bytes)`, then 5,200 times `h = SHA-512(h ‖ identity)`; the first 30 bytes as six 5-byte big-endian numbers, each mod 100,000 written as 5 digits. The two 30-digit halves are joined in ascending order (by their digits) to give 60 digits, shown in groups of five. For contacts the IDs are the contact IDs above.

## 4. Message envelopes

Every message, visible or hidden, travels in an envelope. The **envelope is not encrypted**: whoever carries it (HQ Server, or a relay holding it in a mailbox) can read its fields. The body is only ever inside the seal.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | Random, per message |
| `from`, `to` | UUID | Sender and recipient. Between contacts: contact IDs. In a team: peer IDs from HQ Server, a group's ID, or the broadcast ID `D0551E40-B40A-4D2C-A000-000000000B0A`. |
| `sentAt` | date | Whole seconds (rounded) |
| `expiresAt` | date, optional | `sentAt` plus the chosen lifetime |
| `seq` | integer, always written | Delivery order set by HQ Server; senders write `0` |
| `copies` | object, always written | Protocol 1 only: peer ID → sealed copy. `{}` otherwise. |
| `ratchet` | object, optional | Protocol 2 between two parties (below) |
| `group`, `readers` | optional | Protocol 2 to a group or to every agent: the message sealed once with the sender's chain, and who it's for |
| `urgent` | bool, optional | An SOS (and HQ Server's urgent messages) |
| `attachment` | UUID, optional | The ID of the file the message carries |
| `viewOnce` | bool, optional | Its file opens once |
| `seenBy`, `opened` | optional | Set by HQ Server only (read state of broadcasts; a view-once file was opened) |
| `quiet` | bool, optional | **2.2.0**, team: an edit, not a new message. HQ Server sends no push for it. Set by the sender, in clear to HQ Server |

So whoever carries an envelope sees who it's from and to (as these IDs), when it was sent, when it expires, whether it's an SOS, whether it has a file and whether that file is view-once, and its size. In the first messages of a conversation the PQXDH header also carries the sender's public identity (below). This is what HQ Server sees of team messages, and what a relay saw of team messages left in relay mailboxes before 2.2.0 (and still sees with older apps or an older HQ Server). **Between contacts, from 2.1.1**, a phone seals the whole envelope to a contact that said it opens sealed envelopes ([section 7](#7-contacts-mailboxes-delivery-and-receipts)), and the relay then sees none of these fields. **Between team phones through the relay, from 2.2.0**, the same is done with the team label ([section 10](#team-mailboxes-sealed-envelopes-and-tokens-220)).

**Context.** Every seal binds the envelope's metadata as associated data:

```
context = id ‖ "|" ‖ from ‖ "|" ‖ to ‖ "|" ‖ sentAt ‖ "|" ‖ expiresAt
```

UUIDs uppercase, dates as Unix time in Swift's text ([section 2](#2-encoding-rules)), `-` when there's no expiry. Example: `0280D925-68CA-4661-92E7-634E0F20207E|A1B2C3D4-0000-4000-8000-0000000000A1|A1B2C3D4-0000-4000-8000-0000000000B2|1795422025.0|1795425625.0`. Changing any of these fields makes the message fail to open.

### Protocol 2: PQXDH and the Double Ratchet

Used between contacts, and between team members whose apps publish a bundle. `ratchet` is:

```json
{
  "pqxdh":  {"identity": "...", "ephemeral": "...", "prekeyId": "...", "kemId": "...", "kemCiphertext": "..."},
  "header": {"dh": "<32 bytes>", "pn": 0, "n": 0},
  "ciphertext": "..."
}
```

`pqxdh` is present on every message the starter (A) sends until B's first reply arrives, so B can start the session from any of them.

**Starting** (A, with B's verified bundle: identity `IK_B`, signed prekey `SPK_B`, ML-KEM prekey `PQSPK_B`):

```
(kemCiphertext, SS) = ML-KEM-768.Encaps(PQSPK_B)
DH1 = X25519(IK_A, SPK_B)    DH2 = X25519(EK_A, IK_B)    DH3 = X25519(EK_A, SPK_B)
SK  = HKDF(0xFF×32 ‖ DH1 ‖ DH2 ‖ DH3 ‖ SS, salt = 0×32, "DOSSIER_PQXDH_CURVE25519_SHA-256_ML-KEM-768", 32)
AD  = public identity A (64) ‖ public identity B (64)
```

`IK` here is the X25519 half of the identity. B's signed prekey is B's first ratchet key: A makes a ratchet key pair and does a first DH ratchet step against `SPK_B`.

**Ratchet** (Signal's Double Ratchet, revision 4):

```
KDF_RK(rk, dh)  = HKDF(dh, salt = rk, "dossier ratchet v1", 64)        → new root key (32) ‖ chain key (32)
KDF_CK(ck)      = HMAC-SHA-256(ck, 0x01) → message key;  HMAC-SHA-256(ck, 0x02) → next chain key
key ‖ nonce     = HKDF(message key, salt = 0×32, "dossier message keys v1", 44)   (32 ‖ 12)
ciphertext      = AEAD(key, nonce, body JSON, associated data = AD ‖ dh (32) ‖ u32be(pn) ‖ u32be(n) ‖ context)
```

At most 1,000 skipped message keys in one chain, 2,000 kept per session state, 10 states per session. Every X25519 output is checked to be non-zero (contributory). A message that doesn't open changes nothing (it's tried on a copy of the state).

### Protocol 2: Sender Keys (groups, and HQ Server to every agent)

A sender keeps one chain per group: a 32-byte chain key, an Ed25519 signing key and a random `keyId`. It hands the chain to each member in a ratcheted message whose body has `senderKey` ([section 5](#5-message-bodies-and-hidden-notices)). Each group message is sealed once:

```
message key, next chain = KDF_CK(chain)
key ‖ nonce = HKDF(message key, salt = 0×32, "dossier sender key v1", 44)
ciphertext  = AEAD(key, nonce, body JSON, associated data = context)
signature   = Ed25519(signing key, "dossier group v1|" ‖ keyId ‖ "|" ‖ iteration ‖ "|" ‖ ciphertext ‖ context)
group       = {"keyId": ..., "iteration": ..., "ciphertext": ..., "signature": ...}
```

A sender starts a new chain once someone it gave the chain to has left the group (or, for HQ Server's messages to everyone, once an agent is removed). Group messages go through HQ Server only.

### Protocol 1 (older team apps)

Still read, and written only to team members whose apps publish no bundle. Each copy in `copies` is `{"ephemeral": x.public, "box": sealed box, "prekey"?: id}`, sealed from the sender's device key `S` to the reader's device key `R` (and its weekly message key `P` when it has one) with a fresh ephemeral `x`:

```
without P: key = HKDF(X25519(x, R) ‖ X25519(S, R),              salt = SHA-256(x.pub ‖ S ‖ R),     "dossier message v1", 32)
with P:    key = HKDF(X25519(x, P) ‖ X25519(x, R) ‖ X25519(S, R), salt = SHA-256(x.pub ‖ S ‖ R ‖ P), "dossier message v2", 32)
box = random nonce ‖ AEAD(key, nonce, body JSON, associated data = context)
```

An agent that has met a party on protocol 2 never seals protocol 1 to it, and refuses protocol 1 from it sent after that. Contacts never use protocol 1.

## 5. Message bodies and hidden notices

The sealed plaintext is the JSON of a body. `text` is always written; every other field is optional and left out when absent.

| Field | Type | Since | Shown? | Meaning |
| --- | --- | --- | --- | --- |
| `text` | string | 1.0 | yes | What was written (the apps send at most 4,000 characters). Empty in a hidden notice. |
| `sos` | object | 1.0 | yes | `{latitude?, longitude?, accuracy? (metres), at (date)}`. No coordinates: location unknown. |
| `urgent` | bool | 1.0 | | An SOS (the envelope says it too). |
| `file` | object | 1.0 | yes | The file sent with the message ([section 8](#8-files-in-messages)). From iPhone 2.0.4 / Android 2.0.3 it may carry `look`. |
| `replyTo` | UUID | **2.1.0** | with the message | The message this one answers: **only its ID**. Each phone shows its own copy of the original; if it's gone (deleted, expired, view-once), the reply says it's no longer here. A reply never carries the original's text. |
| `deletes` | [UUID] | 1.0 | hidden | The sender deleted these of its own messages for everyone. |
| `senderKey` | object | 1.0 | hidden | `{keyId, iteration, chain, signing}`: a Sender Keys chain (team only). |
| `opened` | [UUID] | 2.0 | hidden | The reader opened these view-once messages of the other side. |
| `removed` | bool | 2.0 | hidden | `true`: the sender removed this contact. The receiver stops writing and shows "removed you". |
| `renamed` | string | iPhone 2.0.4, Android 2.0.3 | as a notice | The sender's new name. Shown as Dossier's own note ("Fox changed their name to Falcon"), apart from what people write. Ignored unless it's a valid name (1-40 characters, rules on scripts and invisible characters). |
| `reaction` | object | **2.1.0** | on the message | `{to: UUID, emoji?: string}`. One emoji on a message of this conversation; no `emoji` takes the sender's reaction back. Accepted only if `emoji` is exactly one emoji on Unicode's emoji list, and `to` is a message of this conversation that takes reactions (not an SOS, not Dossier's own note). |
| `received` | [UUID] | **2.1.0** | hidden | The sender's phone now has these messages of the reader's (delivered ticks). At most 500 IDs per notice. |
| `seen` | [UUID] | **2.1.0** | hidden | These were read (the conversation was on screen). At most 500 IDs per notice. |
| `seals` | bool | **2.1.1** | hidden | `true`: the sender's phone opens envelopes sealed as a whole; send to it that way from now on. A 2.1.1 phone puts it on every message to a contact. |
| `keys` | object | **2.1.1** | hidden | The sender's current prekey bundle ([section 3](#3-identities-prekeys-and-safety-numbers)). Kept only if its `identity` is the sender's pinned identity and both signatures verify; a new session to the sender then starts from it. Sent once per contact, with `seals`, in an otherwise empty notice. |
| `edit` | object | **2.2.0** | changes a message | `{to: UUID, text: string, at: date}`: the sender changed the text of its message `to` at `at` (the sender's clock). Contacts and team. Rules below. |
| `features` | [string] | **2.2.0** | hidden | What the sender's app can do: `edits`, `voice`. Contacts: on every message (and once in an otherwise empty notice); the reader keeps at most 16 names of at most 32 characters. Team phones say it in `setMailbox` instead ([section 11](#11-hq-server-the-connection-and-its-requests)). |

**Hidden notices** are ordinary sealed messages whose `text` is empty and that carry one of `deletes`, `opened`, `removed`, `renamed`, `reaction`, `received`, `seen`, (2.1.1) `seals` with `keys`, or (2.2.0) `edit` or `features`. Nothing new is visible to the relay: a notice is an envelope like any other. It is deposited without a wake-up (`wake` absent), so it never notifies the other phone; a relay can tell that a deposit without a wake-up is not a new visible message.

**How a contact's phone handles a body.** First, from any body that opens: `seals: true` marks the contact as opening sealed envelopes (2.1.1), and `features` replaces what the contact's app is known to do (2.2.0). If the body has `edit`, it is applied or held (below) and nothing else in it is read. Otherwise a valid `keys` replaces the bundle kept for it (2.1.1). Then, in this order (the first that applies; the rest of the body is ignored):

1. `removed` is `true` → the contact removed us.
2. `renamed` → their name changes here, with a note.
3. `deletes` → only messages **from that contact** with those IDs go (and their files). A notice can never delete the reader's own messages.
4. `opened` → those of **our** messages to that contact show Opened.
5. `received` or `seen` → our messages to that contact with those IDs show delivered, or read. `seen` counts as delivered too. With read ticks turned off, `seen` is not recorded at all.
6. `reaction` → set or cleared on that message.
7. Otherwise, if `text` isn't empty or there's a `file`, it's a new message.

Every notice acts only within the conversation with the contact whose identity opened it.

**Edits (from 2.2.0).** A sender may edit the text of a message it sent (a text, or a file's caption) for 15 minutes (900 seconds) after `sentAt`; the app offers Edit only then, and only when every recipient's app lists `edits` (a contact's card or `features`; a teammate's `features` in HQ Server's peer list; in a group, every member). An edit is a body with empty `text` and `edit`, sealed in the same conversation as a message would be, with the same expiry as the message it changes, deposited without a wake. In a team, its envelope has `quiet: true`. The reader applies it only if:

- the message `to` is here, from the same sender, in the same conversation, and still takes edits: not an SOS, a view-once file, a hidden notice, Dossier's own note, a message that never reached them, or one that was deleted or has expired;
- `sentAt − 120 ≤ at ≤ sentAt + 900 + 120` (seconds; both are the sender's clock);
- `at` is later than the last edit applied to that message;
- the new text, trimmed and cut to the length limit, isn't empty, unless the message has a file.

Then the message's text is replaced and it is marked edited; the old text isn't kept. An edit for a message not here yet is held (at most 200, at most 24 hours) and applied when the message arrives, never to one deleted or gone. An edit never notifies.

**Receipts (from 2.1.0).**

- A phone owes a `received` notice for each new message it stores, and a `seen` notice once the conversation is actually on screen. Owed receipts are kept with the message until they are handed to the relay (or queued to send), so a receipt isn't lost if the app stops at the wrong moment; sending one twice changes nothing.
- No receipt is owed for a message nobody could see: one whose text is blank (only whitespace, control characters or invisible characters such as U+200B-U+200F, U+2060-U+2064, U+FEFF) and has no file, or one that expires within 60 seconds of arriving. Otherwise a modified app could send such messages to learn when a phone is online.
- No receipt is ever sent about a hidden notice.
- **Read ticks off** (Settings): `seen` is neither sent nor recorded. Messages read while it's off are never reported, even if it's turned on again. `received` is still sent.
- The read-ticks setting is kept in the backup file and moves with a phone move.

## 6. Contacts: invites (QR code, or link and code)

From 2.0. Two people become contacts only by an invite one of them makes. There's no directory, phone number or username.

### The invite

The inviter (A) opens a **slot** on its relay: 16 random bytes, base64url (22 characters). A shows:

```
dossier://add?s=<slot>                          link, sent through any app; plus a 6-digit code A tells B by voice
dossier://add?s=<slot>&k=<32 random bytes>      QR code, scanned in person (k in base64url)
```

`&r=<relay URL>` is added (before `s`) only when A's relay isn't NexomCore's; without `r`, NexomCore's relay is meant. A relay URL must start with `wss://` or `ws://`. A reader finds `dossier://add` anywhere in pasted text (ignoring case) and reads up to the first whitespace, `>` or `"`. A slot must be 22 to 43 base64url characters.

The code is 6 decimal digits from the OS random generator: from 2.1.1 a 32-bit random number is drawn again while it is 4,294,000,000 or more, and the code is that number mod 1,000,000, so every code is equally likely (before, the plain remainder made codes below 967,296 very slightly likelier). A QR invite waits 1 minute for an answer, a link invite 10 minutes; once answered, the exchange has 5 minutes. Making or opening an invite needs Face ID, a fingerprint or the phone's screen lock (in the apps).

### The exchange

Both sides run SPAKE2 over the Ed25519 group, as implemented by the RustCrypto `spake2` crate version 0.4.0 (compatible with python-spake2; **not** the RFC 9382 encoding). Each SPAKE2 message is 33 bytes: `0x41` ("A", inviter) or `0x42` ("B", guest), then a compressed Edwards25519 point. The shared output is 32 bytes.

```
password  = "qr:" ‖ k (32 bytes)        for a QR code
          = "code:" ‖ the 6 digits      for a link (the typed code, trimmed)
idA       = "dossier contact inviter"   (A is SPAKE2 side A)
idB       = "dossier contact guest"
spakeKey  = SPAKE2 output (32 bytes)
key       = HKDF(spakeKey, salt = the slot's base64url text as ASCII bytes, "dossier contact invite v1", 32)
cardKey(A → B) = HKDF-Expand(PRK = key, info = "inviter card", 32)
cardKey(B → A) = HKDF-Expand(PRK = key, info = "guest card", 32)
sealed card    = random nonce (12) ‖ AEAD(cardKey, nonce, card JSON, associated data = "dossier contact|" ‖ slot)
```

The `qr:` and `code:` prefixes keep the two kinds of secret apart. The card key is derived with HKDF-Expand only, using `key` directly as the pseudorandom key.

Messages on the slot are JSON strings:

```json
{"t": "spake", "m": "<33 bytes, Base64>"}
{"t": "card",  "c": "<sealed card, Base64>"}
```

Order of play:

1. A opens the slot (`/invite/open`, with `"link": true` for a link invite) and posts its SPAKE2 message.
2. B picks a random 32-byte **guest secret** (the slot then takes nothing from anyone else) and posts its SPAKE2 message.
3. B reads A's message, finishes SPAKE2 and posts its sealed card. That card is the key confirmation: it opens only with the key from the same password.
4. A reads B's message and card. If the card doesn't open (a wrong code), or a second SPAKE2 message comes, or B's identity is one A blocked, A closes the slot: there's no second guess. Otherwise A's app shows B's name and photo and asks.
5. Only if A taps **Accept** does A post its own sealed card. Decline closes the slot. A sends nothing that depends on the key before B's card has opened.
6. B opens A's card. Both keep the other as a contact, with its identity pinned as verified.
7. B sends a hidden first message (an empty body) so the PQXDH session starts while the card's prekeys are fresh.

Someone with the link but not the code, or a relay playing either side, gets one online guess per invite (1 in 1,000,000). A QR secret can't be guessed.

### The card

```json
{
  "name": "Kestrel",
  "photo": "<the agent's photo, at most 64 KB>",
  "identity": "<64 bytes>",
  "bundle": { ...prekey bundle... },
  "relay": "wss://...",
  "mailbox": "<32-byte Ed25519 public key of its contact mailbox>",
  "token": "<32 random bytes: the deposit token for the other side>",
  "seals": true
}
```

`photo`, `bundle` and `seals` are optional. `seals` (2.1.1) says the phone opens envelopes sealed as a whole, so the other side seals to it from the first message; a 2.1.1 phone keeps the prekeys of the bundle in its card for as long as the agent exists. A card is refused unless the name isn't blank and is at most 40 characters, the photo is at most 64 KB, the identity is valid, `mailbox` and `token` are 32 bytes and `relay` starts with `wss://` or `ws://`. Photos are decoded at most 512 pixels on a side and refused above 20,000.

Adding someone who is already a contact (the same identity) replaces the old entry; what this phone had marked about them (favourite, classified, muted, SOS) stays.

## 7. Contacts: mailboxes, delivery and receipts

**The contact mailbox.** From 2.0 each agent has a random 32-byte seed, kept on the phone, that gives an Ed25519 **mailbox key**. Its mailbox name on the relay is `base64url(SHA-256(mailbox public key))` (43 characters). It doesn't change with the device key. All of an agent's contacts write to this one mailbox.

**Deposit tokens.** Each side makes a random 32-byte token for each contact and gives it in its card. The owner registers only `base64url(SHA-256(token))` with its relay, in a signed collect ([section 10](#10-relay-requests)). Holding a token is the permission to deposit: deposits by token aren't signed. Removing or blocking a contact re-registers the list without its token; the relay then refuses that token at once and deletes what it left waiting, messages and files.

**Sending.** The sender seals the body for the contact's pinned identity ([section 4](#4-message-envelopes)), keeps the new session state **before** sealing anything else (so two messages can never use the same key), and deposits it to the contact's relay with the contact's token, as standard Base64 of either the **sealed envelope** below (2.1.1, to a contact that said `seals`) or the envelope JSON. Visible messages ask for a wake-up (`wake: "message"`; an SOS `"urgent"`); hidden notices ask for none.

The relay's answer decides what happens:

| Answer | Meaning | The sender's phone |
| --- | --- | --- |
| 200 | Kept | Done ("sent" tick) |
| 403 with `closed: true` (from 2.2.1) | The owner closed the mailbox (Dossier erased there) while this token was allowed | Show the contact as **no longer here**; nothing more is waiting for them |
| 403 | The mailbox has a token list without this token (they removed or blocked us), or the relay refuses | From 2.1.1: show the contact as **not delivered** and mark waiting messages not sent; writing stays possible and the mark clears once a deposit to them is accepted. Before 2.1.1: "removed you", nothing more sent |
| 410 | The relay doesn't know the mailbox (never collected, or dropped) | Keep it, try later |
| 507 | Mailbox full (or the relay is full) | Keep it, try later |
| 429, network error | Busy | Keep it, try later |

Messages kept for later go out in order: while any message for a contact waits, later ones (including notices) queue behind it, so a delete or receipt never overtakes the message it's about.

"Removed you" is shown only after the contact's own sealed `removed` notice (from 2.1.1), never because of a relay's answer, so a relay can't make two people stop writing to each other for good.

### Sealed envelopes (2.1.1)

```
e       = fresh X25519 key pair, one per envelope
R       = X25519 half (last 32 bytes) of the recipient's public identity
shared  = X25519(e, R)                              refused if all zero
key     = HKDF(shared, salt = e.pub ‖ R, "Dossier contact envelope 1", 32)
aad     = "DSE1" ‖ e.pub ‖ R
sealed  = "DSE1" ‖ e.pub (32) ‖ AEAD(key, nonce = 0x00×12, envelope JSON, aad)
```

The info label begins with a capital `D`. The nonce is zero because each key seals one envelope. The deposit's `blob` is standard Base64 of `sealed`. An envelope in clear is JSON and starts with `{`, so a reader tells the two apart by the first four bytes `DSE1`. The seal carries nothing about the sender: the envelope inside must still open with the session of the contact its `from` names (section 4), so a sealed envelope can't pass as another contact's. A vector is in [test-vectors.md](test-vectors.md).

A phone seals to a contact only after that contact said it opens them: `seals: true` in its card, or in any body from it (section 5). It keeps sending envelopes in clear to every other contact, and reads both kinds.

### Asking for keys after a restore (2.1.1)

After a restore every session starts again from the bundle kept for each contact (section 13). For a contact whose phone may have deleted those prekeys (its card had no `seals` and no `keys` came from it since), the restored phone holds what is written to it (shown waiting, not sealed) and asks for its current keys with a **key notice**. Key notices are deposited like envelopes, always sealed as above to the contact's identity, with no `wake`. Their JSON:

```json
{"keysFrom": "<the sender's contact ID>", "ask": true, "nonce": "<32 random bytes, Base64>"}
{"keysFrom": "<the sender's contact ID>", "keys": { ...prekey bundle... }, "nonce": "<the ask's nonce>", "signature": "<64 bytes>"}
```

The answer's `signature` is Ed25519 by the answerer's identity over the text

```
"dossier keys answer v1|" ‖ from ‖ "|" ‖ to ‖ "|" ‖ b(nonce) ‖ "|" ‖ b(keys.identity) ‖ "|" ‖ keys.prekey.id ‖ "|" ‖ b(keys.prekey.public)
    ‖ "|" ‖ keys.kemPrekey.id ‖ "|" ‖ b(keys.kemPrekey.public)
```

where `from` is the answerer's contact ID, `to` the asker's (uppercase UUIDs), and `b` is base64url without padding. Rules:

- An ask repeats the same nonce until it's answered. A phone asks one contact at most once every 10 minutes and three times in all; a contact that has said `seals` is then asked once more for each further day.
- A 2.1.1 phone answers an ask from a kept contact at most once every 10 minutes, with its current bundle (whose prekeys it then keeps for good) and the ask's nonce.
- An answer is taken only while the phone is waiting for that contact's keys, only with the nonce of its last ask, only if the signature verifies with the contact's pinned identity, and only if `keys.identity` is that identity and the bundle's own signatures verify. Anything else is ignored.
- When keys come, or a message from the contact gives the session fresh keys, what was held is sealed and sent, once. A contact that hasn't said `seals` is waited for at most a day; then what was held is sealed from the bundle in its card, as a 2.1.0 phone would. If the contact's relay refuses an ask (403), what was held shows as not delivered.
- While a contact's keys are awaited, receipts, renames and the `removed` notice to it are not sent.


**Receiving.** The owner collects its mailbox with a signed request, which also registers its token hashes and push token. For each envelope:

- A deposit starting with `DSE1` is opened with this phone's identity (2.1.1); anything else is read as JSON. If it opens to a key notice, it's handled as above.
- From 2.1.1, a deposit that isn't valid Base64, a sealed one that doesn't open, and one that is neither an envelope nor a key notice are acknowledged at once, so the relay deletes them. Only sealed deposits collected while the identity can't be read (the phone locked) are left for later. A later format must therefore only be sent to phones that said they read it, as `seals` is.
- `from` must be a kept contact, and the envelope must open with that contact's pinned identity; anything else is dropped. Envelopes already held (by `id`) are skipped.
- The body is handled as in [section 5](#5-message-bodies-and-hidden-notices).
- A file's name is reduced to one safe file name before anything uses it: control characters removed, `/ \ : * ? " < > |` replaced by `_`, at most 200 characters, trailing dots and spaces removed, Windows device names prefixed with `_`, and `File` if nothing is left.
- What was collected is saved, and only then acknowledged, so the relay deletes it. If the phone can't save (it locked meanwhile), nothing is acknowledged and it's collected again next time.

**SOS to contacts.** An SOS goes, sealed like any message with `sos` and `urgent: true`, to each contact marked as an SOS contact, with `wake: "urgent"`. The relay sends its fixed "Urgent: open Dossier now." alert. Muting never silences an SOS, but NexomCore's relay (from 10 December 2026) wakes a phone for at most 3 urgent deposits per contact per clock hour; later ones that hour are kept and delivered without a wake-up. The recipient's alert shows when the SOS was raised (2.1.1).

**Mute (from 2.1.0).** Notifications don't say who wrote, so the phone can't filter them; instead it tells its relay which contacts' tokens shouldn't wake it (`/mailbox/mute`, [section 10](#10-relay-requests)), sending the whole list each time it changes and when the app starts. The relay already knows these token hashes; it learns only that some are muted. Deposits from a muted token still count in the icon number. An SOS still wakes the phone. The contact isn't told.

**Remove, block, report.** Remove sends a hidden `removed` notice, then drops the token. Block drops the token without a notice (the blocked person's phone then sees its messages as not delivered, from 2.1.1) and keeps the identity on a blocked list, so an invite answered by that identity is refused (a new installation has a new identity, so this isn't a guarantee). Report sends the reported mailbox's name, a note (at most 2,000 characters) and only the messages the reporter chose (`{text, sentAt, fromThem}`), **in the clear**, to the reported contact's relay, then blocks. Reports can't be verified (there's no message franking).

## 8. Files in messages

**Sealing.** The sender picks a random 32-byte file key `k` and a random file ID. The file is split into 256 KiB (262,144-byte) chunks; an empty file is one empty chunk. Chunk `i` (from 0):

```
nonce = 0x00000000 ‖ u64be(i)
aad   = "dossier file v1|" ‖ file ID (uppercase) ‖ "|" ‖ i (decimal) ‖ "|" ‖ ("last" for the final chunk, else "more")
chunk = AEAD(k, nonce, plaintext chunk, aad)
```

The sealed file is the sealed chunks one after another (each but the last is 262,160 bytes). A changed, reordered, swapped or cut-short file fails to open. At most 100 MiB (104,857,600 bytes) before sealing.

From 2.2.1 the apps seal and open files a few chunks at a time (streaming), in this same format, so older and newer apps read each other's files. An opened file becomes readable only once its last chunk has opened and its size matches `size`.

**The body's `file`:**

| Field | Meaning |
| --- | --- |
| `id` | The file ID (the envelope's `attachment` is the same ID, in the clear) |
| `name` | Chosen by the sender; made safe on receipt ([section 7](#7-contacts-mailboxes-delivery-and-receipts)) |
| `size` | Size before sealing |
| `type` | Media type, optional (at most 100 characters kept) |
| `key` | `k`, 32 bytes |
| `viewOnce` | Optional ([section 9](#9-deleting-expiry-and-view-once)) |
| `relayFile`, `fetch` | Contacts only: the file's ID in the relay's file store, and the 32-byte fetch token |
| `look` | Contacts only, optional (from iPhone 2.0.4 / Android 2.0.3): `{preview, width, height, seconds?}`, a photo's or video's small picture shown while the file comes |
| `voice` | Optional (**2.2.0**): a voice message's length in seconds, as the sender says. The file is AAC in M4A, named `Voice message.m4a`, type `audio/mp4`. The sender's engine refuses more than 300 seconds or 4 MiB (4,194,304 bytes); a reader shows a file with `voice` as a voice message only if its length is above 0 and at most 301 seconds (rounding) and its size at most 4 MiB, otherwise as a plain file. An older app sees an ordinary audio file |

`look.preview` is a JPEG of at most 24 KiB; `width` and `height` 1 to 20,000; `seconds` (a video's length) finite and 0 to 1,000,000. It travels **inside the sealed body**, so only the reader sees it; anything else is dropped, and it is never sent or kept for a view-once file. On the phone it is kept apart from the message, sealed like a file (chunk format above, same file ID) with its own key `SHA-256("dossier preview" ‖ k)`.

**To a contact** (through the relay): the sender uploads the sealed file to the contact's relay with the contact's deposit token and `SHA-256(fetch token)` ([section 10](#10-relay-requests)), gets the relay's file ID, then sends the message carrying `relayFile`, `fetch` and `k`. The reader downloads it from its relay with the fetch token. The relay deletes the file once it has been sent whole, or after 30 days, or when the mailbox drops that contact's token. A file whose message is deleted before it was fetched stays sealed on the relay until one of those happens.

**In a team** (through HQ Server): `attachBegin {id, size}` (the sealed size), `attachChunk` frames with the sealed bytes as the body, `attachEnd`, then the message. HQ Server accepts a message naming a file only if that sender uploaded it completely and no other message names it, serves it only to the message's sender and readers, and deletes it with the message; an upload no message names within an hour is deleted.

In contact chats, apps show a picture without being asked only if its bytes are a real JPEG, PNG or GIF (at most 20 MiB), whatever its name says.

## 9. Deleting, expiry and view once

**Delete for everyone.** Only a message's sender can delete it for everyone. Between contacts this is a hidden `deletes` notice; the reader applies it only to messages from that sender. In a team, `deleteMessages` asks HQ Server, which deletes only the sender's own messages (a reader's request deletes its own copy only). Deleting is deletion, not cryptographic erasure: a reader keeps whatever it already decrypted or copied elsewhere.

**Expiry.** `expiresAt` is bound into every seal, so a carrier can't change it. Each phone deletes an expired message, and its file, the next time it reads its messages; HQ Server deletes expired team messages and their files. Both phones must honour it; a modified app need not.

**View once.** Only photos, videos and PDFs (a media type `image/…`, `video/…` or `application/pdf`, or one of the extensions `jpg jpeg png heic heif gif webp mov mp4 m4v pdf`), and from 2.2.0 voice messages ("listen once"; only to one agent or contact whose app lists `voice`, never a group, everyone or HQ Server). The body's `file.viewOnce` and the envelope's `viewOnce` are `true`.

- The sender's phone doesn't keep the file and can't open it.
- The reader opens it once, in Dossier's own viewer (no share, no save, screenshots blocked where the system allows). Then the sealed copy is deleted from the phone, the reader's app wipes the decrypted copy when the viewer closes, and an `opened` notice goes back (contacts) or `openedOnce` is sent to HQ Server, which deletes its copy at once.
- No preview (`look`) is sent for a view-once file, and a reply to it shows only "Photo", "Video", "PDF" or "File".
- View once is enforced by the reader's app: a modified app can keep what it shows.

## 10. Relay requests

All relay requests except file transfers are HTTPS `POST` with a JSON body, to `https://<relay host>/<path>` (`http://` for a `ws://` relay). Base64 in this section is base64url without padding unless stated.

### Signed requests

A signed request carries:

| Field | Meaning |
| --- | --- |
| `key` | The signer's Ed25519 public key (base64url, 43 characters; only the canonical spelling is accepted) |
| `ts` | Unix time in seconds; accepted within ±300 seconds of the relay's clock |
| `nonce` | 16 random bytes (the relay accepts 16-64 base64url characters); single use per key |
| `v` | `2` |
| `sig` | Ed25519 signature (base64url) of `"dossier relay v2\|" ‖ relay name ‖ "\|" ‖ text` |

The **relay name** is the relay URL's host in lower case, with `:port` only when the URL names a port (`relay.example.net`, `127.0.0.1:8080`). The relay checks the signature against its own configured name (or, if its operator didn't set one, the request's `Host` header), never a name the request brings, so a request signed for one relay can't be replayed to another. Every released app signs this bound form; a relay can be configured to also accept the unbound `text` from pre-release apps. Nonces are remembered for 10 minutes.

The `text` for each request (`ts` and `nonce` as in the body; lists joined with `,`):

| Path | Signer (`key`) | Signed text | Other body fields |
| --- | --- | --- | --- |
| `/mailbox/collect` | Mailbox owner | `collect\|ts\|nonce\|push\|allow` and, when `tokens` is sent, `\|` ‖ the sorted token hashes | `push?`, `allow?`, `tokens?` |
| `/mailbox/ack` | Mailbox owner | `ack\|ts\|nonce\|id1,id2,…` (in the order sent) | `ids` |
| `/mailbox/mute` (2.1.0) | Mailbox owner | `mute\|ts\|nonce\|` ‖ the sorted token hashes | `muted` |
| `/mailbox/close` (2.2.1) | Mailbox owner | `mailbox-close\|ts\|nonce\|` | none |
| `/mailbox/deposit` (team) | The sender's mailbox key, sent as `from` instead of `key` | `deposit\|ts\|nonce\|to\|D\|wake` | `to`, `blob`, `wake?` |
| `/invite/open` | Inviter's contact mailbox key | `invite-open\|ts\|nonce\|slot` | `slot`, `link?` |
| `/invite/send` (inviter) | same | `invite-send\|ts\|nonce\|slot\|D` | `slot`, `blob` |
| `/invite/fetch` (inviter) | same | `invite-fetch\|ts\|nonce\|slot` | `slot` |
| `/invite/close` | same | `invite-close\|ts\|nonce\|slot` | `slot` |
| `/gif/search` | A mailbox key with a mailbox on this relay, or HQ Server's relay key | `gif\|ts\|nonce\|offset\|q` | `q` (at most 50 characters), `offset` (0-4,999) |

where:

- `push` is `token:1` (Apple's sandbox) or `token:0`, or `-`; the body's `push` is `{"token": …, "sandbox": bool}`. The token is Apple's (64-200 lowercase hex digits) or Firebase's (`<instance>:<token>`).
- `allow` is the sorted list of team senders' mailbox keys (base64url) allowed to deposit, without the owner's own, or `-` to leave it as it was. Contacts' collects send `-`.
- token hashes are `base64url(SHA-256(token))`, sorted, without duplicates. `tokens: []` registers an empty list (the text then ends with `|`).
- `D` is `base64url(SHA-256(blob text))`, the hash of the Base64 or JSON text exactly as sent.
- `wake` is `message`, `urgent` or `-`.

### Mailboxes

| Request | Answer |
| --- | --- |
| `collect` | `{"items": [{"id": "<16 characters>", "blob": "…"}]}`: everything waiting. Collecting creates the mailbox if needed and keeps it alive. |
| `ack` | `{"ok": true}`; the relay deletes those items |
| `close` (2.2.1) | `{"ok": true}`, also for a mailbox the relay doesn't have (nothing is kept then). 403 if signed before the owner's last collect. The relay deletes what waits and keeps, for a year, the mailbox ID, the close's `ts` and the token hashes registered then. Deposits and file uploads by one of those tokens are answered 403 `{"error": "mailbox closed", "closed": true}`; any other token gets the answer for an unknown mailbox. A collect signed at or before the close's `ts` is answered the same 403; a later one reopens the mailbox. An older relay answers 404: the app then sends a collect with `tokens: []`. |
| `mute` | `{"ok": true}`; 410 if the mailbox isn't known. Replaces the whole muted list. An older relay answers 404; the app tries again later and nothing else depends on it. |
| `deposit` (contact) | Unsigned: `{"to": "<mailbox name>", "token": "<32 bytes, base64url>", "blob": "<base64 of the envelope JSON>", "wake"?: "message" or "urgent"}`. Answers as in [section 7](#7-contacts-mailboxes-delivery-and-receipts). |
| `deposit` (team) | Signed, as above; refused (403) unless the owner allowed `from`. From 2.2.0, between up-to-date phones, a team deposit is instead unsigned and by token, exactly as a contact's (below). |

A contact's deposit is never dropped by the relay to make room: past the limits it's refused (507) and the sender keeps it. A deposit by token with `wake: "urgent"` wakes the owner's phone at most 3 times per token per clock hour (NexomCore's relay from 10 December 2026; an operator can change the number); past that it's kept and counted but wakes nobody. Muting doesn't stop those 3. A team sender's oldest messages make room instead. A deposit with a wake-up wakes the owner's phone through Apple or Google with a fixed, generic alert, and the number of visible items waiting as the iPhone's icon count; a hidden notice (no wake) isn't counted.

The relay's defaults today (an operator can change them): 96 KB per deposit; per contact 500 messages and 16 MB waiting and 60 deposits a minute; per mailbox 2,000 messages and 64 MB from contacts, up to 500 tokens; team senders 50 waiting and 20 a minute each, 200 items and 4 MB per mailbox; items kept 30 days; a mailbox nobody collects for 30 days is dropped (a year if it has registered contacts' tokens); 120 requests a minute and 20 new mailboxes an hour per address (IPv6 counted by its /64); wake-ups at most 20 a minute per mailbox and 60 an hour per phone.

### Invite slots

| Request | Body | Answer |
| --- | --- | --- |
| `/invite/open` | signed | `{"ok": true, "expires": <ms since 1970>}`; 409 if the slot exists. 30 opens an hour per key. |
| `/invite/send` | inviter: signed, `blob`; guest: `{"slot", "guest", "blob"}` | `{"ok": true}`. The first guest's `guest` (32 bytes, base64url) claims the slot; anyone else gets 409. |
| `/invite/fetch` | inviter: signed; guest: `{"slot", "guest"}` | `{"messages": ["<slot message JSON>", …]}`, each handed over once |
| `/invite/close` | signed | `{"ok": true}`; the slot and what it held are gone |

`blob` is the slot message's JSON text (at most 192 KB). At most 4 messages wait in each direction. A slot that isn't answered within 1 minute (10 for `link: true`) is gone (410); once a guest has answered, it lives 5 more minutes. The relay can't read or check what passes through a slot.

### File store (contacts)

```
POST /files/upload?to=<mailbox name>
     x-deposit-token: <the contact's deposit token, base64url>
     x-fetch-hash:    <base64url(SHA-256(fetch token))>
     Content-Length:  <sealed size>
     body: the sealed file
  → 200 {"id": "<22 characters>"} · 403 not a token of that mailbox · 413 too big · 429 · 507 full

GET  /files/get?id=<id>
     x-fetch-token: <fetch token, base64url>
  → 200 the sealed bytes, then the relay deletes the file · 404 for anything else
```

Defaults: 101 MiB per sealed file; 200 uploads per token a day; 500 MB waiting per mailbox; 2 GB uploaded per address a day; 30 days. An upload that fails or is cut short gives back the room it reserved (from 10 December 2026). A refusal (403) is shown by a 2.1.1 phone as "not delivered", not "removed you".

### Reports

`POST /report {"mailbox": <name>, "note": <text>, "messages": [{"text", "sentAt", "fromThem"}]}`, unsigned, at most 10 an hour per address. Kept for the relay operator to review for 90 days.

### HQ Server through the relay

HQ Server has an Ed25519 relay key; its ID on a relay is `base64url(SHA-256(public key))`.

```
HQ Server → relay   WebSocket /host?key=<public key>
relay → HQ Server   {"type": "challenge", "nonce": <32 random bytes, base64url>}
HQ Server → relay   {"type": "auth", "v": 2, "sig": <Ed25519 of bound "host:" ‖ nonce>}      within 10 seconds
relay → HQ Server   {"type": "ready", "vault": <its ID>}

phone → relay       WebSocket /connect?vault=<ID>
relay → HQ Server   {"type": "session", "id": <random>}
HQ Server → relay   WebSocket /accept?session=<id>&vault=<ID>&v=2&sig=<Ed25519 of bound "accept:" ‖ id>
```

The relay then passes every WebSocket message between the two unchanged; what passes is the encrypted connection of [section 11](#11-hq-server-the-connection-and-its-requests), so a relay that changes anything breaks it. On its control connection HQ Server may ask for pushes to its agents: `{"type": "push", "kind": …, "targets": [{token, sandbox, badge?}]}`, with `kind` one of `message`, `broadcast`, `urgent`, `test`, `sos`. The relay sends only fixed texts for these kinds; message content never goes through a push.

When HQ Server can't be reached, team members leave sealed envelopes in each other's mailboxes. A team member's mailbox key is the Ed25519 key whose seed is `HKDF(device X25519 private key, no salt, "dossier mailbox signing v1", 32)`; HQ Server lists the members' mailbox keys to each other, and each owner allows exactly those in its collect.

### Team mailboxes: sealed envelopes and tokens (2.2.0)

Between two phones on 2.2.0 or later, with HQ Server 2.2.0:

```
K          = HKDF(HQ Server's X25519 identity private key, no salt, "dossier team deposit tokens v1", 32)
token(a→b) = HMAC-SHA-256(K, "dossier team deposit v1|" ‖ a ‖ "|" ‖ b ‖ "|" ‖ a's device public key (32))
R          = X25519 half of the recipient's identity (from its bundle in HQ Server's list)
key        = HKDF(X25519(e, R), salt = e.pub ‖ R, "Dossier team envelope 1", 32)
aad        = "DST1" ‖ e.pub ‖ R
sealed     = "DST1" ‖ e.pub (32) ‖ AEAD(key, nonce = 0x00×12, envelope JSON, aad)
```

`a`, `b` are agent IDs as uppercase UUIDs. This is the construction of section 7 under its own label and marker, so a team envelope never opens as a contact's or the other way round. Vectors are in [test-vectors.md](test-vectors.md).

- A phone says it takes these with `seals: true` in `setMailbox` (section 11). HQ Server derives tokens only between two phones it has on record so; its peer list then gives each phone `depositToken` = token(me→peer) on each such peer, `myTokens` = the sorted base64url SHA-256 of token(peer→me) for each such peer, and `mySeals`.
- **Collect:** the owner sends its `allow` list (its teammates' mailbox keys, as before) and `tokens` = `myTokens` in one signed collect. A relay that refuses the collect with tokens (one older than 2.0) is asked again without them.
- **Deposit:** `{"to", "token", "blob": Base64 of sealed, "wake"?}`, unsigned, as a contact's deposit. Visible messages wake with `message`; hidden notices and edits have no `wake`. Only if the relay answers 409 or 410, or an answer the token deposit doesn't use (a relay older than 2.0, or the recipient hasn't collected with tokens yet), does the phone deposit the same sealed blob signed with its mailbox key; on 403, 507, 429 or a network error it keeps it and tries later.
- **SOS:** sealed the same way, but always deposited signed with the phone's mailbox key with `wake: "urgent"`, so the relay's per-token limit on urgent wakes never applies to it.
- **Reading:** a deposit starting with `DST1` is opened with the phone's identity (left on the relay while the identity can't be read); anything else is read as JSON. A deposit that can't be decoded, opened or read as an envelope is acknowledged, so deleted. The envelope is then checked as always: from a listed agent, to this phone, opening against that agent's pinned identity.
- With an older app on either side, an older HQ Server, or a relay before 2.0, team deposits are as before: the envelope JSON, signed.

## 11. HQ Server: the connection and its requests

**Frames.** On TCP, and in each relay WebSocket message: `u32be length ‖ payload`, payload at most 4 MiB. Inside the encrypted connection each request or response is `u32be header length ‖ header JSON ‖ body` (raw bytes, used for file chunks of 256 KiB).

**Handshake** (the phone speaks first). HQ Server's long-term X25519 key `S` comes from the pairing invite; the phone's device key `D` was registered at pairing; `e`, `E` are fresh per connection.

```
DSV1  phone → HQ Server:  "DSV1" ‖ D.pub ‖ e.pub                                (68 bytes)
      HQ Server → phone:  "DSV1" ‖ E.pub                                        (36 bytes)
      salt = SHA-256("DSV1" ‖ D.pub ‖ e.pub ‖ S.pub ‖ E.pub)
      ikm  = X25519(e, E) ‖ X25519(D, S)

DSV2  phone → HQ Server:  "DSV2" ‖ D.pub ‖ e.pub ‖ ML-KEM-768 public key           (1,252 bytes)
      HQ Server → phone:  "DSV2" ‖ E.pub ‖ ML-KEM-768 ciphertext                   (1,124 bytes)
      salt = SHA-256("DSV2" ‖ D.pub ‖ e.pub ‖ S.pub ‖ E.pub ‖ KEM public key ‖ KEM ciphertext)
      ikm  = X25519(e, E) ‖ X25519(D, S) ‖ KEM shared secret

phone → HQ Server key = HKDF(ikm, salt, "dossier vault device->server", 32)
HQ Server → phone key = HKDF(ikm, salt, "dossier vault server->device", 32)
```

HQ Server's first sealed message is `dossier-vault-ready`; the phone sends nothing until it opens to exactly that (otherwise the other end doesn't hold HQ Server's key). Each direction then seals with `AEAD(key, 0x00000000 ‖ u64be(counter), plaintext, no associated data)`, counters from 0 (HQ Server's confirmation is its message 0), no nonce sent. Anything that doesn't open ends the connection. A phone uses DSV2 once its HQ Server says it speaks protocol 2 (in the invite's `pq`, or `protocolVersion: 2` in its peer list) and from then on refuses a DSV1 reply. All-zero X25519 results are refused.

**Requests** are one at a time, each answered once (a download with several frames). They are enums ([section 2](#2-encoding-rules)): `pair`, `restore`, `list`, `makeFolder`, `uploadBegin`/`uploadChunk`/`uploadEnd`, `reseal`, `download`, `attachBegin`/`attachChunk`/`attachEnd`, `attachment`, `delete`, `rename`, `move`, `peers`, `setName`, `sendMessage`, `fetchMessages`, `deleteMessages`, `ackMessages`, `openedOnce`, `registerPush`, `testPush`, `saveGroup`, `setGroupPhoto`, `leaveGroup`, `unpair`, `setRecovery`, `startTransfer`, `syncItems`, `deleteItems`, `generalNotes`, `setPhoto`, `photos`, `setMailbox`, `setCard`, `setPrekey`, `setBundle`, `rotateKey`, and the retired `syncMarks` and `syncContacts` (answered with empty lists; nothing kept). Before any request HQ Server checks that its device list wasn't rolled back, that the key isn't revoked (answer `revoked`: the phone erases Dossier's data, or from 2.0 with `keepData` only the team's), and that the key belongs to a paired device (otherwise only `pair` or `restore`).

**2.2.1 fields.** The peer list carries `port`, the port HQ Server listens on; phones store that, never the port of an address they found nearby. A `setBundle` whose identity differs from the one HQ Server pinned for the agent is refused (the pin is cleared only by a Restore or a move).

**2.2.0 fields.** `setMailbox` carries, besides the mailbox key (`_0`), `seals: true` (the app takes sealed team deposits by token) and `features` (what the app can do: `edits`, `voice`); an older HQ Server ignores both. HQ Server keeps at most 16 features per device, each 1 to 32 characters of letters, digits and `-`. Its peer list then carries, per peer, `features` (for HQ Server itself: `edits` and `voice`) and, between phones that both said `seals`, `depositToken`; and for the asking phone `myTokens`, `mySeals` and `myFeatures` (what HQ Server has on record for it, so it can say it again if that differs). See [section 10](#team-mailboxes-sealed-envelopes-and-tokens-220). A team edit's envelope carries `quiet: true`, and HQ Server sends no push for it.

HQ Server stores and forwards envelopes it can't open, except those addressed to HQ Server itself and what agents chose to share with it (items or vault files sealed with an extra copy for HQ Server, unclassified files, General notes). Copies for HQ Server are sealed to its X25519 key with an ephemeral key (`"dossier share with hq v1"`) and, from protocol 2, an ML-KEM-768 encapsulation to its KEM key mixed in (`"dossier share with hq v2"`). Details of HQ Server's vault, items and storage are in [cryptographic-design.md](cryptographic-design.md).

## 12. Pairing, moving to a new phone, Recovery Code

**Pairing invite.** HQ Server's QR code and pairing link: `dossier://pair?d=<base64url, no padding, of the invite JSON>`.

| Field | Meaning |
| --- | --- |
| `version` | Always `1`; others are refused |
| `server` | `{name, host, port, service, serverKey (32 bytes), altHosts?, relayURL?, relayVault?, relayURLs?, pq?}` |
| `token` | 32 random bytes, single use, valid 10 minutes; a new invite cancels the previous one |
| `expires` | date |
| `transfer`, `sealedAgentKey`, `movePackage`, `moveKey` | A move to a new phone (below) |
| `ownAgents` | HQ Server 2.0: an agent that started on its phone may connect and keep its ID |
| `rejoin` | HQ Server 2.2.1: an agent it still lists, or holds after it left, may pair again as itself with a proof (below) |

A reader refuses an invite whose `serverKey` or `token` isn't 32 bytes. A pairing link opened from another app is paired only after the person confirms HQ Server's name and address.

**Pairing:** handshake with `serverKey`, then `pair {token, deviceName, platform?, agent?, rejoin?}` (`agent` from 2.0: the phone's own agent ID) → `paired {serverName, agent?}`.

**Rejoining (2.2.1).** Only to an invite that says `rejoin`, a phone with its own agent adds `rejoin`: its identity's Ed25519 signature (64 bytes) over

```
"dossier rejoin v1" ‖ u32be(len) ‖ serverKey ‖ u32be(len) ‖ token ‖ u32be(16) ‖ agent ID (16 raw bytes) ‖ u32be(len) ‖ device public key
```

HQ Server checks it with strict Ed25519 verification against the identity in the bundle it pinned for that agent. With a good proof, an agent it lists, or holds after it left with its data, moves to the new device key (`paired`, the same agent ID); the old key is then treated as one that left. A revoked or departed key is never accepted as the new key. Without a good proof HQ Server answers as before (the agent is known, or held). The code is used up only when pairing succeeds; the statement names the code, this HQ Server and the new device key, so a proof can't be used again or elsewhere.

**Moving to a new phone.** The old phone asks `startTransfer` → `transfer {token, key, expires}` (single use, 5 minutes). It seals its agent key as `nonce ‖ AEAD(key, nonce, agentKey, aad = "agent transfer") ‖ tag` (`sealedAgentKey`), and uploads its identity, prekeys, sessions and history as a file sealed with a fresh 32-byte `moveKey` in the file format of [section 8](#8-files-in-messages) (`movePackage` is its ID). Both keys are only in the QR code on the old phone's screen: HQ Server stores the package but can't open it, and lets only the new phone of the same agent fetch it. The new phone pairs with the token → `transferred {serverName, key}`; the old phone's key is revoked.

**Recovery Code.** 16 random bytes `s` and a check byte, shown as 28 Base32 characters (RFC 4648 alphabet, no padding) in groups of four: `X6B3-D3Z7-43ZI-GPEX-Y73M-PYBS-F76Q`.

```
check    = SHA-256("dossier agent code" ‖ s)[0]
proof    = HKDF(s, salt = "dossier agent recovery v1", "proof", 32)
verifier = SHA-256("dossier agent verifier" ‖ proof)          the only thing HQ Server keeps
wrapKey  = HKDF(s, salt = "dossier agent recovery v1", "wrap", 32)
wrapped  = nonce ‖ AEAD(wrapKey, nonce, agentKey, aad = "agent key") ‖ tag
```

Typed codes are uppercased, spaces, dashes and line breaks removed, and `0`, `1`, `8` read as `O`, `I`, `B`. To restore through HQ Server a new phone needs both a fresh pairing code from HQ Server and the Recovery Code: `restore {token, agentName, proof}` → `restored {serverName, wrappedKey}`. Five wrong tries cancel the pairing code. A restore through HQ Server starts a new identity, so the people the agent writes to see a changed security code.

## 13. The backup file

From 2.0, an agent can save one backup file (for example to Files or Google Drive) and restore from it with its Recovery Code, with or without HQ Server.

```
header = "DSBACKUP" ‖ 0x01 ‖ salt (16 random bytes) ‖ file ID (16 random bytes)          41 bytes
key    = HKDF(s, salt, "dossier backup file v1" ‖ header, 32)            s: the Recovery Code's 16 bytes
then the contents, sealed in 256 KiB chunks exactly as a file in a message (section 8),
with the file ID (as an uppercase UUID) in each chunk's associated data
```

The Recovery Code has 128 random bits, so no slow key stretching is used. The contents are records, one after another: `kind (1 byte: 1 a value, 2 a file, 0 the end) ‖ u16be(name length) ‖ name ‖ u64be(length) ‖ bytes`. A file that is cut short, reordered, changed, or has anything after its end record fails to open; a wrong code fails on the first chunk.

The first value is `format` = `dossier agent 1`. The other values are named `store/<name>` from a fixed list, and files only by UUID (`phone/blobs/<UUID>`, `contact-files/<UUID>`, and `phone/index.bin`); a restore refuses anything else, so nothing in the file can choose where it's written. It holds the agent's ID, name, agent key, identity and prekeys, its notes, passwords and codes, contacts and marks, its card and photo, the key of its files on the phone, and for contacts: the mailbox seed, the contacts, the sessions, the conversations, the blocked list and the read-ticks setting; plus the phone's files and photos and contacts' files, still sealed; from 2.1.1 also `store/contact-relay` when the agent uses a relay of its own for contacts (left out otherwise, so such files still restore on 2.1.0). It never holds the device key (a restored phone makes a new one), unsent drafts, the outbox, or anything about push. A restore refuses to run on a phone that already has an agent. Whoever has the file and the Recovery Code has the agent.

**Restoring (2.1.1).** The same applies to a backup file, a move package (section 12) and, on iPhone, data back from a device backup (noticed by comparing a per-installation mark kept outside device backups with a copy kept among the sealed data):

- Every session, team and contacts, keeps its receiving chains but drops its sending chains, so the next message to each party starts a new PQXDH session and no message key or nonce is ever used twice. Pins and safety numbers stay.
- The phone's own group sender chains are dropped and new ones made.
- Messages to contacts that were waiting are marked not sent; the outbox is emptied.
- Contacts whose phones aren't known to keep the prekeys held here are asked for their keys (section 7).

Before 2.1.1 a restore carried on from the saved state and could reuse message keys and nonces.

## 14. Older apps and unknown fields

- **Every reader ignores JSON fields it doesn't know.** New optional fields don't break older apps.
- **Hidden notices to older contact apps** (2.0.x): a body with empty `text` and no file is never shown by any contact app since 2.0.0, so `reaction`, `received` and `seen` from a 2.1.0 phone are silently ignored, as `renamed` is by apps before iPhone 2.0.4 / Android 2.0.3.
- **Replies to older apps** show as plain messages (`replyTo` ignored).
- **`look`** is ignored by apps before iPhone 2.0.4 / Android 2.0.3; the file itself still arrives.
- **Sealed envelopes and 2.1.0 apps:** a 2.1.0 app ignores `seals` in a card or body and never sends it, so a 2.1.1 phone keeps sending it envelopes in clear and reads its envelopes in clear. A 2.1.0 app can't read a sealed deposit or a key notice, and leaves it on its relay (until the relay drops it after 30 days); that is why a 2.1.1 phone sends sealed deposits only to phones that said `seals`, and asks a contact for keys at most three times unless it has said `seals`. `keys` and `seals` notices are ignored like other hidden notices.
- **A relay's refusal (403):** a 2.1.0 app still shows "removed you"; a 2.1.1 app shows "not delivered".
- **Mute with an older relay:** `/mailbox/mute` answers 404; nothing else changes, and the app tries again later.
- **HQ Server:** HQ Server 1.x closes the connection on a request it doesn't know, so phones send 2.0 requests only to an HQ Server that says `ownAgents`. A phone whose agent started on the phone connects it only to an HQ Server that says `ownAgents` (2.0); older phones keep working with HQ Server 2.0. An HQ Server that doesn't report `protocolVersion` speaks protocol 1 and is reached with DSV1.
- **Team deposits through the relay (2.2.0):** sealed (`DST1`) and by token only between two phones that both said `seals` to an HQ Server 2.2.0; otherwise as before. A 2.2.0 phone still reads team deposits in clear.
- **Edits and voice (2.2.0):** Edit and listen once are offered only when every recipient's app lists `edits` or `voice`. An older contact app ignores an edit (a blank body without a file is never shown); a voice message reaches an older app as an ordinary audio file.
- **Unknown item kinds** are kept as they are.
- A change that older apps couldn't read is meant to come with a new handshake magic or a new invite version, so old apps refuse it rather than misread it.
