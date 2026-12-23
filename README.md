# Aether Client - Downloads

Windows launcher for Minecraft Java Edition. This repository holds **release downloads only** - the source is private.

## Install

1. Open the [latest release](https://github.com/TFCBadwolf/aether-client/releases/latest).
2. Download `AetherClientSetup.exe` and run it.
3. Click **Install Aether Client**.

`AetherClientSetup.exe` pulls the manifest and payload from this release, verifies the SHA-256, installs per-user to `%LOCALAPPDATA%\Aether Client`, creates Desktop / Start menu shortcuts, registers an uninstaller and refreshes the Windows shell icon cache so Start's **Recently added** entry shows the current app icon right away. No admin rights needed.

### Offline / portable

Put `AetherClientSetup.exe`, `manifest.json`, `installer-manifest.json` and `aether-client-0.1.2-win-x64.zip` in one folder and run the exe. It reads the local manifest and payload instead of the network.

## What changed in 0.1.2

- **Microsoft sign-in:** embedded the public client ID `cfee0102-1ca0-4c43-8da6-18276209cf9f` (no client secret). Live `devicecode` and `authorize` probes return HTTP 200 for the `consumers` authority with the loopback redirect.
- **Windows icon refresh:** installer, uninstaller and launcher auto-update now notify the shell (`SHChangeNotify`), rebuild the icon cache (`ie4uinit.exe -show`) and restart `StartMenuExperienceHost` / `SearchHost` so Start's cached "Recently added" icon refreshes instead of staying on the old red-circle feather logo.
- **Local profile avatars:** bundled art for all four presets — Skin (default), Cube, Sword and Custom — shown in the picker, saved account rows, header chip and profile card.

## Launcher updates

Settings -> **Launcher Update** checks `installer-manifest.json` from the latest public release, compares versions, downloads the published zip over HTTPS, verifies its size and SHA-256, stages it safely and hands off to a hidden helper that replaces `aether-client.exe`, refreshes the uninstall version, refreshes the shell icon cache and relaunches the new build. Updates are blocked while a game is running.

## Release files

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `AetherClientSetup.exe` | 6171136 | `5b1f6a30954acf7edc41e387457ea0549347af4e762d2adfacca9dae933092b3` |
| `aether-client-0.1.2-win-x64.zip` | 5954640 | `ffa1e14bff14673dbfd1d5f77dc286c5e8114aaa1227b46aea4e1de5e020b423` |
| `manifest.json` | 264 | portable manifest (relative payload path) |
| `installer-manifest.json` | 333 | hosted manifest (payload URL on this release, read by the launcher updater) |

The launcher executable inside the zip is 9774592 bytes with SHA-256 `7f72b291ec4e452cfabe9beef8eed8d73dbbba88adf389dbfada837ad642ea42`.
