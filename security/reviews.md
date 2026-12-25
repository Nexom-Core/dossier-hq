# Security reviews

What has been reviewed, what was found and what was done about it, by version. Newest first.

> **No independent third-party audit of Dossier has been done yet.** Every review below was done for NexomCore, reading the source code; none was done by an outside firm. We'd welcome an independent review: see [SECURITY.md](../SECURITY.md).

The design is described in [protocol-specification.md](protocol-specification.md), [cryptographic-design.md](cryptographic-design.md) and [threat-model.md](threat-model.md).

## 2.2.1 (December 2026)

**iPhone 2.2.1 (build 24) and Android 2.2.1 (version code 17)**, **HQ Server 2.2.1** (published 25 December 2026), and NexomCore's relay, updated on 20 December 2026 to close mailboxes. Android 2.2.1 is on Google Play; iPhone 2.2.1 was in App Review when this was written. Once built, the security-relevant changes had separate review passes by AI agents working from the code: rejoining HQ Server and finding it on the home network; closing mailboxes (two passes); streaming files; and the changes that make messages arrive sooner (concurrency and resource use). What they found was fixed before release, with tests. These were NexomCore's own reviews: **no third-party audit has been done yet.** The statements about 2.2.1 in these documents were checked against the 2.2.1 code.

The full automated regression suite passed on the release code before it shipped: the engine and relay tests, the Mac app, every on-screen test on iPhone and Android, and updating an iPhone from the previous release.

**What changed, and what it means for security**

