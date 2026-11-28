# Dossier HQ

Downloads for **Dossier HQ**, the computer that keeps your Dossier data. Your phones (iPhone and Android) pair with it; nothing is kept in anyone's cloud.

More about Dossier: <https://www.nexomcore.com/dossier> · Support: <https://www.nexomcore.com/dossier/support> · Privacy: <https://www.nexomcore.com/dossier/privacy>

Get the files from the **[latest release](https://github.com/Nexom-Core/dossier-hq/releases/latest)**.

| Your HQ | File | Needs |
| --- | --- | --- |
| Mac | `Dossier-HQ-<version>.dmg` | macOS 15 or later (Apple silicon or Intel) |
| Windows | `Dossier.HQ.Setup.<version>.exe` | Windows 10 or 11, 64-bit |
| Linux (Debian, Ubuntu, Raspberry Pi OS) | `dossier-hq_<version>_amd64.deb` or `_arm64.deb` | systemd, glibc 2.28+ (Debian 10+, Ubuntu 18.10+) |
| Linux (Fedora, RHEL, openSUSE) | `dossier-hq-<version>.x86_64.rpm` or `.aarch64.rpm` | systemd, RHEL 8+ |

ARM64 covers a Raspberry Pi 4 or 5.

## Install

**Mac.** Open the `.dmg` and drag Dossier to Applications. The app is signed and notarized by Apple. Open it, follow the setup, then pair your phones: **Devices › Pair a device**.

**Windows.** Run `Dossier.HQ.Setup.<version>.exe` (it needs administrator rights) and leave **Open Dossier HQ** ticked at the end. Choose HQ's password, then pair your phones: **Devices › Pair a device**. Running a newer Setup updates HQ and keeps its data. Until the Setup is code-signed, SmartScreen may say it's from an unknown publisher: check the checksum, then click **More info › Run anyway**.

**Linux.** Install the package for your machine:

```sh
sudo apt install ./dossier-hq_1.0.0-1_arm64.deb     # Debian, Ubuntu, Raspberry Pi OS
sudo dnf install ./dossier-hq-1.0.0-1.x86_64.rpm     # Fedora, RHEL
```

It adds a `dossier` system user and starts the `dossier-hq` service. Run `sudo dossier-hq admin` to see where to open HQ's dashboard and the one-time setup code, then in the dashboard choose HQ's password and **Show a pairing code**. Installing a newer package updates HQ and keeps its data in `/var/lib/dossier`.

## Then, on each phone

Install Dossier from the App Store or Google Play, choose an agent name, and scan the code HQ shows.

## Check a download

Each release lists the files' SHA-256 checksums in `SHA256SUMS.txt`:

```sh
shasum -a 256 -c SHA256SUMS.txt --ignore-missing     # Mac, Linux
```

On Windows: `Get-FileHash .\Dossier.HQ.Setup.1.0.0.exe` and compare with the list.

## Help

Email <business@nexomcore.com>. Please never send your recovery key, passwords or messages: we don't need them.

© NexomCore, Perth, Western Australia.
