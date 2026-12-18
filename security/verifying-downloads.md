# Verifying downloads

How to check that the Dossier you installed is the one NexomCore published. This describes what is actually published today (checked on 18 December 2026 against [HQ Server 2.2.0](https://github.com/Nexom-Core/dossier-hq/releases/tag/v2.2.0), published that day), including what isn't signed yet.

## The apps: App Store and Google Play only

| App | Where it comes from | How it's checked |
| --- | --- | --- |
| Dossier for iPhone | The [App Store](https://apps.apple.com/app/id6840226737) only | Apple signs every App Store app and the iPhone refuses anything else; there's nothing to check by hand. |
| Dossier for Android | [Google Play](https://play.google.com/store/apps/details?id=com.nexomcore.dossier) only | Google Play delivers it signed, and Android refuses an update not signed with the same key. The package name is `com.nexomcore.dossier`. |

NexomCore doesn't publish the phone apps anywhere else. An APK or IPA offered on another site, or sent to you, isn't from us: don't install it. Use the store links above or on [nexomcore.com/dossier](https://www.nexomcore.com/dossier).

## HQ Server: GitHub releases

HQ Server is published only on this repository's [releases page](https://github.com/Nexom-Core/dossier-hq/releases). Each release has:

| File | For | Signed? |
| --- | --- | --- |
| `Dossier.HQ.<version>.dmg` | Mac (Apple silicon) | The app inside is signed with a **Developer ID Application** certificate of NexomCore's Apple developer team (Team ID **`T2439Q6GM6`**) and **notarized** by Apple; the notarization ticket is stapled to the app and to the disk image. From 2.2.0 the disk image itself is signed with the same certificate too. |
| `Dossier.HQ.Setup.<version>.exe` | Windows 10 or 11 | **Not code-signed yet.** Windows SmartScreen may say it's from an unknown publisher. Check it against `SHA256SUMS.txt`. |
| `dossier-hq_<version>-1_amd64.deb`, `_arm64.deb` | Debian, Ubuntu, Raspberry Pi OS | **Not signed** (no GPG signature). Check it against `SHA256SUMS.txt`. |
| `dossier-hq-<version>-1.x86_64.rpm`, `.aarch64.rpm` | Fedora, RHEL, openSUSE | **Not signed** (no GPG signature; the package carries only its own SHA-1 and SHA-256 digests). Check it against `SHA256SUMS.txt`. |

For 2.2.0 these are `Dossier.HQ.2.2.0.dmg`, `Dossier.HQ.Setup.2.2.0.exe`, `dossier-hq_2.2.0-1_amd64.deb`, `dossier-hq_2.2.0-1_arm64.deb`, `dossier-hq-2.2.0-1.x86_64.rpm`, `dossier-hq-2.2.0-1.aarch64.rpm` and `SHA256SUMS.txt`. On 18 December 2026 every file matched its line in `SHA256SUMS.txt` and the SHA-256 GitHub shows for it; the Windows installer had no Authenticode signature, the `.deb` files no signature member and the `.rpm` files no signature in their signature header.
| `SHA256SUMS.txt` | Everything above | The SHA-256 of each file. |

### Every file: SHA256SUMS.txt

Download `SHA256SUMS.txt` from the same release, put it in the folder with what you downloaded, and run:

```sh
# macOS
shasum -a 256 --ignore-missing -c SHA256SUMS.txt

# Linux
sha256sum --ignore-missing -c SHA256SUMS.txt
```

```powershell
# Windows (PowerShell): compare the output with the line for this file in SHA256SUMS.txt
Get-FileHash .\Dossier.HQ.Setup.2.2.0.exe -Algorithm SHA256
```

Each file you have should say `OK` (on Windows, the hash should match, ignoring case). GitHub also shows each file's SHA-256 next to it on the release page.

**What this does and doesn't prove.** A matching hash shows the file is exactly what was uploaded to the release: it catches a damaged download or a copy from somewhere else. `SHA256SUMS.txt` isn't signed, and it comes from the same place as the files, so it can't protect you if the release itself were tampered with. For the Mac, Apple's signature and notarization below are the stronger check.

### Mac: signature and notarization

Open the disk image, then check the app on it (or after copying it to Applications):

```sh
codesign -dv --verbose=2 /Applications/Dossier.app
codesign --verify --deep --strict --verbose=2 /Applications/Dossier.app
spctl -a -vv /Applications/Dossier.app
xcrun stapler validate /Applications/Dossier.app
xcrun stapler validate Dossier.HQ.2.2.0.dmg
codesign -dv --verbose=2 Dossier.HQ.2.2.0.dmg
spctl -a -vv -t open --context context:primary-signature Dossier.HQ.2.2.0.dmg
```

What to expect:

- `codesign -dv` shows **`TeamIdentifier=T2439Q6GM6`**: NexomCore's Apple developer team. This is the check that matters: a Team ID is unique and never changes, while the certificate's name is the team's legal name and could be imitated. It also shows `Authority=Developer ID Application: … (T2439Q6GM6)`, then `Authority=Developer ID Certification Authority` and `Authority=Apple Root CA`; `Notarization Ticket=stapled`; `flags=0x10000(runtime)` (the hardened runtime); and `Format=app bundle with Mach-O thin (arm64)`.
- `codesign --verify` says `valid on disk` and `satisfies its Designated Requirement`.
- `spctl -a -vv` says `accepted` and `source=Notarized Developer ID`.
- `xcrun stapler validate` says `The validate action worked!` for both the app and the disk image.
- For the disk image (2.2.0 and later), `codesign -dv` shows `Format=disk image`, the same three `Authority` lines, `TeamIdentifier=T2439Q6GM6` and `Notarization Ticket=stapled`; `spctl … -t open` says `accepted` and `source=Notarized Developer ID`.

These are what HQ Server 2.2.0 showed on 18 December 2026 (its app reports version 2.2.0, `arm64` only). Earlier disk images (2.0.4's, for one) carry the stapled notarization ticket but no code signature of their own, so `codesign -dv` on them says they aren't signed: check the app inside. If any check fails, the Team ID isn't `T2439Q6GM6`, or the Authority isn't a Developer ID Application certificate, don't run it, and tell us (see [SECURITY.md](../SECURITY.md)).

From 2.0.4, HQ Server for Mac runs on Apple silicon only; for an Intel Mac the last version is [2.0.0](https://github.com/Nexom-Core/dossier-hq/releases/tag/v2.0.0). HQ Server 1.0.0 had no Mac download.

### Windows

The installer isn't code-signed yet, so Windows can't tell you who made it. Check its SHA-256 against `SHA256SUMS.txt` (above) before running it; then SmartScreen's **More info › Run anyway** starts it.

### Linux

The `.deb` and `.rpm` packages aren't signed, and there's no package repository: install the file you checked against `SHA256SUMS.txt`. Because they aren't signed, `apt` and `dnf` can't check them for you, and updates are installed the same way, by downloading and checking the new release.

## Rebuilding

The source code isn't public, so you can't rebuild a release and compare it. The protocol is documented so that what the apps send can be checked independently: see [protocol-specification.md](protocol-specification.md) and [test-vectors.md](test-vectors.md).
