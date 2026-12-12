# Changelog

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
