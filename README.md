### What's Included in This Release
- **AccessoryCapacityOverhaul**
- **ChronoHUD_Reforged** *(Updated)*
- **CombinedBattleRewards_v1.4**
- **Paradox_255_Consumables_999**
- **Paradox 255 Crystarium Expansion & Difficulty Overhaul v1.1** *(Single `.zip` Archive)*
  - `Paradox_255_Crystarium_Expansion`
  - `Paradox_255_Crystarium_Guard` *(New safety layer)*
  - `Paradox_255_Difficulty` — Includes all 3 difficulty tiers: **Hard**, **Very Hard**, and **Nightmare**
- **TacticalBattleCam_v1.1** *(Updated)*

---

### Changelog & Fixes (v1.1)

#### ChronoHUD_Reforged
* **True Floating & Chain Scaling:** Multiplies container node sizes right after the game computes them so floating damage, heal, and chain numbers truly scale without compounding.
* **Zero Lag & Stability:** Replaced per-frame system calls with direct memory reads/writes and restricted hooks strictly to live battles to prevent field/transition hangs.
* **Known Limitation:** Chain gauge bar resizing is left untouched to prevent freezes (keep only one `.asi` copy installed).

#### TacticalBattleCam_v1.1
* **Built-In Finalized Defaults:** Hardcoded finalized camera settings (`height 2.3`, `back 5.5`, `view 2 adds 2.3 / 3.5`, `return speed 25`) directly into the `.asi` and removed the `TEST` label.
* **Safe Range Handling:** Out-of-range `distance` values safely fall back to `10.0` (valid range: `3` to `100`).

#### Paradox 255 Crystarium Expansion & Difficulty Overhaul v1.1
* **Lv 99+ Crystarium Crash Fix:** Clamped the animation step counter within the game's 97-slot limit across both `Paradox_255_Crystarium_Expansion.asi` and the new `Paradox_255_Crystarium_Guard.asi` layer, preventing heap corruption crashes when leveling past Lv 99.
* **Strict Lv 255 Cap:** Enforced the 255 role level ceiling so levels stop cleanly without wrapping back to low numbers.
* **99,999 Strength & Magic Cap:** Raised both the stat calculation cap and 4-digit Crystarium UI panel limit to `99,999` (5 digits) for Serah and Noel (Pack Monsters intentionally keep their `9,999` cap).
* **Known Cosmetic Note:** Fast queued level-ups may briefly narrow the `<Role> Bonus` label without affecting stats or stability.

---

### Installation
1. Install **[Poneglyph Mod Loader](https://github.com)** first.
2. Download the `.zip` archive(s) attached under **Assets** below.
3. Extract the files following the `Read_Me.txt` instructions included in each package.
4. Launch the game and enjoy!

### Watch in Action & Support
- **YouTube Showcase & Livestreams:** https://youtube.com
- **TikTok Clips:** https://tiktok.com
- **Support on Ko-fi:** https://ko-fi.com