| Change | Security effect |
| --- | --- |
| **Rejoining HQ Server** (phone and HQ Server 2.2.1) | An agent HQ Server still lists, or holds after it left with its data, pairs again as itself only by signing `"dossier rejoin v1"` ‖ HQ Server's key ‖ the pairing code's token ‖ the agent ID ‖ the new device key (each length-prefixed) with its identity. HQ Server verifies it strictly against the identity it pinned for the agent. Wrong, missing or replayed proofs are refused; a revoked key, or one that left, never rejoins; an agent removed as lost still needs its Recovery Code. HQ Server pins an agent's identity once, and only a Restore or a move clears it. See [cryptographic-design.md](cryptographic-design.md#pairing-with-hq-server). |
| **Closing a mailbox** (apps 2.2.1, relay 20 December 2026) | Erasing Dossier closes the phone's contact mailbox with a request signed by the mailbox key. The relay deletes what waited and keeps a mark for a year: the close time and the token hashes allowed then. A stale or replayed close is refused, a collect signed before the close never reopens it, and only the tokens allowed at close are told "closed". Contacts then show as no longer here; Replace is offered only for a contact that's no longer here or removed you, shows the new safety number, never merges keys and never carries the SOS mark. Best effort: at most 5 seconds, and erasing goes ahead without it. |
| **Finding HQ Server at home** | Only on HQ Server's home network, only private addresses; every route authenticates HQ Server's pinned key; an address or port found nearby is never stored. HQ Server reports its real port. See [threat-model.md](threat-model.md#network-attackers). |
| **Streaming files** | Files and voice messages are sealed and opened a few 256 KB chunks at a time, in the same STREAM-like format as before. Plaintext reaches its place only through a uniquely named part file, renamed after the last chunk authenticates. An upload cut off after bytes went out is never sealed again. ChaCha20-Poly1305 is the same library, now in place and with its NEON code on 64-bit ARM, checked by an RFC 8439 known-answer test. |
| **Never erasing on keep-data** | When HQ Server says a phone left with its data and the phone can't open its agent at that moment (locked), it waits and tries again; before, it could erase everything. Found from a report of a phone that lost its data this way. |
| **Disconnect** | Refused while HQ Server can't be reached, so HQ Server isn't left listing a phone that thinks it left. |
| **Save to gallery** (Android) | Photos, videos and GIFs in chats can be saved to the phone's gallery, never view-once ones. That copy isn't sealed; the app says so the first time. |
| **Permissions** | Notifications are asked for with the first contact, the camera just before scanning. |
| **32-bit Android** | The engine is built for `armeabi-v7a` too. A download's size is capped to the file's length, and a RAW photo's preview is read only if it fits the memory Android allows, so a bad size can't crash a 32-bit phone. |

The Settings, Your code and onboarding changes move existing screens; Your code still asks for Face ID, a fingerprint or the phone's lock before it shows an invite.

**Found by the review passes, fixed before release**

| Found | Fixed |
| --- | --- |
| Rejoin and discovery: a port found nearby could be stored with HQ Server's record. | Never stored; HQ Server reports the port it listens on. |
| Rejoin and discovery: addresses found nearby that didn't answer were kept, without a cap per name. | Dropped; at most 3 per service name and 8 in all. |
| Rejoin and discovery: the phone could look nearby on any network (a café, a hotel), offering its device key to whatever answered. | Only on HQ Server's home network. |
| Rejoin and discovery: iPhone's look wasn't limited to `local.` and connected to resolve. | `local.` only, resolved without connecting. |
| Rejoin and discovery: a later bundle could replace an agent's pinned identity, so a device key alone could change the key a rejoin is checked against. | Pinned once; cleared only by a Restore or a move. |
| Rejoin and discovery: a revoked key, or one that left, wasn't ruled out as a rejoin's new key. | Never accepted. |
| Rejoin and discovery: identity signatures weren't verified strictly. | Strict Ed25519 verification (no small-order keys, no non-canonical signatures). |
| Mailbox close, first pass: Replace could be offered for a same-name contact still in use, and could carry the SOS mark over. | Offered only when the old contact is no longer here or removed you; SOS is asked separately. |
| Mailbox close, first pass: a collect signed earlier (in flight or replayed) could reopen a closed mailbox, and an older close could be accepted, also after a restart. | The relay keeps the close's signed time on disk and compares both. |
| Mailbox close, first pass: "closed" could be told to any token. | Only to tokens allowed at close; others get the answer for an unknown mailbox. |
| Mailbox close, first pass: closes weren't limited, marks were evicted in no order, an upload finishing after a close wasn't re-checked, and the mark was written after deleting. | Closes count against the per-address limit; marks are evicted by expiry; a finishing upload's token is checked again; the mark is written first and the request always answered. |
| Mailbox close, second pass: every close counted against the per-address limit, so a phone behind a shared address could be stopped from closing its own mailbox. | Only a close that leaves a mark counts. |
| Streaming: part files could collide with another's or with a link left there. | Unique random names, created new, removed unless committed, folder synced. |
| Streaming: an upload cut off after bytes went out could be sealed again and resent. | Never. |
| Streaming: a panic could hang the pipeline; not every buffer was zeroed; stale part files stayed; any write error said "out of space". | A panic can't hang it; every buffer is zeroed; stale parts are swept; only a full disk says so. |
| Streaming: a file sent to a contact wasn't recorded when the phone's own copy couldn't be kept. | Recorded. |
| Concurrency: a lock-order inversion when the phone forgets its data could deadlock it. | Fixed. |
| Concurrency: prekeys or contacts could be written after an erase. | Nothing is written after an erase. |
| Concurrency: contact files could be written partly; team voice was fetched ahead without bounds. | Contact files go through a part file and a rename, one large one at a time; team voice ahead only for the last 7 days, 20 at most and 50 MB, size-checked, with backoff and a stop on refusal. |
| Concurrency: on iPhone, contact files and the team voice cache could go into device backups. | Kept out of backups. |

**Known, not fixed in 2.2.1**

| What | Why not yet |
| --- | --- |
| Looking for HQ Server at home shows the phone's device public key to any device on that network that answers for the service. | The handshake fails for anything but HQ Server, and the key isn't secret; it's limited to HQ Server's home network and private addresses. |
| A closed mailbox leaves its ID, close time and allowed token hashes on the relay for a year, which tells the relay when Dossier was erased. | Needed to tell contacts; the relay knew all three before. |
| A malicious relay can answer "closed" and make a contact show as no longer here. | It can already refuse every deposit; Replace still needs a completed invite with the new person and shows the new safety number. |
| Closing is best effort: if the relay can't be reached within 5 seconds, or the app is deleted without Erase, the mailbox isn't closed and contacts' messages wait until the relay drops them. | Erasing must never wait on the network. |
| A held agent can rejoin only within the 30 days HQ Server holds it. | By design; after that, the Recovery Code. |
| The items under 2.2.0 below still apply, including HQ Server letting a pairing code take a former agent ID once it no longer holds that agent. | Not changed in 2.2.1. |

## 2.2.0 (December 2026)

**iPhone 2.2.0 (build 23) and Android 2.2.0 (version code 16)**, and **HQ Server 2.2.0** (published 18 December 2026). NexomCore's relay was not changed. Each of the four features below had a written design with a check against the OWASP Top 10 (servers) and the OWASP Mobile Top 10 (apps), each with tests; then, once built, a code review pass by AI agents working from the code. What those passes found was fixed before release, each fix with a test that failed before it, and the full regression suite (engine tests and on-screen tests on both phones) was run before release. These were NexomCore's own reviews: **no third-party audit has been done yet.** The statements about 2.2.0 in these documents were checked against the 2.2.0 code.

**What changed, and what it means for security**

| Change | Security effect |
| --- | --- |
| **Team messages through the relay sealed** | While HQ Server is away, a team message between two 2.2.0 phones (with HQ Server 2.2.0) is sealed as a whole to the recipient's identity (`DST1`, its own label, so it can't be replayed between team and contact mailboxes) and written with a token for that ordered pair of agents, which HQ Server derives from its identity key and binds to the sender's device key. The relay no longer sees agent IDs, times or flags, or which phone wrote an ordinary message. An SOS is sealed too but still signed with the phone's key, by choice, so it always wakes the phone; the relay therefore still sees which phones form a team and who sent an SOS. See [cryptographic-design.md](cryptographic-design.md#sealed-team-envelopes-and-deposit-tokens-220). |
| **Edit a message** | A hidden `edit` notice in the same encrypted conversation, applied only to the sender's own message in that conversation, within 15 minutes (2 minutes' slack for clocks), never to an SOS, a view-once file, or a deleted or expired message. It never notifies. No history is kept, on the phones or in HQ Server's own conversations. Early edits are held, 200 at most, a day at most. |
| **Search** | On the phone only, over what it already holds; nothing sent, no index written, queries not kept. Classified chats only after Face ID or the phone's lock, for that search. View-once file names aren't searched. |
| **Voice messages** | Recorded into the app's own temporary storage, sealed and sent as a file (with its length in the sealed body), at most 300 seconds and 4 MiB, checked when sending and receiving. The recording is deleted once sent or cancelled. Listen once is view once for voice, one-to-one only. The microphone is used only while recording. |
| **Settings** | Erase is offered with or without HQ Server; with one, the phone first asks HQ Server to remove the device (at most 5 seconds; best effort). Copied Recovery Codes, passwords and two-factor codes are cleared from the clipboard after 60 seconds on both phones (Android's passwords and codes were 90 seconds); on iPhone they're copied to this device only. The moving-in screen refuses a code of the wrong kind (HQ Server's pairing code where the old phone's code is expected, and the other way round). |
| **FaceTime and WhatsApp on a contact's page** | Only the contact's phone number (or, for FaceTime, email address) goes to that app, and only when tapped. Those calls and chats are FaceTime's or WhatsApp's, not protected by Dossier's encryption. |

The settings changes and the FaceTime and WhatsApp buttons were checked against the code for these documents; we have no separate design review on record for them.

**Found by the review passes, fixed before release**

| Found | Fixed |
| --- | --- |
| A phone replaced by a move, a Recovery Code restore or a new device key could still write to teammates through the relay with the tokens it had kept. | Tokens are bound to the sender's current device key, so they change when the phone does. |
| A sealed team deposit collected while the phone's identity couldn't be read (locked after a restart) could be lost. | Such deposits are left on the relay, and the identity is read again later. |
| A token deposit the relay refused could fall back to a deposit signed with the phone's key, so a relay could make phones identify themselves again. | The fallback happens only where the token isn't known (a relay before 2.0, or a teammate not yet collecting with tokens); a refused, full or busy deposit waits. |
| A team mailbox could keep deposits that weren't team envelopes. | Anything that can't be decoded, opened or read as a team envelope is deleted on collect. |
| Delete notices through the relay weren't yet sealed and written with the token. | They are, without a wake. |
| HQ Server could list tokens for a phone it didn't have on record as taking them. | No token list for such a phone. |
| HQ Server kept the text of edits in its own copy. | An edit rewrites HQ Server's copy; the edit's own text isn't kept. |
| An edit outlived a disappearing message. | An edit gets its message's remaining timer and goes when the message is deleted. |
| Edits that arrived before their message (contacts) weren't held, and held edits had no cap. | Held a day at most, 200 at most, for contacts and team chats. |
| A sender's clock running fast could lose its edit. | Both times compared are the sender's. |
| Search could show a view-once file's name or caption, or messages of an agent no longer listed (who may have been classified). | Never shown; unlisted agents' messages only when classified chats are included. |
| A recording could start, or stay on, after a quick tap or the microphone question. | Recording starts only while the finger is still down. |
| Recordings could be left on disk; a received "voice" over 4 MiB was treated as a voice message. | Recordings are deleted when the chat closes and at launch; a received one over 4 MiB is a plain file. |

**Known, not fixed in 2.2.0**

| What | Why not yet |
| --- | --- |
| A team SOS through the relay is signed with the phone's key, so the relay keeps teammates' allow lists and sees who sent an SOS. | A deliberate choice: an SOS must always wake the phone, and token deposits' urgent wakes are limited. |
| A team envelope through the relay is sealed to the identity in HQ Server's current list, not to the identity this phone pinned. A dishonest HQ Server could list another key and open that outer seal; it would learn the metadata it already sees as the team's server, not the message, which is still sealed to the pinned identity in the ratchet. | Later. |
| `quiet` is set by the sender in clear: a modified app could send real team messages that don't notify. | HQ Server can't read bodies to check; its rate limits still apply. |
| The 15-minute edit window is checked against the sender's own times, so a modified app can edit its own messages later. | A rule for honest apps; it can never edit anyone else's message. |
| A phone that goes back to an older app (only by sideloading on Android) isn't detected: teammates may refuse what it deposits through the relay (it then arrives through HQ Server), and it may be sent edits it shows as an empty message. | Rare; HQ Server still delivers. |
| HQ Server 2.2.0 still lets a pairing code take a former agent ID (see 2.1.1 below). | Needs an HQ Server release. |
| The relay's view of addresses, sizes and timing, and hidden notices told apart by size and missing wake-up, as in 2.1.1. | Needs a transport change. |

## 2.1.1 security release (December 2026)

Writing these security documents meant checking every statement in them against the code, and that review found weaknesses in 2.1.0 and earlier. A separate review pass by AI agents, working from the code alone, over the finished 2.1.1 changes then found more, including problems in the fixes themselves; those were fixed too, and the changes were looked at again in further passes. Both were NexomCore's own reviews: **no third-party audit has been done yet.** Each fix came with a test that failed before it, and those tests stay in Dossier's regression suite.

Fixed in **iPhone 2.1.1 (build 21) and Android 2.1.1 (version code 14)**, and on NexomCore's relay on 10 and 11 December 2026. HQ Server itself was not changed; the restore fixes apply to team conversations on the phones as well as to contacts.

**Found while preparing these documents**

| Found | Fixed |
| --- | --- |
| **Restoring an older backup file, or moving to a new phone, could reuse message keys.** The restored conversation state carried on from where the backup was made, so the phone sealed new messages with keys and nonces it had already used after that. Anyone who had kept the earlier messages (a relay operator, for example) could have read and forged messages. | After any restore, no conversation sends on its old keys: each starts afresh with a new key agreement, and the phone's group chains are replaced. Identities and safety numbers stay the same. |
| **The relay could see who writes to whom among contacts.** The envelope of each contact message was readable by the relay: sender and recipient IDs derived from each person's identity, send and expiry times, and on first messages the sender's identity key. | Envelopes between 2.1.1 phones are sealed as a whole to the recipient. The relay sees only the mailbox, the contact's deposit token, the size, the time and whether it wakes the phone. Phones still talk to contacts on 2.1.0, in clear as before. |
| **iPhone: contacts' conversations and the contact list were not behind Face ID.** They were Keychain items readable whenever the phone was unlocked, unlike team messages; the photo gallery's key too. | They are moved into the sealed files that need Face ID or the passcode on first launch, without losing anything if the move stops part way; the gallery's key needs Face ID too. |
| **A relay could cut two people apart.** One refusal from a contact's relay marked the contact "removed you" for good, and nothing more was sent. | A refusal shows "not delivered" and writing stays possible; it clears once a message goes. Only the contact's own sealed notice says they removed you. |
| **Android: decrypted values dropped from memory were not overwritten.** | They are overwritten with zeros when replaced, removed or dropped when the screen turns off. |
| **Relay: uploads cut short kept the room they had reserved**, so the file store could be filled on purpose. | The room is given back however an upload ends. |
| **Relay: urgent wake-ups got round Mute without limit.** A modified app could mark every message urgent. | At most 3 urgent wake-ups per contact per hour; more are delivered without waking the phone. |
| **Invite codes were very slightly biased** (the plain remainder of a 32-bit random number). | Every 6-digit code is equally likely (rejection sampling). |
| **Connecting to HQ Server again after it had let a phone go reused a device key HQ Server had removed**: the phone seemed to connect, then was refused. | Connecting always uses a fresh device key. |
| **A phone restored with a relay of its own** went back to NexomCore's relay and stopped receiving. | The setting is kept in the backup file and in a move. |

**Found by the separate review pass**

| Found | Fixed |
| --- | --- |
| After a restore, sessions started from the keys in a contact's card, which the contact's phone deletes a few weeks after replacing them: messages, an SOS too, could be lost without a word. | Keys a phone gives out to contacts are kept for as long as the agent exists, and 2.1.1 phones send each other their current keys once. After a restore, messages to a contact whose phone may have deleted the kept keys wait, shown so, while the contact is asked for its current keys; the answer must be signed by the contact's identity. |
| A relay dropping the one notice that says "I open sealed envelopes" could keep a conversation in clear for good. | Every message says so. |
| The first messages after adding someone were in clear, showing who adds whom. | Each card says whether its phone opens sealed envelopes, so contacts added on 2.1.1 are sealed from the first message. |
| Android: a read during the screen-off wipe could copy a half-wiped value, which could then be taken for empty and saved. | One lock for reads and wipes; a value that won't read is an error, never empty. |
| iPhone data brought back by restoring an iPhone backup (iCloud or a computer) could bring back older conversation state, and so the same key reuse as an old backup file. | A per-installation mark kept outside iPhone backups is compared with one kept in the data; if they differ, every conversation starts afresh as after a backup file. The mark is checked before anything opens, and its folder is excluded from backups before it is written. |
| iPhone: moving contacts' data behind Face ID could bring back an old copy, or show a store not yet moved as empty before Face ID. | The old copy is removed only once the sealed one reads back the same; a store not yet readable counts as locked, never empty. |
| A move to a new phone lost a self-hosted contact relay. | It moves with the rest. |
| Deposits that couldn't be opened stayed in the mailbox, so contacts could fill it; junk marked as a sealed envelope was never cleared. | Every deposit that can't be decoded, opened or read is deleted as the phone collects. |
| Reconnecting to HQ Server saved the new pairing before the new key; and a connection cut short after HQ Server had taken the new key made yet another key next time, which HQ Server refused. | The key is saved first, and kept and reused until the connection completes. |
| A backup made on 2.1.0 (so every backup file that existed) restored weeks later still sealed with keys the contact had deleted. | Nothing is sealed with keys that may be gone: messages wait while the contact is asked for its keys. |
| Messages waiting for a contact still on 2.1.0 (which can't answer) could wait for ever, and the requests filled its mailbox. | They wait a day at most, then go as 2.1.0 would have sent them; three requests per contact in all. A refused request shows "not delivered". |
| What was waiting to be sent in a backup could be sent again after a restore, including an old SOS as if new. | Restored waiting messages show as not sent and the restored outbox is emptied, so nothing goes twice; an SOS alert shows the time the SOS was raised. |
| An answer giving a contact's keys could be replayed by anyone holding that contact's older signed keys. | An answer counts only while the phone is waiting, for the nonce of its own last request, signed by the contact's identity. |
| Two checks running at once could send held messages twice. | They are claimed under a lock first. |
| A contact who was away answered an older request, which was then rejected; and the one-day fallback also applied to 2.1.1 contacts who were simply away. | The same nonce is used until an answer comes; only contacts not known to run 2.1.1 fall back after a day (2.1.1 contacts are asked again daily). |
| A held message lost its place if it couldn't be sealed (the phone locked meanwhile); the answer's signature covered the keys' JSON, which a later version could change. | It is put back to wait; the signature covers the keys' fixed fields. |

**Known, not fixed in 2.1.1**

| What | Why not yet |
| --- | --- |
| The relay sees each phone's address, so a phone collecting its mailbox and then depositing into others (one connection) links them. Hidden notices (ticks, reactions) can be told from messages by their size and missing wake-up. Team messages left in relay mailboxes while HQ Server is away show agent IDs. Deposit tokens are sent to the relay as they are. | Needs a transport change (padding, separate connections or a proxy), or HQ Server, relay and apps changed together. |
| Urgent wake-ups are limited per contact per clock hour: a muted contact can still wake you 3 times an hour, and a 4th real SOS from one contact in the same hour doesn't wake the phone (it is still delivered). | The relay can't tell a real SOS from a fake one. |
| iPhone: after the first Face ID, the key to the sealed files stays in memory while Dossier runs. | By design, so work finishing after Dossier locks can still be saved; Face ID protects a cold start. |
| Android: contacts' data needs the phone unlocked and Dossier's lock, but not a biometric check at the key level; only the in-memory cache is wiped, not every copy the engine makes. | Later. |
| HQ Server 2.0.4: a pairing code can be used to take an agent ID that belonged to a former agent no longer paired. | Needs an HQ Server release. |
| A contact store that won't read (damaged) now stops contact messaging with an error rather than being saved over as empty, but there is no way yet to set it aside from the app. | Later: keep a damaged copy aside and tell the person. |
| Keys given out to contacts are kept for good (at most one a week), so someone who later gets this phone's identity and those keys could read past first messages sent with them. | Later: drop one once every contact given it has newer keys. |
| After a restore, messages to a contact still on 2.1.0 wait up to a day, then go from the keys in its card; if its phone has deleted those, they're lost, as in 2.1.0 (no delivered tick shows). | A 2.1.0 phone can't send its keys. |
| While a contact's keys are awaited, receipts, renames and the removal notice to it are skipped. | Minor. |
| Any deposit a phone can't open or read is deleted, so a later format must only ever be sent to phones that have said they read it. | A rule for future versions. |
| A request for keys has its own size and no wake-up, so the relay can tell that a restore happened. | Minor. |

## 2.1.0 (December 2026)

A review of everything 2.1.0 adds to chats with contacts: replies, reactions, delivered and read ticks, muting, favourite and classified contacts, and unsent text. Found and fixed before release (iPhone 2.1.0, Android 2.1.0):

| Found | Fixed |
| --- | --- |
| Read receipts could be sent when the iPhone app wasn't really in view. | A conversation counts as read only while it's actually on screen. |
| A classified contact's name could appear in an error message shown in another chat. | Errors no longer name a classified contact. |
| The "read ticks off" setting was lost when restoring from a backup file or moving to a new phone, so read receipts could start being sent again without the person knowing. | The setting is kept in the backup file and moves with the phone. |
| A receipt could be lost if the app stopped at the wrong moment (marked as sent before it was on its way). | A receipt stays owed until it's handed to the relay or queued; sending one twice changes nothing. |
| A modified app could learn whether a phone is online by sending it blank or quickly-expiring messages and waiting for the delivered receipt. | No receipt is sent for a message nobody could see: blank (only whitespace or invisible characters) without a file, or expiring within a minute. |
| Reactions sent in quick succession could leave the two phones disagreeing about which reaction is current. | Reactions (and receipts) are sealed and handed over one at a time, in order. |

What 2.1.0 deliberately doesn't do, and why, is in [threat-model.md](threat-model.md). In short: a reply carries only the ID of the message it answers, never its text, so a deleted or disappearing message doesn't live on in a reply; reactions, ticks and replies travel as ordinary sealed messages, so the relay learns nothing new about what is said; muting tells the relay only which of the tokens it already knows shouldn't wake the phone.

## 2.0.x: public issues #3 and #4 (December 2026)

Found in our own review of the contact chat code after 2.0 was released, and published as issues before the fix was out.

| Issue | Affected | Fixed in |
| --- | --- | --- |
| [#3 Contact messages can go missing or come back](https://github.com/Nexom-Core/dossier-hq/issues/3). Sending or deleting while a file downloaded or waiting messages were being sent could save an out-of-date copy of the chat: a sent message could disappear, a waiting one never go, a deleted one come back. | iPhone 2.0.0-2.0.3, Android 2.0.0-2.0.1 | iPhone 2.0.5, Android 2.0.4 |
| [#4 Two contact messages could share an encryption key (very unlikely)](https://github.com/Nexom-Core/dossier-hq/issues/4). Two messages sealed to the same contact at almost the same instant could start from the same session state and so use the same message key; someone holding both (such as a relay operator) could learn something about them. Not seen in practice. | iPhone 2.0.0-2.0.3, Android 2.0.0-2.0.1 | iPhone 2.0.5, Android 2.0.4 |

Fixes: the kept chat, contacts and outbox are changed only under a lock and never from a copy read before waiting for the network; the session state is saved before another message can be sealed, and a message isn't sent if its state couldn't be saved (for example because the phone locked). iPhone 2.0.5 and Android 2.0.4 also made sure that while the phone is locked, contacts and messages that can't be read are never taken for empty, so nothing is saved over or dropped on the relay. HQ Server and team chat weren't affected.

## 2.0 (3 December 2026)

A review of what 2.0 added: contacts outside a team (the invite exchange, deposit tokens, files and reports on the relay), an agent's own mailbox, and the backup file. Found and fixed before 2.0 was released; the relay fixes were deployed to NexomCore's relay before release.

| Severity | Found | Fixed |
| --- | --- | --- |
| High | A file name in a contact's message is the sender's choice and wasn't cleaned on receipt; a modified app could name a file so that opening it wrote outside Dossier's folder. | Names are reduced to one safe file name on receipt and wherever they're listed. |
| High | One person could fill the relay's file store for everyone, and files for a dropped mailbox or a blocked contact stayed 30 days. | Per-mailbox (500 MB waiting) and per-address (2 GB a day) limits; a dropped mailbox's and a blocked contact's files are deleted at once. |
| Medium | Invite slots could hold a lot of memory on the relay. | A relay-wide limit on waiting invite messages. |
| Medium | Being away looked like being removed: a mailbox nobody collected for 30 days was dropped, and contacts' phones then showed "removed you" and stopped sending. | An unknown mailbox answers differently from a removed contact, and the sender keeps the message; a mailbox with contacts is kept a year. |
| Medium | A contact's photo could crash the app on every launch (a small PNG can declare an enormous size). | Photos are decoded at most 512 pixels on a side and refused above 20,000. |
| Medium | Messages to a contact who was away could be lost: past a limit the relay dropped the oldest without telling anyone. | The relay refuses instead ("mailbox full") and the sender's phone keeps the messages and sends them later, in order. |
| Low | Replies from a relay named in a link or card were read whole (a hostile relay could exhaust memory). | Every reply is read only up to a fixed size. |
| Low | Reports were kept forever. | Deleted after 90 days. |
| Low | Per-address limits counted each IPv6 address separately. | An IPv6 address counts by its /64. |
| Low | An invite could still be accepted after it was declined or closed. | Only while asking. |
| Low | A guest whose card didn't reach the relay waited and then failed. | It's sent again. |
| Low | A file refused because the contact had removed you showed a generic error. | It says they removed you. |

Accepted, with the reason:

- **One online guess per invite** for someone holding the link but not the code, or for a malicious relay: 1 in 1,000,000 with a link and code, none with a QR code. The code should be said aloud, not sent next to the link.
- **The inviter sees only the name and photo the guest chose.** Safety numbers can be compared afterwards; an invite answered by someone else fails for the real guest.
- **`ws://` relays are accepted** in links and cards (for test setups). Content stays sealed; a deposit token sent over plain HTTP could be copied and used to fill that one mailbox.
- **Reports can't be verified**: there's no message franking.
- **Blocking isn't permanent**: someone blocked can come back with a new installation (a new identity).

Checked and found sound: SPAKE2 key confirmation (the inviter sends nothing that depends on the key before the guest's card opens; a wrong card, a second SPAKE2 message or a second guest closes the invite); cards bound to their slot and direction; tokens random and only their hashes on the relay; a deposit's sender must be a kept contact and open with its pinned identity; deletes and receipts act only on that contact's messages; contacts' files sealed with their own keys and fetched once; the backup file (128-bit code, header bound into the key, chunks bound to position and end, names from a fixed list).

## Before 1.0 (27 November 2026)

A review of the whole project before the first release: HQ Server and its web dashboard, the shared engine (protocol, cryptography, access rules), the relay, and the apps (iPhone, Android, Mac, Windows), following the OWASP Top 10 for web and mobile and tracing code paths. Four separate read-only reviews; every finding was checked against the code. Dependency audit: no known vulnerabilities in the Rust dependencies. Everything below was fixed before 1.0 was released; the relay's fixes were deployed to NexomCore's relay on 27 November.

**Critical and high**

| Area | Found |
| --- | --- |
| Relay | One malformed request could crash the relay and lose every queued message. |
| Apps, engine | Vault file names could escape their folder (including through names HQ Server opened for others). |
| Windows HQ Server | Files in messages opened in Windows' default app with the sender's extension (an `invoice.bat` would run). |
| HQ Server dashboard | The first visitor could claim a newly installed HQ Server. Now it needs a one-time setup code; Windows HQ Server has no web dashboard. |
| Engine | A file shared only with HQ Server could reach every agent through an unclassified parent folder; HQ Server could also make an agent's folder public or move classified files to another agent. |
| Android | No app lock (the iPhone app already asked for Face ID). |
| Relay | Anyone could block or fill every mailbox by exhausting replay-protection memory or the message store. |
| Engine, HQ Server | Memory and connections could be held without signing in (frame sizes reserved before reading, no handshake or idle timeouts). |

**Medium**

- Relay replay protection could be bypassed by re-spelling a key in Base64; signed relay requests weren't bound to one relay (now every signature names the relay it's for); pushes and waiting sessions had no limits.
- Dashboard password lockout could be bypassed with parallel requests; some dashboard requests returned classified contacts without the password step-up.
- Android secrets could be opened while the phone was locked; Android AutoFill trusted any app's claimed website and loose package matches.
- The iPhone engine's file key wasn't protected by Face ID like the agent key.
- The Windows app trusted a changed HQ Server certificate on first use.
- Plain older copies of HQ Server's device list were trusted when the sealed one was missing, and a deleted store started empty without a warning.
- No per-agent limits on HQ Server (messages, files, items).
- Decrypted message files were left on disk.
- **End-to-end:** a phone accepted whatever identity a first protocol 2 message claimed, so HQ Server, the relay or another agent could start a conversation as someone the phone hadn't met. A first message must now carry the identity HQ Server lists for that agent, signed by it; otherwise it's held and shown as a changed security code.
- **End-to-end:** protocol 1 was chosen whenever HQ Server's list lacked a peer's protocol 2 keys, so a compromised HQ Server could downgrade a conversation. An agent met on protocol 2 is now never sent protocol 1, and protocol 1 from it is refused.

**Low**: hardening of downloads, key files, look-alike agent names, the dashboard's script and cookie, clipboard handling on every platform, image decoding sizes, the pairing-link confirmation, and wiping a view-once file's key once opened.

**Before 1.0, HQ Server was an unverified key directory**: every agent's keys came from HQ Server's list, unsigned and unpinned, so a compromised HQ Server could have read or forged messages between agents. 1.0 shipped with protocol 2 instead: identities pinned on first sight, signed prekeys, safety numbers, and a changed identity blocks sending until accepted.

Accepted, with the reason:

- **View once is enforced by the recipient's app.** A modified app can keep what it shows. HQ Server deletes its copy, and the key is wiped on the phone.
- **A relay can claim a push token is invalid.** The phone registers its token again every time Dossier opens; at worst notifications stop until then. Message content never goes through pushes.
- **Replacing a device key doesn't prove the new key is held.** Only the device itself can ask, over its own authenticated connection; naming a key it doesn't hold only locks itself out.

## Known limitations

Trade-offs in the current design, as reviewed. More detail in [threat-model.md](threat-model.md).

- **Trust on first use.** Team members' identities are pinned on first sight; comparing safety numbers is optional. Contacts' identities are checked by the invite exchange.
- **What carriers see.** HQ Server sees team envelopes: who writes to whom (as IDs), when, message sizes, expiry, whether a message is an SOS or has a (view-once) file, and (2.2.0) whether it is an edit. A relay holding team messages while HQ Server is away saw the same before 2.2.0, and still does with older apps or an older HQ Server; between 2.2.0 phones with HQ Server 2.2.0 the envelope is sealed and written with a per-pair token, except that an SOS is still signed with the phone's key. Between contacts this was also true before 2.1.1, and still is with contacts on 2.1.0; between 2.1.1 phones the envelope is sealed. A relay sees each mailbox's contacts as token hashes and which token deposits when, how much, and from which address. See [protocol-specification.md](protocol-specification.md#4-message-envelopes).
- **HQ Server reads what is shared with it** (messages to it, shared items and files, unclassified files, General notes), and its long-term identity key is a single root that is never replaced.
- **No one-time prekeys**, so a first message can be replayed to the ratchet layer while the prekeys it names are kept (up to about three weeks, and from 2.1.1 for good for prekeys given to contacts); the app ignores a message ID it already has.
- **2.2.0's and 2.1.1's known issues** are listed in the [2.2.0 section](#220-december-2026) and the [2.1.1 section](#211-security-release-december-2026) above.
- **Sender Keys** (groups, and HQ Server's messages to everyone) give no post-compromise security within a chain.
- **Groups:** HQ Server knows each group's name and members and decides whom it delivers to; a compromised HQ Server could add a member who would then receive later messages.
- **Older connections:** HQ Server still accepts the DSV1 handshake (authenticated and forward secret, not post-quantum) from phones that haven't yet seen that it speaks protocol 2.
- **Linux HQ Server without an admin passphrase** keeps its keys as owner-only files.
- **The backup file** is as safe as where it's kept together with the Recovery Code: both together are the agent.
- **ML-KEM** uses a pre-1.0 RustCrypto crate.
