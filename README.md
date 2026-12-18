# Dossier

**Dossier** is a private messenger and vault for iPhone and Android, by NexomCore. Add people by scanning their QR code, or with a link and a 6-digit code: no phone number, no account, no ads. Messages, notes, passwords, two-factor codes, files and photos stay end-to-end encrypted on your phone.

**Dossier HQ** is the optional server for a family or a team: a Mac, Windows PC or Linux machine you own. It adds team chat and groups, a shared vault and albums, and automatic backups of every phone. This repository has HQ Server's downloads, the user docs and the **issue tracker for Dossier** (apps and HQ Server).

- Website: <https://www.nexomcore.com/dossier>
- Get the app: [App Store](https://apps.apple.com/app/id6840226737) · [Google Play](https://play.google.com/store/apps/details?id=com.nexomcore.dossier)
- Privacy policy: <https://www.nexomcore.com/dossier/privacy>

## Docs

| | |
| --- | --- |
| [Getting started](docs/getting-started.md) | Install the app and start using it, with or without HQ Server |
| [Contacts](docs/contacts.md) | Add people by QR code or invite, messages, voice messages, editing, search, calling, blocking and reporting |
| [Backups and a new phone](docs/backup-and-new-phone.md) | Recovery Code, backup files, moving phones, a lost phone |
| [HQ Server](docs/hq.md) | Install, update and pair HQ Server on Mac, Windows and Linux |
| [Troubleshooting](docs/troubleshooting.md) | Common problems and fixes |
| [Changelog](CHANGELOG.md) | What changed in each version |
| [Security](security/README.md) | How Dossier protects your data: threat model, cryptography, protocol, test vectors, reviews, verifying downloads |
| [Relay](https://github.com/Nexom-Core/dossier-relay) | The relay's source code (AGPL-3.0), and how to run your own for your HQ Server |

## Download HQ Server

Get the files from the **[latest release](https://github.com/Nexom-Core/dossier-hq/releases/latest)**. You don't need HQ Server to use Dossier.

| Your HQ Server | File | Needs |
| --- | --- | --- |
| Mac | `Dossier.HQ.<version>.dmg` | macOS 15 or later on Apple silicon (Intel Macs: [2.0.0](https://github.com/Nexom-Core/dossier-hq/releases/tag/v2.0.0)) |
| Windows | `Dossier.HQ.Setup.<version>.exe` | Windows 10 or 11, 64-bit |
| Linux (Debian, Ubuntu, Raspberry Pi OS) | `dossier-hq_<version>-1_amd64.deb` or `_arm64.deb` | systemd, glibc 2.28+ (Debian 10+, Ubuntu 18.10+) |
| Linux (Fedora, RHEL, openSUSE) | `dossier-hq-<version>-1.x86_64.rpm` or `.aarch64.rpm` | systemd, RHEL 8+ |

ARM64 covers a Raspberry Pi 4 or 5. How to install each one: [HQ Server](docs/hq.md).

## Report a problem or ask for a feature

Open an issue: **[New issue](https://github.com/Nexom-Core/dossier-hq/issues/new/choose)**. Search the [open issues](https://github.com/Nexom-Core/dossier-hq/issues) first, in case it's already there.

Say which phone (iPhone or Android, and its system version), which Dossier version (Settings › About), and which HQ Server if you use one. **Never post your Recovery Code, HQ Server's recovery key, passwords, pairing codes or links, invite codes or the contents of your messages**: issues are public, and we never need them.

**A security problem?** Don't open a public issue. See [SECURITY.md](SECURITY.md).

Other questions: <business@nexomcore.com>.

© NexomCore, Perth, Western Australia.
