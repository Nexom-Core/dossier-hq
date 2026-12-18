# Threat model

This describes what Dossier protects, against whom, and where the protection stops. It applies to the iPhone and Android apps at 2.2.0 (iPhone build 23, Android version code 16), HQ Server 2.2.0 and NexomCore's relay as updated on 10 and 11 December 2026 (2.2.0 didn't change the relay). Where 2.1.1 or 2.2.0 changed what a party can see or do, the earlier behaviour is stated too, because contacts and teammates may still run older apps, and a team may still run an older HQ Server. The mechanisms are described in [cryptographic-design.md](cryptographic-design.md); wire formats are in [protocol-specification.md](protocol-specification.md).

## Assets

| Asset | Where it exists in readable form |
| --- | --- |
| Message text, files, photos, video and voice messages (2.2.0) in conversations | The sender's and recipient's phones; while recording, the recording in the sender's app's temporary storage until it is sent or cancelled |
| Edited text (2.2.0) | Only the latest text, on the phones in the conversation (and HQ Server for its own conversations and groups it's in); no history is kept |
| SOS location | The sender's phone, and each recipient (HQ Server, team agents, chosen SOS contacts) |
| Replies, reactions, delivered and read state (contacts, from 2.1.0) | Both phones in the conversation |
| Notes, passwords, two-factor codes, the agent's own contacts and marks | The agent's phone; HQ Server only for what the agent shares with it |
| The agent's own files and photos kept in Dossier | The agent's phone; HQ Server only for what the agent shares |
| Team files on HQ Server | HQ Server, and agents it grants access to |
| Contact list, favourite and classified marks, muted contacts, unsent drafts | The agent's phone (the muted list also reaches the relay as token hashes; see below) |
| Long-term keys (identity, device key, agent key, contact mailbox key, HQ Server's keys) | The device that made them, in its key store |
| The Recovery Code, the HQ Server recovery key and its passphrase | Wherever the person keeps them; without HQ Server, the phone also keeps the Recovery Code's secret so it can write backup files |
| The backup file | Wherever the person saves it (sealed) |
| Metadata: who talks to whom, when, how much | Partly visible to HQ Server, the relay, Apple and Google (see each party) |

## Parties

### The phone's owner

Holds every key on their phone and sees everything Dossier shows them. Dossier asks for Face ID, a fingerprint or the screen lock to open the app and for sensitive actions (classified contacts and agents, including searching their chats from 2.2.0; recovery; moving to a new phone; erasing). The owner is trusted with their own data.

### Their contacts (people added by QR code or invite link)

**Can:** read what is sent to them; keep, copy, screenshot or forward it with any tool; see the delivered and read state of what they sent (read state only while the recipient has read ticks on); see the name and photo the owner put on their card; see the safety number; deposit up to the relay's limits into the owner's mailbox using the deposit token the owner gave them; learn that they were removed (Remove sends a hidden notice); notice a block (Block sends nothing, but the relay refuses their next message: from 2.1.1 their app shows "not delivered", the same as when a relay refuses for any other reason; a 2.1.0 app shows "removed you"); ask the owner's phone for its current public keys (2.1.1), which it answers at most once every 10 minutes; see from a request for keys that the owner restored a backup.

From 2.2.0 they can also change the text of their own messages for 15 minutes after sending (only theirs, in that conversation), which replaces the text on the owner's phone with no history.

**Cannot:** read messages to anyone else; act as another contact (an envelope opens only with the session of the contact it names, and only from a contact kept on this phone); change, edit or delete the owner's own messages (deletes, edits, reactions and receipts act only on that contact's messages, or on messages in that one conversation); quote a message that is gone (a reply carries only the message's ID); learn whether the owner muted them, marked them favourite or classified, or has an unsent draft for them; reach the owner after being removed or blocked (the relay refuses their token); make the owner's phone take keys that aren't theirs (an answer to a request for keys counts only if signed by the contact's pinned identity, over the nonce of the phone's last request, while the phone is waiting for it).

### HQ Server and its operator

HQ Server is the organisation's own server. It is trusted with what is given to it, and not trusted with messages between agents or with what agents keep private.

**Can read:** messages and SOS sent to HQ Server; its own broadcasts; group messages in groups it is a member of; team files and the agents' files that are shared with it or unclassified; notes and passwords shared with it or marked General (it hands General notes and unclassified files to other agents in readable form); contact cards and photos agents give the team; while an agent shares them, that agent's contacts and marks.

**Sees as metadata:** its agents, their device keys, prekey bundles, platforms, push tokens and last-seen times, and (2.2.0) what each agent's app says it can do (`edits`, `voice`); who sends to whom in the team and when; expiry, urgent and view-once flags; that an envelope is an edit (`quiet`, 2.2.0); file IDs and sealed sizes; delivery and read state of team messages; item kinds, sizes, times and flags; the file tree (IDs, parents, owners, sealed sizes, times); group names, members and admins.

**Cannot:** read messages between agents (protocol 2; HQ Server stores only the ratchet ciphertext); read an agent's private notes, passwords or two-factor codes (codes are never sealed for HQ Server); read classified files or a move package; recover an agent's key from the Recovery Code verifier it holds; read anything about the agent's contacts or the conversations with them (those never pass through HQ Server; they reach it only inside a sealed move package, which it cannot open).

**Could, if compromised or malicious:**

- Read and forge **protocol 1** messages with agents still on apps that lack a prekey bundle, and with agents it lists without a bundle that a phone has never met on protocol 2. A phone that has met an agent on protocol 2 never falls back to protocol 1 for it.
- Swap a never-before-seen agent's bundle in its list. The phone pins whatever identity it sees first; a later change is shown as "security code changed" and blocks sending until accepted. Comparing safety numbers detects this.
- Add a member to a group's list. Members give their sending chain to whoever HQ Server lists, so the added member reads later group messages. Members can see the member list.
- Withhold, delay or drop team messages; refuse service; read the metadata above.
- (2.2.0) Hand out wrong or no team deposit tokens, or list a phone as not taking sealed deposits: team deposits through the relay then fail or go as before 2.2.0 (in clear, signed with the phone's key). It derives every token, so it could write into any agent's relay mailbox with them, which it can already do as the team's server; what is written must still open against the pinned identity of the agent it claims to be from.

Whoever holds the HQ Server recovery key, its passphrase and a copy of HQ Server's data folder can read everything HQ Server can and can act as HQ Server.

### NexomCore's relay and its operator

The relay is not trusted with content. Everything it carries or stores is already end-to-end encrypted. It is trusted only to be available.

**Sees, for traffic between phones and HQ Server:** client IP addresses (an IPv6 address is counted by its /64 for limits, but the full address reaches the relay); the HQ Server's relay ID (the SHA-256 of its relay signing key) and when sessions open, how long they last, and their sizes; the frames themselves only as ciphertext of the secure channel.

**Sees, for team mailboxes** (used when HQ Server is unreachable):

- Each mailbox's ID (stable for a device key, replaced when the device key is replaced, every 90 days); its allow list, so which phones' mailbox keys may write to it, and so which phones are in one team; the push token registered for the mailbox.
- **From 2.2.0, between two phones on 2.2.0 or later with HQ Server 2.2.0:** for each deposit, the mailbox, the deposit token (and so its hash), the size, the time, whether it wakes the phone, and the client's IP address and connection. A token belongs to one ordered pair of agents, so the relay learns which of a mailbox's token holders writes when, though not which agent or phone that is from the deposit itself. The envelope is sealed as a whole ([cryptographic-design.md](cryptographic-design.md#sealed-team-envelopes-and-deposit-tokens-220)): no agent IDs, times, flags, ratchet header or identity key. The token hashes are registered by the mailbox owner, so the relay also knows how many teammates can write to it this way. Tokens change when a sender's device key changes.
- **A team SOS** is sealed the same way but signed with the sending phone's mailbox key (a deliberate choice, so it always wakes): the relay sees which phone sent an SOS to which mailbox, and when.
- **Before 2.2.0, and still with an older app on either side, an HQ Server before 2.2.0, or a relay before 2.0:** each deposit's sender key, time and size, and the envelope's plaintext fields as HQ Server sees them (agent IDs, times, flags; see [protocol-specification.md](protocol-specification.md#4-message-envelopes)); whether a deposit asks to wake the phone, and whether urgently (SOS).
- In every case: the client's IP address, so a phone that collects its own mailbox and deposits into others from the same address or connection links them; hidden notices and edits can be told from written messages by their size and missing wake-up.

**Sees, for contacts' mailboxes** (from 2.0.0):

- Each mailbox's ID and its list of deposit-token hashes: how many contacts the owner has, not their names.
- **Each deposit's mailbox, deposit token (and so its hash), size, time and wake flag, and the client's IP address and connection.** A token belongs to one contact relationship, so the relay learns which of a mailbox's contacts writes when, though not who that contact is. A phone that collects its own mailbox and then deposits into others from the same address, or over the same connection, links its mailbox to the mailboxes it writes to.
- **From 2.1.1, between two phones that both run 2.1.1 or later, nothing else about the message.** The envelope is sealed as a whole to the recipient ([cryptographic-design.md](cryptographic-design.md#sealed-contact-envelopes-211)): no sender or recipient ID, no times, no flags, no ratchet header, no identity key. Two contacts that both had 2.1.1 when they added each other are sealed from their first message. Two contacts who added each other earlier are sealed once each phone has received a message or the one-off notice from the other saying it opens sealed envelopes; until then, as below.
- **Before 2.1.1, and still for anything sent to or by a contact on 2.1.0, the envelope of every message in clear.** A deposit is then an envelope in JSON whose plaintext fields include a sender ID and a recipient ID, each derived from that person's identity key and the same in every conversation they have; the send time (to the second) and any expiry time; the urgent and view-once flags and a file ID; the ratchet header (a ratchet public key and message counters); and, on messages sent before the other side first replies, the sender's full public identity key. So the relay can link the same person across mailboxes on that relay and tell who writes to whom, and roughly how many messages each conversation has had. It cannot read names, photos or content.
- Whether a deposit wakes the phone. Messages people write (including replies) ask to; hidden notices do not. From 2.1.0, receipts, reactions, renames, deletes, view-once "opened" notices and the removal notice are deposited without a wake, so the relay can tell them apart from written messages by that flag and by their size, sealed envelopes or not. In particular, a quiet deposit shortly after a message suggests a delivered or read receipt, which reveals roughly when the recipient read it. Read receipts are not sent at all while read ticks are off. From 2.1.1 a request for keys and its answer (after a restore) are quiet deposits of their own size, so the relay can guess that a phone was restored.
- **Which contacts are muted** (from 2.1.0): a signed list of the muted contacts' deposit-token hashes. These hashes are already known to the relay; the list tells it which ones are muted.
- The push token registered for the mailbox. The same phone may register the same push token for its team mailbox and its contact mailbox, which links them.
- Invite slots: when they open, whether they are link or QR invites, when they are answered, and the SPAKE2 messages and sealed cards passing through them (it cannot open the cards).
- Sealed files: their sizes, when they are uploaded and fetched, and by which address.
- Edits (2.2.0) are hidden notices deposited without a wake, so like other notices they can be told from written messages by that and their size, and their timing suggests that someone changed a message soon after sending it.
- GIF searches: each query in plain text with the mailbox key that signed it (linkable to one phone), and which GIF URLs each address fetched.
- Reports: a report sends the reported contact's mailbox ID, a note and the messages the reporter chose, in readable form, for the operator to review. They are kept 90 days.
- The deposit tokens themselves: a deposit sends the 32-byte token to the relay, which stores only its hash, but an operator who logs requests could keep it.

**Could, if malicious:** drop, delay, reorder or replay deposits (replays are discarded by the phone; a message can't be opened twice); answer a deposit with "removed" (403), which from 2.1.1 makes the sender's phone show the contact as "not delivered" while the relay keeps refusing, and mark what was waiting as not sent (a 2.1.0 phone instead marks the contact "removed you" and stops writing until they add each other again); drop a restored phone's requests for keys or the answers, so messages to that contact wait (for a contact not known to run 2.1.1, a day at most, then they go as in 2.1.0); keep two 2.1.1 phones that added each other before 2.1.1 writing in clear only by dropping everything one of them sends, because every message a 2.1.1 phone sends says it opens sealed envelopes; claim a push token is invalid; not wake a phone; use a deposit token it saw to fill that mailbox or wake that phone, within the relay's limits; play either side of an invite exchange, which gives it one guess at a 6-digit code per invite (and none against a QR code); keep everything above instead of deleting it; replay a signed request to another relay only where that relay doesn't bind requests to its own name (see [cryptographic-design.md](cryptographic-design.md#the-relay)).

**Cannot:** read any message, file, card or backup; read a sealed contact envelope (2.1.1) or sealed team envelope (2.2.0); tell from a 2.2.0 team deposit by token which agent wrote it (the address it comes from aside); forge a message that opens; make a 2.1.1 phone believe a contact removed it (only the contact's sealed notice does that); add itself as anyone's contact without the invite secret; sign in as an HQ Server without its relay key; collect from or acknowledge a mailbox without its key.

### Apple Push Notification service and Firebase Cloud Messaging

The relay asks Apple (iPhone) or Google (Android) to wake a phone.

**Apple sees:** the device token, the time, a fixed alert text (one of: "New message", "New broadcast from HQ", "Urgent from HQ / Open Dossier to read it.", "Urgent: open Dossier now.", "Notifications are working."), a category, and a **badge count**: the number of messages waiting in that mailbox that are not hidden notices (for team pushes, the unread count HQ Server gives). From 2.1.0, hidden notices are not counted and don't wake the phone; muted contacts' messages are counted but don't wake it. Urgent (SOS) wakes come through muting, at most 3 per contact per hour (from 10 December 2026).

**Google sees:** the device token, the time, and a kind (`message`, `broadcast`, `urgent`, `sos` or `test`). No badge.

**Neither sees:** the sender, the conversation, names or any content. Both see the phone's app and the timing pattern of its wake-ups.

### Network attackers

Phones reach HQ Server over the local network, a VPN, or a relay over TLS. Contacts' traffic goes to the relay over TLS (HTTPS and WSS).

**Can:** see IP addresses, timing and sizes; block traffic. Anyone who can break or intercept the TLS connection to a relay sees what the relay sees, including deposit tokens (see above).

**Cannot:** read or change the secure channel to HQ Server (mutually authenticated, forward secret, hybrid post-quantum, every frame authenticated in order); impersonate HQ Server (the phone pins HQ Server's public key from the pairing code); read or forge end-to-end messages, files or cards.

A relay named with `ws://` (no TLS) is accepted in invite links and cards, for test builds. Content stays sealed over it, but its deposit tokens cross the network in the clear.

### Someone holding a stolen, locked phone

**Cannot,** short of breaking the phone's own protection: open Dossier's data. On Android every value Dossier keeps is encrypted under a hardware-backed Keystore key that works only while the phone is unlocked; on iPhone Dossier's Keychain items are "when unlocked, this device only" and its files have file protection Complete, and the keys to private data also need Face ID or the passcode; from 2.1.1 that includes everything about contacts outside a team (their conversations, the contact list and its marks, sessions, drafts, the outbox, SOS alerts, the blocked and muted lists), which 2.1.0 kept behind the phone's unlock only. Nothing is in Android backups. On iPhone the agent's own files and photos are excluded from iPhone backups; the engine's sealed files are not, so an iPhone backup (iCloud or a computer) holds them still sealed, under keys that are "this device only" Keychain items. From 2.1.1 Dossier notices when its data has come back from such a backup and restarts every conversation's sending keys (see [cryptographic-design.md](cryptographic-design.md#iphone)).

**Exceptions:** on Android, the caller book (names only, without classified agents) opens after the phone's first unlock, so caller ID works on a locked phone. Notifications show only the fixed texts above. A phone paired with HQ Server can be removed there with "erase the phone"; it then erases Dossier's data the next time it connects. From 2.2.0, Erase in the phone's Settings is offered with or without HQ Server; with one, the phone first asks HQ Server to remove this device (waiting at most 5 seconds), so its key stops working there too; if HQ Server can't be reached, it keeps the device until its owner removes it.

### Someone with the phone unlocked

**Can** see what the owner can see once Dossier itself is unlocked. Search (2.2.0) adds nothing to this: it reads only what the phone holds, writes no index, and leaves classified chats out unless Face ID, a fingerprint or the phone's lock is given again for that search. A Recovery Code, password or two-factor code copied with Dossier's Copy buttons is cleared from the clipboard after 60 seconds on both phones (from 2.2.0; Android cleared passwords and codes after 90 seconds before); on iPhone it is copied to this device only, not to Universal Clipboard, and on Android it is marked sensitive. Until then other apps allowed to read the clipboard can read it. Dossier asks for Face ID, a fingerprint or the screen lock to open the app and again for classified contacts and agents, but a phone is only as safe as its lock.

On Android, from 2.1.0, values Dossier has decrypted are kept in the app's memory while the phone stays unlocked (the hardware key store is slow on some phones) and dropped when the screen turns off or the phone is found locked; from 2.1.1 they are overwritten with zeros when dropped, replaced or removed (copies the engine has made are not). On Android, contacts' data needs the phone unlocked and Dossier's own lock, but not a biometric check at the key level. On iPhone, the key to the engine's sealed files is held in the app's memory once read after Face ID, for as long as the app runs (Face ID protects a cold start), so that work finishing after Dossier locks can still be saved.

### A modified client

Someone can run a changed copy of the app, or their own implementation, against the same protocols.

**Can:** keep anything it receives (disappearing, view-once and listen-once are enforced by the recipient's app); keep the original text of an edited message (no history is kept by honest apps, but a modified one can keep what it received); edit its own messages after the 15-minute window by stating a false edit time (the window is checked against the sender's own times, so it is a rule for honest apps); send ordinary team messages marked `quiet`, so HQ Server doesn't notify for them (2.2.0; HQ Server's rate limits still apply); not send receipts, or send false ones about its own messages; mark any message it sends urgent, which wakes the recipient with the SOS alert even if muted (at most 3 times an hour per contact on NexomCore's relay from 10 December 2026; before, within the relay's general limits); ask for the recipient's public keys (answered at most once every 10 minutes); fill the recipient's mailbox with deposits that don't open or don't read (a 2.1.1 phone deletes them as it collects; before 2.1.1 they stayed until the relay dropped them); send any name, photo or file name it likes (file names are reduced to one safe name on receipt, photos are decoded at most 512 pixels on a side); send many hidden notices (they never wake the recipient, and receipts are never answered).

**Cannot:** read others' messages; act as someone else; change, edit or delete another person's messages; make an edit apply to a message from someone else or in another conversation, or to an SOS, a view-once file or a message that was deleted or has expired; make a reaction show anything but one emoji, or on a message outside that conversation; make a reply show a message that isn't on the recipient's phone; make the recipient's phone send a receipt that tells it when the phone is online for a message nobody could see (receipts are never sent for blank messages or ones that expire within a minute, and receipts are never answered); make a sealed envelope pass as another contact's (the envelope inside must open with that contact's session); make a restored phone take keys that aren't the contact's, or replay an older answer (see [cryptographic-design.md](cryptographic-design.md#asking-a-contact-for-its-keys-after-a-restore-211)).

## Limitations

These are known and deliberate, or not yet addressed.

1. **No independent audit.** Only internal reviews so far ([reviews.md](reviews.md)).
2. **Metadata is visible** to the relay (above), HQ Server (team only), Apple and Google. There is no padding and no cover traffic. From 2.1.1 contact envelopes between 2.1.1 phones are sealed as a whole, and from 2.2.0 team envelopes through the relay between 2.2.0 phones (with HQ Server 2.2.0) too, so the relay no longer sees sender and recipient IDs there; it still sees which token deposits into which mailbox, when, how much, whether it wakes the phone, and from which address. Before 2.1.1, with contacts still on 2.1.0, and for team messages left in relay mailboxes by older apps or with an older HQ Server, the envelope's IDs and times are visible. Deposit tokens are sent to the relay as they are, not proven.
3. **Trust on first use in teams.** A phone pins the first identity it sees for each agent (from HQ Server's list, or the first message, which must match HQ Server's list). Safety-number comparison is optional.
4. **Contacts: one online guess per invite.** A 6-digit code gives one chance in a million per invite to whoever has the link, or to the relay. The link and the code should travel separately; the app asks for the code to be said aloud. A QR code carries 256 bits and can't be guessed.
5. **Contacts: the inviter sees only what the guest chose.** Someone who photographs a QR code within its minute could answer first under the expected name. The real guest's attempt then fails ("already used"), and safety numbers can be compared afterwards.
6. **Protocol 1 is still spoken** to team agents whose apps predate prekey bundles, and the HQ Server channel still accepts the older handshake (not post-quantum) from such phones. Against those, a compromised HQ Server can read and forge messages.
7. **No one-time prekeys.** A first message can be replayed to the ratchet layer if its session state has been dropped while the prekeys it names are still kept (up to about three weeks, and from 2.1.1 for good for prekeys given to a contact); the app discards envelope IDs it already has.
8. **Sender Keys have no post-compromise security.** A leaked group or broadcast chain reads later messages until a new chain starts, which happens when a member is removed.
9. **HQ Server's identity key is a single root.** It is never rotated; the keys sealing HQ Server's device list and contact cards, its messaging identity and its ML-KEM key are derived from it. Theft of it opens every copy sealed for HQ Server, including the post-quantum ones.
10. **Plaintext history on phones.** Message history exists only in each phone's kept data, together with up to 2,000 skipped message keys per session state. Compromise of an unlocked phone reveals it.
11. **Deletion is not erasure.** Delete for everyone, disappearing and view-once remove copies; a reader keeps what it already decrypted, and a modified app keeps everything.
12. **Screenshots.** Dossier blocks screenshots and screen recording by default (Android: `FLAG_SECURE`; iPhone: the window is drawn in the secure-text layer and covered while the screen is captured). The person can allow them for a moment in Settings. Nothing stops a second camera.
13. **Reports are unverifiable.** There is no message franking; a report shows the reporter's account of the messages, in readable form, to the relay's operator.
14. **Mute is enforced by the relay.** It relies on the relay honouring the muted list. An SOS (urgent) notifies even when muted, which a modified contact's app can use; from 10 December 2026 NexomCore's relay limits urgent wakes to 3 per contact per clock hour, so a muted contact can still wake you 3 times an hour, and a 4th real SOS from one contact within the same hour is delivered but doesn't wake the phone (the relay can't tell a real SOS from a fake one).
15. **A blocked person can come back** with a new installation (a new identity) and a new invite. Blocking is a courtesy against the same identity.
16. **The backup file is as strong as where it is kept and the Recovery Code.** Both together are the agent.
17. **HQ Server on Linux without an admin passphrase** keeps its keys as owner-only files. Anyone with HQ Server's account or root on that machine has every HQ Server key.
18. **One implementation of protocol 2.** Protocol 1 has been cross-checked against a second implementation; protocol 2 is checked by known-answer tests of its derivations ([test-vectors.md](test-vectors.md)) but has no independent implementation.
19. **Library maturity.** The ML-KEM library is a pre-1.0 release.
20. **Relay request binding depends on configuration.** A relay binds signed requests to its own name when its operator configures that name, and otherwise to the request's `Host` header, which a dishonest relay can set to another relay's name.
21. **Prekeys given to contacts are kept for good** (from 2.1.1, at most one of each kind a week), so that a contact can always start a session from them. Someone who later obtains this phone's identity key together with those prekeys could read the first messages of sessions contacts started from them. Planned: drop such a key once every contact given it has newer keys.
22. **After a restore, contacts still on 2.1.0 are waited for a day at most.** A 2.1.0 phone can't send its current keys, so messages to it wait up to a day, then are sealed from the keys in its card; if its phone has deleted those keys, those messages are lost, as in 2.1.0 (no delivered tick shows). While any contact's keys are awaited, receipts, renames and the removal notice to it are skipped.
23. **A request for keys shows the relay that a restore happened**: it is a quiet deposit of its own size.
24. **One connection or address links mailboxes.** A phone that collects its own mailbox and deposits into contacts' mailboxes from the same address or over the same connection lets the relay link them. Hidden notices (ticks, reactions) can be told from written messages by their size and missing wake-up. Fixing these needs padding, separate connections or a proxy.
25. **A damaged contact store stops contact messaging.** From 2.1.1, contact data that is kept but won't read is reported as an error rather than taken for empty and saved over; there is not yet a way in the app to set it aside and start again.
26. **Deposits that can't be read are deleted.** From 2.1.1 a phone deletes any deposit it can't open or read, so any later format must only ever be sent to phones that have said they read it (as `seals` is).
27. **HQ Server lets a pairing code take a former agent ID** (2.0.4, still in 2.2.0). A phone pairing with a valid code may ask to keep an agent ID that belonged to an agent no longer paired with that HQ Server. It needs a pairing code, which only HQ Server's owner can make. To be fixed in an HQ Server release.
28. **A team SOS through the relay is still linked to the sending phone** (2.2.0, a deliberate choice). It is sealed, but signed with the phone's mailbox key so that it always wakes the recipient (deposits by token wake urgently at most 3 times an hour). So each phone still registers its teammates' mailbox keys with the relay, which therefore knows which phones form a team, and sees which phone sent an SOS to which mailbox.
29. **Team deposit tokens come from HQ Server's identity key** (2.2.0). HQ Server can derive every token, and so write into any agent's relay mailbox; it can already deliver anything to its agents, and what is written must still open against the claimed sender's pinned identity. A token is bound to the sender's device key, so it changes when that key does; a phone that moved to a new key gets new tokens with HQ Server's next peer list, and deposits refused meanwhile reach the teammate through HQ Server.
30. **`quiet` is the sender's word** (2.2.0). A team edit's envelope says `quiet: true` in clear so HQ Server doesn't notify for it; HQ Server can't read bodies to check, so a modified app could mark real messages quiet. They still count against its rate limits.
31. **Edits are limited in time only for honest apps** (2.2.0). The 15-minute window is checked against the sender's own times; a modified app can edit its own messages later. It can never edit someone else's message. Honest apps keep no edit history, but anyone who received the original may have kept it.
32. **FaceTime and WhatsApp calls are not Dossier's** (2.2.0). The buttons on a contact's page hand that contact's phone number (or, for FaceTime, email address) to FaceTime or WhatsApp, only when tapped; on Android, holding the WhatsApp button for a call looks up WhatsApp's own entry for that number in the phone's contacts. What happens next is governed by those apps, not by Dossier's encryption or this threat model.
33. **Voice messages can be overheard.** Listen once is enforced by the recipient's app, as view once is; and anyone near the phone can hear a voice message as it plays.
