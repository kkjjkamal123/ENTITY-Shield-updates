# ENTITY Shield updates

The signed update feed for [ENTITY Shield](https://github.com/kkjjkamal123/ENTITY-Shield). The app checks `manifest.json` here for new scam-pattern packs and new versions.

- `manifest.json` lists the newest app version and pack, with the SHA-256 of each file.
- `manifest.sig` is its ECDSA P-256 signature. The app holds only the public key and ignores a manifest whose signature does not match.
- New app versions download from the project's [GitHub releases](https://github.com/kkjjkamal123/ENTITY-Shield/releases) and must carry the same app signature as the installed app.

Nothing here is personal data, and the app sends nothing back: it only fetches these files.
