# Dossier security

This folder describes how Dossier protects data, so that independent security reviewers can assess the design. Dossier's source code is not public, so these documents are written to stand on their own.

They describe the iPhone and Android apps at version 2.2.1 (iPhone build 24, Android version code 17), HQ Server 2.2.1, and NexomCore's relay as updated on 20 December 2026 (closing a mailbox). What 2.2.1 and 2.2.0 changed, and what was reviewed, is in [reviews.md](reviews.md); 2.1.1 was a security release, and what it fixed is there too.

## Documents

| Document | What it covers |
| --- | --- |
| [threat-model.md](threat-model.md) | What is protected, from whom, what each party can and cannot learn or do, and the known limitations |
| [cryptographic-design.md](cryptographic-design.md) | Primitives, every key and where it lives, the secure channel, pairing and recovery, PQXDH and the Double Ratchet, Sender Keys, contacts outside a team, backups, the relay, data at rest, and who can decrypt what |
| [protocol-specification.md](protocol-specification.md) | The wire formats and requests, byte by byte |
| [test-vectors.md](test-vectors.md) | Fixed inputs and outputs for checking an implementation |
| [reviews.md](reviews.md) | Reviews so far, what they found and what was fixed, known issues not yet fixed, and the status of independent review |
| [verifying-downloads.md](verifying-downloads.md) | How to check that a download is the one NexomCore published |

## Status

- **No independent third-party audit yet.** The design and code have had NexomCore's own reviews only, including, for 2.1.1, 2.2.0 and 2.2.1, separate AI-assisted review passes of the finished changes (see [reviews.md](reviews.md)). Nothing here has been checked by an outside party.
- **The source code is not public.** These documents describe the design as implemented. Where they and the apps disagree, the apps are what runs; please tell us.
- **Reporting a problem:** see [../SECURITY.md](../SECURITY.md). Please write to business@nexomcore.com with "Security" in the subject, or use GitHub's private vulnerability reporting for this repository. Don't send real Recovery Codes, recovery keys, passwords or message contents.

## Overview in plain language

### The parts

- **The phone app** (iPhone and Android). Each person's phone is called an agent. It works on its own, and can also join a team.
- **HQ Server** (Mac, Windows or Linux), optional. A computer an organisation runs itself. It pairs its team's phones, stores the team's files, carries team messages, and can keep backups of what agents choose to back up.
- **The relay.** A server that passes traffic between phones and HQ Server when they can't reach each other directly, holds sealed messages for people who are offline, and asks Apple and Google to wake phones. NexomCore runs one; anyone can run their own.
- **Contacts.** People added in person with a QR code, or with an invite link plus a 6-digit code said aloud. Messages with contacts go through the relay, never through HQ Server.

### What is protected

