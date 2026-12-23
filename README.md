# Aether Client - Downloads

Windows launcher for Minecraft Java Edition. This repository holds **release downloads only** - the source is private.

## Install

1. Open the [latest release](https://github.com/TFCBadwolf/aether-client/releases/latest).
2. Download `AetherClientSetup.exe` and run it.
3. Click **Install Aether Client**.

`AetherClientSetup.exe` pulls the manifest and payload from this release, verifies the SHA-256, installs per-user to `%LOCALAPPDATA%\Aether Client`, creates Desktop / Start menu shortcuts and registers an uninstaller. No admin rights needed.

### Offline / portable

Put `AetherClientSetup.exe`, `manifest.json`, `installer-manifest.json` and `aether-client-0.1.0-win-x64.zip` in one folder and run the exe. It reads the local manifest and payload instead of the network.

## Launcher updates

Settings -> **Launcher Update** checks `installer-manifest.json` from the latest public release, compares versions, downloads the published zip over HTTPS, verifies its size and SHA-256, stages it safely and hands off to a hidden helper that replaces `aether-client.exe`, refreshes the uninstall version and relaunches the new build. Updates are blocked while a game is running.

## Release files

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `AetherClientSetup.exe` | 6063616 | `f7fc8ef442ce617dafb7e0205ea85193407557fa796af3bbe834d6841f6dbc4d` |
| `aether-client-0.1.0-win-x64.zip` | 5601080 | `bda56a0192c1ceac903ce18462a75fcd3dd8886d61df74c811f81896c8952660` |
| `manifest.json` | 264 | portable manifest (relative payload path) |
| `installer-manifest.json` | 333 | hosted manifest (payload URL on this release, read by the launcher updater) |