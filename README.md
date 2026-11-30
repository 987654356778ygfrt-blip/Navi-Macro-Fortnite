# Navi Macros Releases

Official public release feed for Navi Macros, the lightweight Windows keyboard-and-mouse macro app.

Release assets are published as GitHub Releases. The application checks the signed `manifest.json` asset from the latest release and verifies its Ed25519 signature and SHA-256 digest before downloading an update.

**Never upload the release signing private key.** Only the public verification key is embedded in the application.
