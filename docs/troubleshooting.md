# Troubleshooting

Not here? [Open an issue](https://github.com/Nexom-Core/dossier-hq/issues/new/choose), or write to business@nexomcore.com. Never post your Recovery Code, recovery key, passwords, pairing or invite codes, or message contents.

### An invite says it expired

A QR code works for one minute and an invite link for 10 minutes, each for one person. Tap **New invite** and try again, with the other person ready. If the link keeps expiring, update Dossier: before iPhone 2.0.2 and Android 2.0.1, links also lasted only one minute.

### The camera stays black when I scan

Dossier asks for the camera before it scans (from 2.2.1). If you said no, it says so: allow Camera for Dossier in the phone's Settings (iPhone: Settings › Apps › Dossier; Android: Settings › Apps › Dossier › Permissions), then scan again.

### "That code doesn't match"

The 6-digit code must be the one shown on the inviter's screen right now. One wrong code closes the invite (so nobody can guess it): make a new one.

### A message shows "Waiting to send"

Their phone hasn't collected it yet, or yours has no connection. It goes by itself as soon as it can, in order. If someone removed you, the message shows as not sent. If their relay doesn't take it (they may have blocked you), Dossier says your messages aren't being delivered, and you can keep writing.

### A contact shows "no longer here"

They erased Dossier on their phone, so their mailbox on the relay was closed and your messages can't reach them. You can delete the contact. If they set Dossier up again, add them again: Dossier offers to replace the old contact (see [Contacts](contacts.md#someone-whos-no-longer-here)).

### A message stays at one tick (✓)

It's on the relay, waiting for their phone to collect it. Phones collect when Dossier is opened, so ✓✓ shows once they've opened it. A filled ✓✓ (read) never shows if either of you turned off read ticks.

### Edit isn't offered on my message

You can edit a message for 15 minutes after sending it. Edit is offered only when everyone in the chat has Dossier 2.2.0 or later.

### The new phone says the code is the wrong kind

When moving to a new phone (first screen › **Restore or move from a phone**), each choice takes its own code. **I have my old phone** needs the code from the old phone (Settings › Backup & recovery › Move to a new phone). **My old phone is lost, broken or was removed** needs a pairing code from HQ Server.

### I'm not getting notifications from contacts

Check you haven't muted them (the conversation's menu shows **Unmute** if you have).

Allow notifications for Dossier in the phone's Settings. On Android, also allow Dossier to run in the background (battery settings), so it can be woken.

With HQ Server, check **Settings › Notifications** is on.

### My phone can't reach HQ Server

Check that HQ Server's computer is on and Dossier HQ is running. At home, the phone and HQ Server need to be on the same network. On iPhone, allow **Local Network** for Dossier (iPhone Settings › Privacy & Security › Local Network › Dossier): Settings › Account says if it's off. From 2.2.1, if HQ Server's address at home changes, the phone looks for it on the home network by itself, and only uses what answers with your HQ Server's key; that also needs Local Network on iPhone. Away from home, the phone uses the relay or your VPN (such as Tailscale). Messages and SOS still reach other phones while HQ Server is offline, and HQ Server gets them when it's back.

### HQ Server says it still has this agent

With HQ Server 2.2.1 and Dossier 2.2.1, a phone HQ Server still has comes back as itself when you scan a new pairing code (Settings › Account › Connect to HQ Server): you don't need to remove it first. With an older HQ Server, remove the device on HQ Server, then connect again. A phone that was removed as lost needs the Recovery Code: see [Backups and a new phone](backup-and-new-phone.md#moving-to-a-new-phone).

### I scanned HQ Server's code, but my phone still says it isn't connected

This happens when HQ Server removed the phone earlier and the phone connects again with its old device key, which HQ Server no longer accepts. The camera closes as if it worked, then Settings says **"This iPhone isn't connected to HQ Server any more"** (or "This phone…" on Android).

1. In Dossier, open **Settings › Account** and tap **Replace device key now**.
2. Scan HQ Server's pairing code again.

Your own notes, contacts, files and photos stay on the phone throughout. From Dossier 2.1.1 the phone does this by itself.

### Disconnect from HQ Server doesn't work

Disconnect needs HQ Server to be reachable, so that HQ Server stops listing the phone. Try again when it's reachable, or remove the phone on HQ Server.

### Photos shows only some of my photos

Dossier has access only to the photos you picked. iPhone: Settings › Apps › Dossier › Photos › Full Access. Android: Settings › Apps › Dossier › Permissions › Photos and videos › Always allow all.

### I lost my phone

See [Backups and a new phone](backup-and-new-phone.md#a-lost-or-stolen-phone).

### I lost my Recovery Code

While your phone still works, create a new one in Settings › Backup & recovery › Replace Recovery Code: the old one stops working. If both the phone and the code are gone, nobody can recover the data, including NexomCore.

### How do I delete my data?

Settings › **Erase Dossier on this iPhone** (Android: **on this phone**), at the bottom. With HQ Server, this also asks HQ Server to remove the phone; if it can't be reached, remove it there too. From 2.2.1 it also closes your mailbox on the relay, so your contacts see you as no longer here. Mac HQ Server: Devices › Erase HQ Server. Windows or Linux HQ Server: uninstall it and delete its data folder. Deleting the app also removes its data from that phone.
