# Cyber Quest Blind Accessibility Mod

A plug-and-play screen reader accessibility mod for the Steam game [Cyber Quest](https://store.steampowered.com/app/3197540/Cyber_Quest/) by Super Punch Games.

Cyber Quest already includes a built-in accessibility foundation (Unity Accessibility Plugin), and this mod unlocks, upgrades, and fixes it for comfortable, reliable screen reader play—including direct NVDA 2026 support, JAWS and other screen readers via Tolk, horizontal map navigation, battle status hotkeys, shop item pairing, squad selection fixes, and soft-lock bug fixes.

## Download

Download the latest plug-and-play zip package from the permanent Latest Release page:

[Download Latest Release](https://github.com/DanialDGaming/Cyber-Quest-Blind-Accessibility-Mod-Release/releases/latest)

Look for the file named `CyberQuest-BlindAccessibility-v0.8.1.zip` (or newer) under **Assets**. Everything you need—including BepInEx, pre-configured settings, and screen reader libraries—is already inside the zip.

## Quick Installation (Plug and Play)

### Option 1: Automatic Installer (Recommended)

1. Download the release zip file and extract it anywhere (for example, into your Downloads folder).
2. Open the extracted folder and run `Install_Mod.bat`.
3. The installer automatically searches your Steam libraries for Cyber Quest, confirms the folder with you, and copies all required files safely.
4. Launch Cyber Quest from Steam. After a few seconds, you will hear: `"Cyber Quest Accessibility Mod Loaded."`

### Option 2: Manual Installation

1. In Steam, right-click **Cyber Quest**, select **Manage**, then select **Browse local files**.
2. Extract the contents of the zip file directly into that `Cyber Quest` folder (the same folder containing `CyberQuest.exe`).
3. Launch Cyber Quest from Steam.

## Important Tip: Disable Steam Overlay

Before playing, open Steam, right-click **Cyber Quest**, choose **Properties**, and turn off **Enable the Steam Overlay while in-game**. This prevents `Shift + Tab` from opening the Steam Overlay and interrupting screen reader navigation. You can also use `Control + Up Arrow` and `Control + Down Arrow` as a safe replacement for switching sections.

## Screen Reader Compatibility

- **NVDA (including NVDA 2026.x):** Supported directly out of the box using the updated NVDA Controller Client, respecting your own NVDA voice and speed settings.
- **JAWS, System Access, Window-Eyes, and SuperNova:** Supported automatically through the included Tolk 32-bit bridge.
- **Windows SAPI Fallback:** Automatically used if no supported screen reader is running.

## Key Features

- **In-Game Interactive Help (`F9`):** Press `F9` at any time to browse all 6 hotkey sections with the arrow keys.
- **Battle Shortcuts:** Press `1` through `3` for crew status, `4` through `6` for enemies, `Control + 1` through `6` to focus them directly, `7` for Energy and card counts, `G` or `Control + E` for quick Energy, `H` for Hand, `E` and `D` for End Turn and Draw Card, and `F5` for a full Battle Overview.
- **Horizontal PC Map Navigation:** Use `Right Arrow` and `Left Arrow` to move from Start 0 toward Boss 7, `Up` and `Down` to move through stacked positions 1 to 3, `0` through `7` to jump to stages, and `Z` to cycle available next nodes.
- **Shop & Deck Improvements:** Every shop card and Special Offer is paired right next to its own labeled Buy button, purchases announce remaining credits, and `F10` toggles drawn card readouts between card names only (default) and full details.
- **Critical Bug Fixes:** Fixes the Select a Target focus trap, phantom discarded cards, the Flurry / multi-kill Victory soft-lock, and out-of-order Squad Selection labels.
- **Performance Control:** Defaults to a smooth 30 FPS cap to reduce CPU load and fan noise; press `F6` to cycle between 30, 60, 120 FPS, and Game Default.

## Documentation

- [Installation Guide (INSTALL.txt)](INSTALL.txt)
- [Full Hotkey Reference (HOTKEYS.txt)](HOTKEYS.txt)
- [Changelog (CHANGELOG.md)](CHANGELOG.md)
- [Third-Party Licenses (LICENSES/THIRD_PARTY_NOTICES.txt)](LICENSES/THIRD_PARTY_NOTICES.txt)

## Uninstalling

Run `Uninstall_Mod.bat` inside your Cyber Quest folder (or from the extracted zip). It removes only the mod and BepInEx files and never touches your game files or saved progress.

## Troubleshooting

- **No speech on launch:** Wait 3 to 5 seconds after the game opens and press `F1` to test mod speech. Make sure `winhttp.dll` and the `BepInEx` folder are in the same folder as `CyberQuest.exe`.
- **Windows permission message during install:** Right-click `Install_Mod.bat` and choose **Run as administrator**.
- **Reporting issues:** Open an issue on this repository and attach `BepInEx\LogOutput.log` from your Cyber Quest folder if available.
