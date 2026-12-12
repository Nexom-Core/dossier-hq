# Troubleshooting

Not here? [Open an issue](https://github.com/Nexom-Core/dossier-hq/issues/new/choose), or write to business@nexomcore.com. Never post your Recovery Code, recovery key, passwords, pairing or invite codes, or message contents.

### An invite says it expired

A QR code works for one minute and an invite link for 10 minutes, each for one person. Tap **New invite** and try again, with the other person ready. If the link keeps expiring, update Dossier: before iPhone 2.0.2 and Android 2.0.1, links also lasted only one minute.

### "That code doesn't match"

The 6-digit code must be the one shown on the inviter's screen right now. One wrong code closes the invite (so nobody can guess it): make a new one.

### A message shows "Waiting to send"

Their phone hasn't collected it yet, or yours has no connection. It goes by itself as soon as it can, in order. If someone removed you, the message shows as not sent. If their relay doesn't take it (they may have blocked you), Dossier says your messages aren't being delivered, and you can keep writing.

### A message stays at one tick (✓)

It's on the relay, waiting for their phone to collect it. Phones collect when Dossier is opened, so ✓✓ shows once they've opened it. A filled ✓✓ (read) never shows if either of you turned off read ticks.

### I'm not getting notifications from contacts

Check you haven't muted them (the conversation's menu shows **Unmute** if you have).

Allow notifications for Dossier in the phone's Settings. On Android, also allow Dossier to run in the background (battery settings), so it can be woken.

### My phone can't reach HQ Server

Check that HQ Server's computer is on and Dossier HQ is running. At home, the phone and HQ Server need to be on the same network; on iPhone, allow **Local Network** for Dossier in Settings. Away from home, the phone uses the relay or your VPN (such as Tailscale). Messages and SOS still reach other phones while HQ Server is offline, and HQ Server gets them when it's back.

### I scanned HQ Server's code, but my phone still says it isn't connected

This happens when HQ Server removed the phone earlier and the phone connects again with its old device key, which HQ Server no longer accepts. The camera closes as if it worked, then Settings says **"This iPhone isn't connected to HQ any more"** (or "This phone…" on Android).

1. In Dossier, open **Settings › This device** and tap **Replace device key now**.
2. Scan HQ Server's pairing code again.

Your own notes, contacts, files and photos stay on the phone throughout. From Dossier 2.1.1 the phone does this by itself.

### Photos shows only some of my photos

Dossier has access only to the photos you picked. iPhone: Settings › Apps › Dossier › Photos › Full Access. Android: Settings › Apps › Dossier › Permissions › Photos and videos › Always allow all.

### I lost my phone

See [Backups and a new phone](backup-and-new-phone.md#a-lost-or-stolen-phone).

### I lost my Recovery Code

While your phone still works, create a new one in Settings › Backup: the old one stops working. If both the phone and the code are gone, nobody can recover the data, including NexomCore.

### How do I delete my data?

iPhone: Settings › Erase This iPhone. Android: Settings › Erase. Mac HQ Server: Devices › Erase HQ. Windows or Linux HQ Server: uninstall it and delete its data folder. Deleting the app also removes its data from that phone.
