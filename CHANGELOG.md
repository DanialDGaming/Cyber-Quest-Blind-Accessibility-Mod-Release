# Changelog

## Version 0.8.1 (First Public Release)

### Screen Reader & Speech
- Direct NVDA 2026.x speech support (using `nvdaControllerClient2026.dll`) plus automatic Tolk support for JAWS, System Access, Window-Eyes, and SuperNova, and Windows SAPI fallback.
- Automatic Unity Accessibility Plugin (UAP) activation on startup and speech cleanup with smart `F2` repeat grouping.

### Navigation, Battle, Map, and Shop Accessibility
- Safe section navigation with `Control + Up Arrow` and `Control + Down Arrow`.
- Interactive 6-section in-game Hotkey Help menu opened with `F9`.
- Full Battle hotkey suite: `1`–`6` and `Control + 1`–`6` for Crew and Enemy status/focus, `7` for Energy and pile counts, `G` / `Control + E` for quick Energy, `H` for Hand, `E` / `D` with `F7` Focus vs. Quick-Activate toggle, `F5` Battle Overview, and `L` for Finish Selection / Leave.
- Immediate drawn-card announcements with `F10` toggle between Names only (default) and Full details.
- Horizontal PC Map navigation (`Left`/`Right` across stages 0–7, `Up`/`Down` through positions 1–3) with title-first readouts and exact `"Connects to"` paths, `0`–`7` stage jumps, `Z` available node cycling, `Control + C` Credits and Sector, and auto-focusing `C`, `D`, `B`, `O` shortcuts.
- Shop item-then-Buy pairing with labeled Buy/Sold buttons, purchase confirmation with remaining credits, `Control + C` Credits check, `L` Leave, and `R` Refresh.
- Default 30 FPS performance cap with `F6` cycling (`30 -> 60 -> 120 -> Game Default`).

### Bug Fixes
- Fixed Squad Selection labels so every squad announces Unlocked, Completed, or Locked status along with its description, crew members, or unlock requirement, hiding out-of-order floating labels.
- Fixed the Flurry / simultaneous multi-kill bug that could soft-lock the Victory screen.
- Fixed the "Select a Target" focus trap and phantom discarded cards.
- Fixed a HarmonyX startup warning on `AccessibleUIGroupRoot.SelectItem`.

### Plug-and-Play Release Package
- Pre-bundled BepInEx 5.4.23.6 (x86), UnityDoorstop 4.6.0, pre-configured `BepInEx.cfg` (`HideManagerGameObject = true`), default mod config, native speech libraries, and automatic `Install_Mod.bat` / `Uninstall_Mod.bat` scripts.
