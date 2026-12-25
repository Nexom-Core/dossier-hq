# Security

If you find a security problem in Dossier (the iPhone or Android app, HQ Server, or NexomCore's relay), please tell us privately, not in a public issue:

- Email **business@nexomcore.com** with "Security" in the subject.
- Or use GitHub's **[Report a vulnerability](https://github.com/Nexom-Core/dossier-hq/security/advisories/new)** for this repository.

How Dossier is designed, what it protects against, its protocol and test vectors, past reviews and how to check downloads are in **[security/](security/README.md)**.

## What's in scope

- **Dossier for iPhone and Android**: current versions from the App Store and Google Play.
- **HQ Server** on Mac, Windows and Linux: current versions from this repository's [releases](https://github.com/Nexom-Core/dossier-hq/releases), including its web dashboard on Linux.
- **NexomCore's relay**: the relay the apps use unless you set your own (contacts' mailboxes and files, invites, connections to HQ Server, push notifications, GIF search).
- **The design**: the protocol and cryptography described in [security/](security/README.md). A flaw in the design counts even if no app gets it wrong yet.

Especially interesting: reading or changing someone's messages (including by editing a message that isn't yours), files, voice messages, notes or passwords; sending as someone else; learning more than the documents say the relay or HQ Server can see (for example, which agent wrote a sealed team message); getting around Face ID or the screen lock, view once or listen once, expiry, deleting, blocking or classified contacts (including in search); pairing again with HQ Server as another agent, or closing someone else's mailbox; and anything that lets one person affect another's phone, HQ Server or mailbox.

## Out of scope

- Social engineering, phishing, or tricking someone into giving away a Recovery Code, an invite code or their phone.
- Denial of service by volume against the relay or anyone's HQ Server (flooding, load tests). Please don't run them against NexomCore's relay. A single request, or a handful, that takes something down **is** in scope.
- Issues that need a device that is already compromised: jailbroken or rooted, with malware, or unlocked in an attacker's hands.
- Limitations the documents already describe as accepted (see [security/reviews.md](security/reviews.md) and [security/threat-model.md](security/threat-model.md)), unless you show they're worse than described.
- A relay or HQ Server you run yourself and how you configured it, unless the problem is in Dossier's code.
- Missing best-practice headers or settings with no demonstrated impact, and reports from automated scanners alone.

## What to include

- What the problem is, and what someone could do with it.
- Which app or HQ Server versions (Settings › About on a phone), and which phone or operating system.
- Steps to reproduce, or a proof of concept.
- Whether you've told anyone else.

Please don't send real Recovery Codes, recovery keys, passwords or message contents: test with throwaway data.

## What you can expect

We're a small team. We aim to:

- **acknowledge your report within 3 working days**;
- **give you our assessment and a plan within 14 days**: whether we can reproduce it, how serious we think it is, and when we expect a fix;
- keep you updated until it's fixed, and tell you before we publish anything about it.

When a fix is out we publish what was affected and what to do, as an issue or advisory here and in [security/reviews.md](security/reviews.md). **We'll credit you** in the release notes and in security/reviews.md, by the name or handle you choose, unless you'd rather not be named.

## Safe harbour

If you research in good faith and follow this policy, we won't take legal action against you or ask anyone else to, and we'll treat your research as authorised. Good faith means:

- use only phones, contacts and HQ Servers that are your own or that you have permission to test, with throwaway data;
- never access, keep or share other people's data; if you come across some by accident, stop, delete it and tell us;
- don't disrupt NexomCore's relay or anyone else's use of Dossier (no volume attacks, no spam through mailboxes or reports);
- give us reasonable time to fix a problem before you publish it, and don't use it beyond what's needed to show it.

If you're unsure whether something is allowed, ask us first.

## Privacy

How Dossier handles data is described in the [privacy policy](https://www.nexomcore.com/dossier/privacy).
