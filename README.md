# Civ V Crossplay

An unofficial Mac menu bar app for switching between original Civilization V multiplayer and an experimental Windows crossplay patch.

**[Download Civ V Crossplay 1.1.0 beta for Apple silicon (ZIP, 2.08 MB)](https://github.com/ryanmy3rs/civ-v-crossplay/releases/download/v1.1.0-beta/Civ-V-Crossplay-1.1.0-arm64-beta.zip)** · [SHA-256 checksum](https://github.com/ryanmy3rs/civ-v-crossplay/releases/download/v1.1.0-beta/Civ-V-Crossplay-1.1.0-arm64-beta.zip.sha256) · [Release notes](https://github.com/ryanmy3rs/civ-v-crossplay/releases/tag/v1.1.0-beta)

The download includes the app, Swift source, build script, offline tests and license. Use the link above to get the app. GitHub’s automatically generated source archives for this tag contain only the initial README.

## Before installing

- Requires Apple silicon, macOS 14 or later, Rosetta and the Steam edition of Civilization V (Aspyr 1.4.2, build 180925) with Brave New World.
- **Windows multiplayer remains unverified.** Switching and restoring were tested on one Mac. The app is locally signed and has no Apple notarization. macOS may block the download. Keep security protections enabled.
- The patch backs up two game files, modifies the executable and replaces its signature. No publisher approval has been established. Review the [Civ V license](https://store.steampowered.com/eula/8930_eula_0) and [Steam terms](https://store.steampowered.com/subscriber_agreement/) before use.

## Switching modes

1. Quit Civ V and its launcher. Let Steam finish any updates.
2. Unzip the download, move **Civ V Crossplay.app** to Applications and open it.
3. Click the circled V in the menu bar. If needed, use **Choose Game** to locate Steam’s copy of Civilization V.app.
4. Select **Windows Crossplay** or **Mac Multiplayer**. Wait for the checkmark, then launch the game.

Before removing the utility, quit the game and select **Mac Multiplayer** to restore the originals. Quitting the utility alone keeps the selected mode.

Adapted from [Yoshi Hemzal’s Civ5 Crossplay Fix](https://github.com/yoshi864/civ5-crossplay-fix/tree/87f745795e100d8e9e0653653c7a7a6dd5c0f20c) under the MIT license.
