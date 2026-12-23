# Aether Client - Downloads

Windows launcher for Minecraft Java Edition. This repository holds **release downloads only** - the source is private.

## Install

1. Open the [latest release](https://github.com/TFCBadwolf/aether-client/releases/latest).
2. Download `AetherClientSetup.exe` and run it.
3. Click **Install Aether Client**.

`AetherClientSetup.exe` pulls the manifest and payload from this release, verifies the SHA-256, installs per-user to `%LOCALAPPDATA%\Aether Client`, creates Desktop / Start menu shortcuts and registers an uninstaller. No admin rights needed.

### Offline / portable

Put `AetherClientSetup.exe`, `manifest.json`, `installer-manifest.json` and `aether-client-0.1.1-win-x64.zip` in one folder and run the exe. It reads the local manifest and payload instead of the network.

## Launcher updates

Settings -> **Launcher Update** checks `installer-manifest.json` from the latest public release, compares versions, downloads the published zip over HTTPS, verifies its size and SHA-256, stages it safely and hands off to a hidden helper that replaces `aether-client.exe`, refreshes the uninstall version and relaunches the new build. Updates are blocked while a game is running.

## Release files

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `AetherClientSetup.exe` | 6169600 | `1c678c6dff98fdfde0db122826778e6cf8c2cbabc264a3cdbcc290499d176835` |
| `aether-client-0.1.1-win-x64.zip` | 5675401 | `5fd1e282c3389983317a75a4dd4b27171517cbe7f36895e75abd09faf000e12f` |
| `manifest.json` | 264 | portable manifest (relative payload path) |
| `installer-manifest.json` | 333 | hosted manifest (payload URL on this release, read by the launcher updater) |

The launcher executable inside the zip is 9,496,064 bytes with SHA-256 `9fd515ecdf58f990920a6e12c479ab3d9289d14b3ebe9f3fe32bfe7e4f7010b4`.
