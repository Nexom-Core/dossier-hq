# Test vectors

Known inputs and outputs from Dossier's own protocol tests, so an independent implementation can check itself against Dossier's. The values are in [test-vectors.json](test-vectors.json); this page says what each section is and how to use it. The formats are in [protocol-specification.md](protocol-specification.md).

**Every key in these vectors is a fixed test value**, used only by Dossier's tests. None is, or was, used by any real device, HQ Server or relay.

## Where they come from, and which version

The vectors were written by the first (Swift) engine on 23 November 2026 and are read in both directions by the shared engine every Dossier app uses today: each run recomputes the fixed outputs and opens the sealed samples. On **11 December 2026** all 13 vector tests, the file-sealing test and the 2 protocol 2 known-answer tests passed against the code of **iPhone 2.1.1 and Android 2.1.1** (the shared engine reports itself as 2.0.4; HQ Server 2.0.4 uses the same engine). Nothing in them changed between 2.0 and 2.1.1: 2.1.0 added only optional body fields, and 2.1.1 added optional fields and the sealed contact envelope, which has vectors of its own below. On **18 December 2026** the same 13 vector tests, the file-sealing test and the 2 protocol 2 known-answer tests passed again against the code of **iPhone 2.2.0, Android 2.2.0 and HQ Server 2.2.0** (the shared engine reports itself as 2.2.0), and the 2.2.0 engine opened the `sealedEnvelope` sample with B's identity. 2.2.0 added optional fields (`edit`, `features`, `voice`, `quiet`, and HQ Server's token fields) and the sealed team envelope with its deposit tokens, which have vectors of their own below.

The 2.1.1 sections (`contactIDs`, `sealedEnvelope`, `keysAnswer`) were computed on 11 December 2026 for these documents from fixed inputs, using the 2.1.1 engine's own functions where it has them: the engine opens the sealed sample with the recipient's identity (and refuses it with another), its function for the signed text produced `keysAnswer.signedText`, and the signature verifies with the answerer's identity. The HKDF key and the contact ID hash were also recomputed with Python's standard `hashlib` and `hmac`.

The 2.2.0 sections (`teamDepositToken`, `sealedTeamEnvelope`) were computed on 18 December 2026 for these documents from fixed inputs. The tokens came from the 2.2.0 engine's own HQ Server code, opened with the fixed identity key, and were recomputed with Python's standard `hashlib` and `hmac`, byte for byte. The sealed team envelope was built with the same libraries the engine uses but a fixed ephemeral key (the engine always draws a random one); the engine's own function opened it with B's identity, and refused it with A's identity and as a contact envelope.

