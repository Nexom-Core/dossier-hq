# Dossier HQ Server

HQ Server is the optional server for a family or a team. It keeps team messages and groups, the shared vault and albums, and sealed backups of every phone that has Backup to HQ Server on. Pick a computer that stays on.

Download from the **[latest release](https://github.com/Nexom-Core/dossier-hq/releases/latest)** and check it against `SHA256SUMS.txt` (below).

## Mac (macOS 15 or later)

Open `Dossier.HQ.<version>.dmg` and drag Dossier to Applications. The app is signed with Developer ID and notarized by Apple. Open it and follow the setup.

## Windows (10 or 11, 64-bit)

Run `Dossier.HQ.Setup.<version>.exe` (it needs administrator rights) and leave **Open Dossier HQ** ticked at the end. Choose HQ Server's password. The Setup asks where HQ Server keeps its data: `C:\ProgramData\Dossier HQ`, or a folder on another drive (NTFS).

Until the Setup is code-signed, SmartScreen may say it's from an unknown publisher: check the checksum, then click **More info › Run anyway**.

## Linux (systemd, glibc 2.28+)

```sh
sudo apt install ./dossier-hq_2.2.1-1_arm64.deb     # Debian, Ubuntu, Raspberry Pi OS (or _amd64)
sudo dnf install ./dossier-hq-2.2.1-1.x86_64.rpm     # Fedora, RHEL, openSUSE (or .aarch64)
```

It adds a `dossier` system user and starts the `dossier-hq` service. Run `sudo dossier-hq admin` to see where to open HQ Server's dashboard and the one-time setup code, then choose HQ Server's password in the dashboard.

## Pair a phone

1. On HQ Server, show a pairing code: **Devices › Pair a device** (Mac, Windows), or the dashboard › **Devices & HQ › Pair a device › Show a pairing code** (Linux). It works once, for 10 minutes.
2. On the phone: **Join a team (HQ Server)** on the first screen, or **Settings › Account › Connect to HQ Server** for a phone already using Dossier. Scan the code.

Not near HQ Server? Send the phone HQ Server's pairing link through an app you trust that's end-to-end encrypted, and tap **Paste pairing link** instead of scanning.

To check you're talking to your own HQ Server, compare the **HQ Server fingerprint** in the phone's Settings › Account with the one HQ Server shows.

**A phone HQ Server already has** (HQ Server still lists it, or it left with its data in the last 30 days: it disconnected, or HQ Server removed it and let it keep its data): scan a new pairing code on it. With HQ Server 2.2.1 and Dossier 2.2.1, the phone proves it's the same agent and comes back as itself, with its name and backup: no need to remove it on HQ Server first. A phone removed as lost still needs **My old phone is lost, broken or was removed** with the Recovery Code (see [Backups and a new phone](backup-and-new-phone.md#moving-to-a-new-phone)).

**Disconnect** (Settings › Account) needs HQ Server to be reachable, so HQ Server isn't left listing the phone. If it can't be reached, try again later, or remove the phone on HQ Server.

**At home**, if HQ Server's address on your network changes, phones on 2.2.1 look for it on the home network and check it's really your HQ Server before using it. On iPhone this needs **Local Network** allowed for Dossier.

## Keep HQ Server's recovery key safe

The setup shows HQ Server's recovery key once. Keep it offline: with it, HQ Server can be restored on another computer.

## Update

Install the newer version over the old one: the `.dmg`, the Setup or the package. HQ Server keeps its data. Phones on an older Dossier keep working with a newer HQ Server.

## Move HQ Server's data to another drive

- **Mac:** Settings › HQ Server's data › Move…
- **Windows:** in the Dossier HQ app, Settings › HQ Server's data › Move…
- **Linux:** mount the drive at boot, then `sudo dossier-hq move /mnt/data`

HQ Server copies and checks everything before removing the old copy. Phones carry on: nothing to pair again.

## Check a download

```sh
shasum -a 256 -c SHA256SUMS.txt --ignore-missing     # Mac, Linux
```

On Windows: `Get-FileHash .\Dossier.HQ.Setup.2.2.1.exe` and compare with the list.
