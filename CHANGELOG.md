# Changelog

## iPhone 2.3.3, Android 2.3.3 (2 January 2027)

- **iPhone:** someone who is your contact and also on your HQ Server team now shows once in **Contacts** too (2.3.2 did it in Messages). Android already did both; its 2.3.3 only keeps the version the same.

## iPhone 2.3.2, Android 2.3.2 (29 December 2026)

- **One person, one chat:** someone you added directly who is also on your HQ Server team shows once, under Contacts ("Agent · on your team"), with one chat. Dossier knows it's the same person by their identity key, never by name. Earlier team messages with them are in the chat's ⋮ menu (**Earlier messages through HQ Server**), and their team chat comes back while it has anything unread.

## iPhone 2.3.1, Android 2.3.1 (29 December 2026)

Fixes for the new look:

- **Without HQ Server:** the Vault shows its title again (iPhone), and its files no longer all carry a lock mark (everything on your phone is sealed; who can open a file only matters with HQ Server).
- **Android:** your albums always show above the Photos timeline, even when they load a moment after the photos.

## iPhone 2.3.0, Android 2.3.0 (27 December 2026)

**A fresh look for Private, Vault and Photos: less to read, more to see.** Dossier keeps its own look (the typewriter font, black and white, square shapes).

- **Private:** Notes, Passwords and Codes are one row of slim tiles, each with its count. Notes are cards in two columns, with a small mark for who can read them (a lock for Classified). Passwords show a strength bar and marks for weak, reused, two-factor and visible to HQ Server, with a summary ("2 weak", "3 reused") at the top. Codes are big, with a ring that turns red in the last seconds; tap to copy. The explanation is behind ⓘ, and backup to HQ Server is a cloud icon at the top. **+** at the bottom right adds a note, password or code.
- **Vault:** files and folders in a grid (photos, videos, and documents with a PDF, XLS or DOC tag), or a list: both in the ⋮ menu. With HQ Server, **This iPhone / This phone** or **HQ Server** is in the ⋮ menu too, and the line above the files says where you are. A bar shows how much the folder's photos, videos and files take. An empty folder has three buttons to fill it.
- **Photos:** what isn't backed up yet is a count on the cloud icon at the top (tap it to back up). Your albums are a row of covers above the timeline. Three photos across (pinch to change), each day with its count. Drag the handle at the right edge to jump through the months. **Collections** are slim tiles (Favourites, Videos, Screenshots, Duplicates, Hidden, Trash), and **+** makes a new album.

## HQ Server 2.3.0 (27 December 2026)

- The Mac app's Private tab has the same tiles and cards as the phones. Nothing else changes: install it over your current version, or keep 2.2.1 (it works with the 2.3.0 apps).

## iPhone 2.2.1, Android 2.2.1 (25 December 2026)

Android 2.2.1 is on Google Play. iPhone 2.2.1 is in App Review.

- **Your photo opens Settings.** Your photo at the top left of every tab opens **Settings**, **Your code** and **Send SOS…**. SOS is only there now; Messages has no SOS or HQ Server panels.
- **Settings like Signal's:** you at the top, with a QR icon for Your code, then a page each for Account (with HQ Server), Backup & recovery, Privacy & security, Chats (read ticks), Notifications, SOS contacts, Passwords & calls, Data & storage and About. **Erase** is alone at the bottom. No more Send a test notification.
- **Your code:** your QR code, **Share link** and **Scan a code**, in one place.
- **A simpler start:** Get started, your name, then Messages with **Show my code**, **Scan their code** and **Send an invite link**. Joining a team and restoring are links on the first screen. Notifications are asked for with your first contact, and the camera before scanning (no more black screen).
- **Move and Scale** your profile photo before it's saved.
- **Day labels** in chats: Today, Yesterday, the weekday, then the date.
- **Voice messages stop at the end:** the next plays only when you tap it.
- **Android: Save to gallery** for photos, videos and GIFs in chats (not view once). The first time, Dossier says the copy in your gallery isn't sealed.
- **Messages arrive sooner** when you open Dossier or a notification comes.
- **Big files and voice messages go in 256 KB pieces**, so a 100 MB file needs a few MB of memory, not hundreds. Same format, so older apps still read them.
- **Someone who erases Dossier shows as "no longer here"** to their contacts, instead of messages waiting at one tick. If they come back with a new Dossier, you can **Replace** the old contact (shown with the new safety number; an SOS contact is asked again, never carried over).
- **With HQ Server:** if HQ Server's address at home changes, the phone finds it again on the home network (on iPhone, with Local Network allowed). A phone HQ Server still has comes back as itself with a new pairing code, without being removed first. Disconnect waits until HQ Server can be reached.
- **Fixed:** a phone HQ Server let keep its data could erase everything if it couldn't open its agent at that moment (locked). It now waits and tries again, and never erases.
- **Android: 32-bit phones too**, such as Android Go phones.

