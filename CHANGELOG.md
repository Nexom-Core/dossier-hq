# Changelog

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
