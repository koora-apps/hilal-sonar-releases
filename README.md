# Hilal Sonar releases

Download artifacts for **Hilal Sonar**, the offline-mesh messenger for
Al-Hilal fans. Source code lives in the private repository
[`koora-apps/hilal-sonar-mobile`](https://github.com/koora-apps/hilal-sonar-mobile).

## Current release — v0.1-alpha.1 (signed alpha)

| File | Purpose |
|------|---------|
| [`hilal-v0.1-alpha.1.apk`](https://github.com/koora-apps/hilal-sonar-releases/releases/download/v0.1-alpha.1/hilal-v0.1-alpha.1.apk) | Signed Android APK, version code 1 |
| `hilal-v0.1-alpha.1.apk.sha256` | SHA-256 checksum of the APK above |

- Package: `fans.hilal.sonar`
- Version: `0.1-alpha.1` (versionCode 1), minSdk 26, targetSdk 35
- APK SHA-256: `b74fd7822873e166398dac7c4981f1cf090c114ebf6bd160ba60718721d3ae33`
- Signing certificate SHA-256: `1788545FBCD1DD2684A109BF96842A34A2ED6B5501ED94549B8077CE1CD2F8CD`
- Built from source commit `f5e53e49`

Verify the download with `sha256sum -c hilal-v0.1-alpha.1.apk.sha256` before
installing.

### Status

This is an **alpha**, distributed to testers. Nearby Bluetooth messaging works
without internet; internet messaging uses Nostr relays, which may retain
encrypted events and metadata. Push delivery needs a Firebase configuration,
live peer-to-peer testing needs real devices, and native Apple builds are not
shipped. Planned features shown on the website — Mesh LLM, Buzz plugin and
Chant Sync — are **not included in this alpha**; they are future work. Read
the in-app About and Privacy screens before relying on it.

Installer flow: <https://hilal.fans>
