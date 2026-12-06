# VoxKara Releases

Public distribution channel for VoxKara update manifests and release assets. Application source code remains in private repositories.

## Update manifests

- `android.json` describes the latest Android APK release.
- `windows.json` describes the latest Windows Inno Setup installer.

Each manifest contains a version, download URL and SHA-256 checksum. Clients verify the checksum before offering an installation.

Release assets are published under GitHub Releases. Do not upload source code, signing keys, passwords or API tokens here.