- **Messages between people** (agent to agent in a team, and between contacts) are end-to-end encrypted with a post-quantum key agreement (PQXDH with ML-KEM-768) followed by the Double Ratchet. Only the two phones can read them. HQ Server, the relay, Apple, Google and NexomCore cannot.
- **Files, photos and videos in messages** are sealed on the sender's phone with a fresh key that travels only inside the encrypted message.
- **Notes, passwords, two-factor codes, the agent's own files and photos** are sealed on the phone with keys that never leave it in readable form. HQ Server can keep a backup it cannot open. HQ Server reads only what the agent deliberately shares with it.
- **Replies, reactions, delivered and read ticks** (from 2.1.0) travel as hidden notices inside the same encrypted messages. The relay sees them only as more sealed messages.
- **Who writes to whom among contacts** (from 2.1.1): between two phones on 2.1.1 or later, each message's envelope (sender, recipient, times, the keys that start a conversation) is sealed as a whole to the recipient, so the relay sees only which mailbox and which contact's deposit token, the size, the time and whether it wakes the phone.
- **Team messages through the relay** (from 2.2.0): while HQ Server is away, a team message between two phones on 2.2.0 or later, with HQ Server 2.2.0, is sealed as a whole to the recipient and written with a token for that pair of agents, so the relay no longer sees agent IDs or which phone wrote it. An SOS is sealed too, but still written with the sending phone's key, so it always wakes the phone.
- **Edits** (from 2.2.0): a changed message travels as a hidden notice inside the same encrypted conversation, only from the message's sender, within 15 minutes of sending. Only the latest text is kept; there is no edit history.
- **Voice messages** (from 2.2.0) are sealed like any file. The microphone is used only while recording, and the recording is deleted from the phone once sent or cancelled.
- **Search** (from 2.2.0) runs on the phone only, over what the phone already holds; nothing is sent or indexed, and classified chats are searched only after Face ID or the phone's lock.
- **Coming back to HQ Server** (from 2.2.1, with HQ Server 2.2.1): an agent HQ Server still has can pair again with a new pairing code only by signing, with the identity HQ Server pinned for it, a statement bound to that HQ Server, that one-time code, the agent and the new device key. Wrong, missing or replayed proofs are refused, and a key HQ Server revoked or that left never comes back.
- **Closing a mailbox** (from 2.2.1): erasing Dossier closes the phone's contact mailbox on the relay with a request signed by the mailbox's own key, so nobody else can close it. Its contacts are told it's closed; anyone else learns nothing new.
- **Finding HQ Server at home** (from 2.2.1): when HQ Server's home address changes, the phone looks for it nearby, only on HQ Server's home network and only at private addresses, and every connection still authenticates HQ Server's pinned key.
- **Large files** (from 2.2.1) are sealed and opened 256 KB at a time in the same format as before; a received file becomes readable only after its last piece has been authenticated.
- **Restoring a backup** (from 2.1.1) never reuses a message key: every conversation starts fresh keys, and nothing that was waiting is sent again.
- **Every connection between a phone and HQ Server** runs its own authenticated, forward-secret channel (hybrid with ML-KEM-768), on every route, including through the relay.
- **On the phone**, everything Dossier keeps is encrypted by the platform's key store and opens only while the phone is unlocked. On iPhone, messages, contacts (from 2.1.1), notes and the keys to them also need Face ID or the passcode.

### From whom

- The relay operator, including NexomCore, and anyone who takes over a relay.
- Apple and Google, who deliver the wake-up notifications.
- Someone watching or tampering with the network.
- HQ Server, for messages between agents and for whatever an agent keeps private.
- Someone who holds a locked phone.

### What is not protected

- **Metadata.** The relay sees addresses, timing and sizes, and which contact's token writes into which mailbox. Between 2.1.1 phones that is all it sees of a message. Before 2.1.1, and with contacts still on 2.1.0, it also sees inside every message it holds stable sender and recipient IDs derived from each person's identity key, so it can tell who writes to whom on that relay. HQ Server sees who in its team messages whom and when. For team messages the relay holds while HQ Server is away, between 2.2.0 phones it sees the mailbox, a token per pair of agents, the size, the time and whether it wakes the phone, and it still knows which phones' keys may write to each mailbox, and which phone sent an SOS; with older apps or an older HQ Server it sees the envelope's agent IDs and times as before. Apple and Google see when a phone is woken. From 2.2.1, a closed contact mailbox leaves its ID, the close time and its contacts' token hashes on the relay for a year. Details are in [threat-model.md](threat-model.md).
- **HQ Server's own data.** HQ Server is the organisation's server: it reads messages sent to it, team files, and anything shared with it.
- **An unlocked phone, or a compromised one.** Whoever can use an unlocked phone, or runs code on it, can see what its owner can see.
- **What the other person does.** They can keep, copy, photograph or forward what you send them. Disappearing and view-once messages are enforced by their app, not by cryptography.
- **Calls through FaceTime or WhatsApp** (from 2.2.0). A contact's page in Dossier's Contacts list can show FaceTime (iPhone) and WhatsApp buttons, when that app is installed. A tap hands only that contact's phone number (or, for FaceTime, email address) to that app; the call or chat is then FaceTime's or WhatsApp's, not Dossier's, and not protected by Dossier's encryption.
- **A first contact is only as good as how you added them.** Invites are protected by SPAKE2, but a 6-digit code gives one guess in a million per invite, and the inviter sees only the name and photo the other person chose. Compare safety numbers if it matters.