What was reviewed, and what was found and fixed, is in [security/reviews.md](security/reviews.md).

## HQ Server 2.2.1 (25 December 2026)

- **Keeps its relay link alive:** checks it, and reconnects when it goes quiet or its network addresses change.
- **Tells phones the port it really listens on.**
- **An agent it still has can come back** with a pairing code by proving it's the same agent (Dossier 2.2.1). Wrong, missing or replayed proofs are refused, and a phone removed as lost still needs its Recovery Code.
- **Keeps each agent's identity pinned:** a different one is refused.
- Says "HQ Server" in every connection message.

Install it over your current version: your data stays, and phones don't need to pair again.

## iPhone 2.2.0, Android 2.2.0 (21 December 2026)

**Voice messages, editing and search**, in chats with contacts and in team chats.

- **Voice messages:** tap the microphone to record hands-free (Delete, the timer, Stop and Send), or hold it and release to send. While holding, slide left to cancel or up to lock. Held for under a second, nothing is sent. Up to 5 minutes. Play at 1×, 1.5× or 2×. **Listen once** plays one time on their phone, then it's gone (one-to-one chats, when their app can play it).
- **Edit a message** you sent, for 15 minutes. Everyone sees the new text and "Edited"; only the latest text is kept. Offered when everyone in the chat has the new app.
- **Search all chats** from Messages, or **Find** in one chat (the chat's ⋮ menu). Classified chats are searched only after Face ID or your phone's lock, once per search.
- **Reactions notify** you now.
- **Contact cards:** the actions are icons. **FaceTime** (iPhone; hold for FaceTime Audio) and **WhatsApp** (opens the chat; on Android, hold for Video call, Voice call or Chat, for people in the phone's contacts).
- **Settings are the same on iPhone and Android:** Profile, HQ Server, Backup & recovery, Privacy & security, SOS contacts, Notifications, Passwords & calls, Storage (iPhone), Erase Dossier on this phone, About. Erase is always there; with HQ Server, it also asks HQ Server to remove the phone. No more Lock now: Dossier locks itself when you leave it.
- **Moving to a new phone:** on the new phone's start screen, **Moving from a phone connected to HQ Server**, then **I have my old phone** or **My old phone is lost, broken or was removed**. A code of the wrong kind is refused.
- **The Private tab is the same on both:** code options (4 to 8 digits, every 30 or 60 seconds, algorithm), rename codes, a "From passwords" section with logins' codes, and the password generator's options and strength. Copied passwords and codes are cleared after 60 seconds on both.
- **The chat menu is grouped:** Find, Select messages · Mute, Disappearing messages · Safety number, SOS contact · More (Delete conversation, Block, Report).
- **Team messages through the relay are sealed with a key for each pair of agents.**
- Dossier says "HQ Server" everywhere, not "HQ".

## HQ Server 2.2.0 (18 December 2026)

- **Carries edited messages and voice messages** between agents. Edits keep only the latest text, on HQ Server too.
- Says "HQ Server" throughout.

Install it over your current version: your data stays, and phones don't need to pair again.

## iPhone 2.1.2, Android 2.1.2 (December 2026)

- **Android: holding a message works as you'd expect.** It's highlighted where it is (nothing moves), the emojis float just above it, and you can tap others to select them too.
- With only a few messages, they now sit just above the message box (Android).
- The number on Dossier's icon goes once you've read everything (iPhone).
- Messages show sooner when you open Dossier from a notification.

## iPhone 2.1.1, Android 2.1.1 (December 2026): a security update

- **Restoring from a backup is safer.** Dossier starts fresh encrypted sessions with your contacts, so no encryption key is ever used twice, and your messages still reach them weeks later.
- **The relay can no longer see who writes to whom.** Between phones with 2.1.1, a message is sealed completely, from the first one; people still on 2.1.0 keep getting your messages as before.
- **iPhone: your contacts and their conversations need Face ID or your passcode**, like your notes (moved over by itself when you update).
- **If a message can't be delivered, Dossier says so**, and you can keep writing. Only the other person's own phone can say they removed you.
- **Connecting your phone to HQ Server again just works**, even if HQ Server had removed it before.
- Android clears what it held in memory when the screen goes off; invite codes are evenly random.

What was found and fixed, and what's still known, is in [security/reviews.md](security/reviews.md).

## iPhone 2.1.0, Android 2.1.0 (December 2026)

**Reply, react and more** in conversations with your contacts.

- **Reply** to a message: swipe it to the right, or press and hold (Android: select it). The message you answered shows above yours; tap it to go there. If it's deleted or disappears, the reply says "Message no longer here": nothing of it is kept.
- **React** with an emoji: 👍 ❤️ 😂 😮 😢 🙏, or any other. One each per message; the same again takes it back.
- **Delivered and read ticks**: ✓ sent, ✓✓ on their phone, filled ✓✓ read. Turn read ticks off in Settings › Read ticks: then you neither send nor see them.
- **Favourites** come first in Contacts. **Classified** contacts open only with Face ID, your fingerprint or your screen lock, and lists hide their name and messages. People you added by QR code or link show a shield: their identity was checked.
- **Mute** a contact: no notifications from them. An SOS always gets through.
- **What you've written and not sent** stays with its conversation.
- Reading further up, **new messages wait below**, counted; tap the count to go to them. Conversations open at the newest message.
- **GIFs and photos** show straight away, then sharpen or play when they've arrived. New messages show as soon as their notification comes.
- **Faster on some Android phones** (with StrongBox, such as recent Galaxy phones), and fixes from testing: the message box empties when sent, the keyboard no longer hides the newest messages, a message's menu opens beside it.

Everything new travels end-to-end encrypted, as messages do: the relay can't read replies, reactions or ticks. People still on 2.0 see replies as plain messages, and no reactions or ticks.

## iPhone 2.0.5, Android 2.0.4 (December 2026)

- Fixes a crash when a contact's message was deleted or disappeared (iPhone).
- Contact messages no longer go missing or come back ([#3](https://github.com/Nexom-Core/dossier-hq/issues/3)), and two can never share an encryption key ([#4](https://github.com/Nexom-Core/dossier-hq/issues/4)).
- Android: steadier while the phone locks during sending or receiving.

## HQ Server 2.0.4 (December 2026)

- **Agents can change their own name** (in the app: Settings › Edit agent name, from iPhone 2.0.4 and Android 2.0.3). Nobody has to approve it; it only has to be unique on your HQ Server.
- **Old names stay reserved** for the agent who had them, so nobody else can pass for them.
- The Mac version is for Apple silicon. Intel Macs stay on 2.0.0.

Install it over your current version: your data stays, and phones don't need to pair again.

## iPhone 2.0.2, Android 2.0.1 (December 2026)

- **Invite links work for 10 minutes** (QR codes still one minute), so there's time to send the link and tell them the code on a call.
- Android 2.0.1 runs on ARM phones and tablets only (no longer on x86 Chromebooks).

## iPhone 2.0.1 (December 2026)

- Photos opens straight away when you come back to it from another tab, instead of staying on "Loading photos".

## 2.0.0 (December 2026)

**Dossier works on its own.** No HQ Server is needed to start.

- Start using Dossier straight away on your phone. Notes, passwords, codes, files, photos and SOS work without a server.
- **Contacts:** add people by scanning their QR code, or with an invite link and a 6-digit code. No phone number, no username: only people you add can write to you.
- **Messages like SMS:** end-to-end encrypted and free, with photos, videos, files up to 100 MB, view-once photos, disappearing messages and delete for everyone. Messages wait for people who are offline and arrive in order.
- **Block and report** anyone you've added.
- **SOS to the contacts you choose.**
- **Backup file:** save everything to one file, opened only with your Recovery Code.
- **With HQ Server:** connect later and keep everything; choose whether your phone backs up to HQ Server.
- **HQ Server 2.0:** accepts phones that started on their own; removing a phone can let it keep its own data or erase it. Phones on 1.x keep working with HQ Server 2.0.

Update HQ Server to 2.0 too: install it over 1.x, your data stays.

## 1.1.0 (November 2026)

- **Photos:** a private photo library kept on HQ Server, sealed on the phone so HQ Server can't open it. Albums, hidden photos, duplicates, albums shared with everyone or one agent.
- HQ Server: choose which folder or drive keeps its data.

## 1.0.0 (November 2026)

First release: iPhone and Android agents paired with HQ Server on Mac, Windows or Linux. End-to-end encrypted messages, Classified notes, passwords and two-factor codes with AutoFill, a vault of files, SOS, caller ID on Android.
