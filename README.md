# Check Down releases

This repository holds **only finished releases** of the Check Down desktop app:
the installers and a signed list of them. The source code is kept elsewhere.

Releases are added automatically by Check Down's release build. Please don't
add files by hand.

## For people using Check Down

You don't need to download anything here. Your company's Check Down server
fetches new versions from this page by itself, and the desktop app offers
**⬆ Update to …** in its side menu when one is ready.

To install the app for the first time, ask your administrator for the
installer, or download it from the newest release on this page:

- **Windows**: `Check.Down.Setup.<version>.exe`
- **Mac with Apple silicon (M1 and later)**: `Check.Down-<version>-arm64.dmg`
- **Mac with Intel**: `Check.Down-<version>.dmg`

## How updates are checked

Each release includes `checkdown-update.json`, which lists every installer with
its size and SHA-256 checksum, and `checkdown-update.json.sig`, an Ed25519
signature over that list made with the Check Down release key. The app and the
company servers check the signature, the checksums, and that the version is
newer than the one already installed. Anything that fails a check is refused,
so a file changed here, or on the way, can't be installed.
