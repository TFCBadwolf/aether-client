# Aether Client â€” Downloads

Windows launcher for Minecraft Java Edition. This repository holds **release downloads only** â€” the source is private.

## Install

1. Open the [latest release](https://github.com/TFCBadwolf/aether-client/releases/latest).
2. Download `AetherClientSetup.exe` and run it.
3. Click **Install Aether Client**.

`AetherClientSetup.exe` pulls the manifest and payload from this release, verifies the SHA-256, installs per-user to `%LOCALAPPDATA%\Aether Client`, creates Desktop / Start menu shortcuts and registers an uninstaller. No admin rights needed.

### Offline / portable

Put `AetherClientSetup.exe`, `manifest.json` and `aether-client-0.1.0-win-x64.zip` in one folder and run the exe. It reads the local manifest and payload instead of the network.

## Release files

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `AetherClientSetup.exe` | 6063616 | `4304d1f85a06f99d1e0c286e0eb9675b49d2f19e6f29fa227dca4a1ba6464043` |
| `aether-client-0.1.0-win-x64.zip` | 5551279 | `c033457c7f4e013f9bda0b62553aef8e15718f556d23f3d3f5d86e8b73487bae` |
| `manifest.json` | 264 | portable manifest (relative payload path) |
| `installer-manifest.json` | 333 | hosted manifest (payload URL on this release) |
