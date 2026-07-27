# nokt-releases

Update feed for **nokt**, a notch-anchored task manager for macOS.

This repository exists only so that [Sparkle](https://sparkle-project.org) has a
publicly reachable appcast and download host. It contains **no application source
code** — the app itself lives in a private repository.

Contents:

- `appcast.xml` — the Sparkle update feed (served raw over HTTPS).
- GitHub Releases — the signed `.dmg` / `.zip` build assets the appcast points at.

Updates are signed with an EdDSA (ed25519) key; the app ships the matching public
key in its `Info.plist` and refuses anything that does not verify.