They cover **protocol 1** encodings and the primitives protocol 2 builds on. They don't yet include full protocol 2 transcripts (a PQXDH first message, ratchet messages, Sender Keys, a DSV2 handshake), a contact invite exchange, contact mailbox requests or a backup file. The known-answer section checks protocol 2's key derivations, identity and safety number; the 2.1.1 sections check contact IDs, the sealed contact envelope and the text signed in an answer to a request for keys; the 2.2.0 sections check team deposit tokens and the sealed team envelope. See [What isn't covered yet](#what-isnt-covered-yet).

## How to use them

- Hex is lowercase. Values called `json` or `…JSON` are JSON text.
- **Fixed inputs with fixed outputs** (dates, frames, the handshake, key derivations, Recovery Code, relay names, known answers, contact IDs, the sealed contact and team envelopes with their fixed ephemeral key, the key answer text and its Ed25519 signature, team deposit tokens) must match exactly.
- **Sealed samples** (items, envelopes, wrapped keys, signed relay bodies) were made with random nonces, so they can't be reproduced: an implementation must **open or verify** them and get the stated content.
- **JSON must be compared as values, not text**: key order isn't fixed, and `5` and `5.0` are the same number.

## Sections of test-vectors.json

### `dates`

A date as JSON (seconds since 1 January 2001) and the text that goes into signed and sealed strings: Unix time in Swift's `Double` description. For example `785000000` → `1763307200.0`, `785000000.123456` → `1763307200.123456`, `0.5` → `978307200.5`.

### `frames`

Requests and responses inside the encrypted connection: `frameHex` is `u32be(header length) ‖ header JSON ‖ body`. Decode it and compare `headerJSON` (as values) and `bodyHex`.

### `channel`: the DSV1 handshake with HQ Server

Fixed private keys for the device (`deviceStaticPrivate`, `deviceEphemeralPrivate`) and HQ Server (`serverStaticPrivate`, `serverEphemeralPrivate`). Recompute:

- `hello` (68 bytes) and `reply` (36 bytes);
- `salt` = SHA-256("DSV1" ‖ the four public keys);
- `deviceToServer` and `serverToDevice`, the two directional keys;
- `confirmation`: `dossier-vault-ready` sealed with the HQ Server → device key at counter 0;
- `messages`: plaintexts sealed in each direction at the given counter (`frameHex` is ciphertext ‖ tag).

### `items`

An agent key and the owner key derived from it (`HKDF(agentKey, no salt, "dossier items v1")`), HQ Server's test key pair, and three sealed items: private, shared with HQ Server, and General. For each, rebuild `context` from the item's own fields, open the owner's copy with the owner key, open the HQ Server copy (when present) with `hqPrivate`, and compare with `contentJSON`.

### `messaging`

- `envelopes`: three protocol 1 envelopes (direct without a prekey and with an expiry; direct sealed to the reader's prekey, carrying an SOS; an urgent message from HQ Server to every agent). Rebuild `context` from the envelope and compare; open each reader's copy with its `privateKey` (and `prekeyPrivate` for the copy naming `prekeyID`), using `senderPublic`, and compare with `bodyJSON`.
- `hqPeerID`: HQ Server's peer ID from its key: the first 16 bytes of SHA-256("dossier-mac:" ‖ serverKey), used as UUID bytes as they are.
- `invites`: pairing invites as JSON and as `dossier://pair?d=` links; both must decode to the same invite, and re-encoding must read back the same.
- `pastedLinks`: text as pasted from chat apps (wrapped in `<…>`, followed by punctuation, broken across lines or by U+200B) and the candidate links to try, in order.
- `requests` (37) and `responses` (20): one sample of every HQ Server request and response of protocol 1. Decode each and re-encode it; the JSON values must match.

### `recovery`

A Recovery Code from fixed bytes: `secret` → `text` (`X6B3-D3Z7-43ZI-GPEX-Y73M-PYBS-F76Q`), `proof` and `verifier`. `sameCode` lists ways of typing it that must read as the same code (spaces, lower case, `0`/`1`/`8` for `O`/`I`/`B`); `rejected` lists texts that must fail, as `malformed` or as a `typo` (wrong check byte). `wrapped` must unwrap to `agentKey` with the code; `transferSealed` must open to `agentKey` with `transferKey`.

### `relay`

- HQ Server's relay key: `relaySeed` (Ed25519 seed) → `relayPublic` → `vaultID` (base64url of SHA-256 of the public key). `hostSignature` must verify over `host:` ‖ `hostNonce`, and `acceptSignature` over `accept:` ‖ `sessionID`.
- Team mailboxes: from `ownerDevicePrivate` and `senderDevicePrivate` (X25519 device keys), derive each mailbox key (`HKDF(device key, no salt, "dossier mailbox signing v1")` as an Ed25519 seed) and compare `ownerMailboxPublic`, `senderMailboxPublic` and `ownerMailboxName`.
- `depositBody`, `collectBody`, `ackBody`: signed mailbox requests. Rebuild each signed text from the body's fields and verify `sig` with the signer's key (`from` for a deposit, `key` otherwise). These samples predate relay binding (they have no `"v": 2`), so their signatures are over the unbound text, for example `deposit|<ts>|<nonce>|<to>|<base64url SHA-256 of blob>|urgent`. The collect body's allow list leaves out the owner's own key.

### `hqRecovery`

HQ Server's recovery key from a fixed vault key, identity and relay key: `plainCode` (older, unlocked form), `plainCodeWithoutRelay`, `plainTypo` (must fail as a typo) and `protectedCode`, locked with a passphrase (PBKDF2-HMAC-SHA-256). `passphrase` and `passphraseDecomposed` are the same text in Unicode NFC and NFD: both must open it, because passphrases are normalised to NFC first. `wrongPassphrase` must fail as a wrong passphrase.

### `versioning`

Requests with `platform` (`ios`, `android`, `macos`, `linux`, `windows`), and a peer list reporting `protocolVersion: 1` whose HQ Server peer runs Linux. Decode and re-encode; the values must match.

### `fileSealing`

A file sealed for a message ([section 8 of the specification](protocol-specification.md#8-files-in-messages)): 300,000 bytes where byte *i* is *i* mod 251, file ID `A1B2C3D4-0000-4000-8000-0000000000F1`, key 0x07×32. It seals to two chunks (262,144 bytes, then 37,856 marked `last`), 300,032 bytes in all, whose SHA-256 is `7b21013d7e5c556f8dc77b2812e113b745c239ecb020c53fca75eab6f106b31b`. File sealing has no random parts, so this must match exactly.

### `knownAnswers`: protocol 2 derivations

From the shared engine's known-answer tests (inputs are repeated bytes: 0x01×32 means 32 bytes of 0x01). The HKDF and HMAC values were also recomputed independently with Python's standard `hashlib` and `hmac`.

| Vector | Computation | Output |
| --- | --- | --- |
| `pqxdhSecret` | HKDF(0xFF×32 ‖ DH1 ‖ DH2 ‖ DH3 ‖ SS, salt 0×32, `DOSSIER_PQXDH_CURVE25519_SHA-256_ML-KEM-768`, 32), with DH1..DH3 and SS = 0x01×32 .. 0x04×32 | `4fd1c40f…2d06e027` |
| `kdfRootKey` | HKDF(dh = 0x06×32, salt = root 0x05×32, `dossier ratchet v1`, 64) | new root key ‖ chain key |
| `kdfChainKey` | HMAC-SHA-256(0x07×32, 0x01) and (…, 0x02) | message key and next chain key |
| `messageKeyParts` | HKDF(0x08×32, salt 0×32, `dossier message keys v1`, 44) | 32-byte key ‖ 12-byte nonce |
| `ratchetSeal` | ChaCha20-Poly1305 with that key and nonce over `hello`, associated data `aad` | `92b6da2927d4aac0e5191c6453d9f14e60510a2424` |
| `identity` | Ed25519 seed 0x0A×32 and X25519 private key 0x0B×32 | the 64-byte public identity |
| `safetyNumber` | IDs 0x01×16 and 0x02×16, identities from seeds 0x0A/0x0B and 0x14/0x15 | `063279313344041636795775917516461924886920005272610708841332` |

The JSON has every value in full.

### `contactIDs` (2.1.1 documents)

The two identities of the known-answer section, A (seeds 0x0A, 0x0B) and B (0x14, 0x15), with their contact IDs ([section 3 of the specification](protocol-specification.md#3-identities-prekeys-and-safety-numbers)): the first 16 bytes of SHA-256 of the 64-byte public identity, with the UUID version nibble set to 4 and the variant bits to `10`, as an uppercase UUID. A is `ADC00539-68C5-49D5-85F9-9ED5A5FEBC96` (from `adc0053968c599d505f99ed5a5febc96`), B is `4329851F-6F96-4F87-874E-2B6413271077`.

### `sealedEnvelope` (2.1.1)

A contact envelope sealed as a whole to B ([section 7 of the specification](protocol-specification.md#sealed-envelopes-211)) with the ephemeral X25519 private key 0x21×32 instead of a random one. Recompute, in order: `ephemeralPublic`; `shared` = X25519(ephemeral, B's X25519 public); `salt` = ephemeral public ‖ B's X25519 public; `key` = HKDF-SHA-256(shared, salt, `Dossier contact envelope 1`, 32); `aad` = `DSE1` ‖ ephemeral public ‖ B's X25519 public; `sealed` = `DSE1` ‖ ephemeral public ‖ ChaCha20-Poly1305(key, 12 zero bytes, `plaintextUTF8`, aad), 226 bytes; and `blobBase64`, what is deposited. Then open `sealed` with B's X25519 private key (`recipientX25519Private`) and get the plaintext back; with any other key it must not open.

### `keysAnswer` (2.1.1)

An answer from A to B's request for keys. A's bundle uses the X25519 prekey with private key 0x41×32 (ID `0102030405060708`) and the ML-KEM-768 prekey from the 64-byte seed 0x42×64 (ID `1112131415161718`); `kemPublicSHA256` lets you check the 1,184-byte public key quickly. Both prekey signatures must verify with A's identity. Build the signed text from the contact IDs, the nonce (0x31×32) and the bundle as in [section 7 of the specification](protocol-specification.md#asking-for-keys-after-a-restore-211): it must equal `signedText` (1,885 characters), and `signature`, Ed25519 by A's seed 0x0A×32, must match exactly and verify. `askJSON` is B's request as JSON (compare as values).

### `teamDepositToken` (2.2.0)

Team deposit tokens as HQ Server derives them ([section 10 of the specification](protocol-specification.md#team-mailboxes-sealed-envelopes-and-tokens-220)). HQ Server's X25519 identity private key is 0x51×32; agents A `11111111-1111-4111-8111-111111111111` and B `22222222-2222-4222-8222-222222222222`; A's phone's device public key 0x61×32, B's 0x62×32 (used only as bytes here). Recompute `key` = HKDF-SHA-256(0x51×32, no salt, `dossier team deposit tokens v1`, 32) = `32a2097c…18bdb4c5`; then each direction's `macInputHex` (`dossier team deposit v1|` ‖ from ‖ `|` ‖ to ‖ `|` ‖ the sender's device key), `token` = HMAC-SHA-256(key, that input) and `tokenHash` = base64url without padding of SHA-256(token). A→B is `14214fa0…b3703fb2`, B→A `7717f8ee…ca199fa8`: they differ by direction.

### `sealedTeamEnvelope` (2.2.0)

A team envelope sealed as a whole to B of `contactIDs` ([section 10 of the specification](protocol-specification.md#team-mailboxes-sealed-envelopes-and-tokens-220)), with the ephemeral X25519 private key 0x21×32. The steps are those of `sealedEnvelope` with the label `Dossier team envelope 1` and the marker `DST1`, so `ephemeralPublic`, `shared` and `salt` are the same as there, and `key`, `aad`, `sealed` (226 bytes) and `blobBase64` differ. Open `sealed` with B's X25519 private key and get the plaintext back; it must not open with any other key, and must not open as a contact envelope (the label is bound into the key and the associated data).

## What isn't covered yet

These are tested inside Dossier's engine with random keys, but have no fixed published vectors yet:

- a full PQXDH first message and Double Ratchet conversation, Sender Keys messages, and the DSV2 handshake;
- the contact invite exchange (SPAKE2, the card keys and sealed cards);
- bound (`"v": 2`) relay signatures, deposits by token, `/mailbox/mute` and invite-slot requests;
- a full key notice sealed and deposited (the sealing is the same as `sealedEnvelope`), and the restore behaviour of 2.1.1 (no vector yet: it is behaviour, checked by Dossier's own tests);
- 2.2.0's `edit`, `features` and `voice` fields and the edit rules (plain JSON fields inside the sealed body, and behaviour, checked by Dossier's own tests), and a team deposit by token as sent to a relay;
- 2.2.1's rejoin statement and signature, and the `/mailbox/close` request (both follow the formats in [protocol-specification.md](protocol-specification.md); checked by Dossier's own tests); files sealed as a stream produce the same bytes as `fileSealing`;
- the backup file;
- HQ Server's own storage formats (the project has vectors for them, but those formats aren't published here).

If you're building an implementation and need one of these, ask (see [SECURITY.md](../SECURITY.md)).
