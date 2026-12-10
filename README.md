# FINAL FANTASY XIII-2 Custom Mods (Powered by Poneglyph)

Original **FINAL FANTASY XIII-2 (PC)** mods created by **VenomXGaming123**, engineered to run cleanly together with **Poneglyph Mod Loader** without conflicts.

### Content Channels
* <a href="https://youtube.com" target="_blank"><img src="assets/youtube.png" alt="YouTube" width="36" align="absmiddle" /> **youtube.com/@VenomXGaming123**</a>
* <a href="https://tiktok.com" target="_blank"><img src="assets/tiktok.png" alt="TikTok" width="36" align="absmiddle" /> **tiktok.com/@venomxgaming_123**</a>

### Support & Donations
<p align="left">
  <a href="https://ko-fi.com" target="_blank">
    <img src="assets/kofi.png" alt="Support on Ko-fi" width="60" align="absmiddle" />
    &nbsp; <b>ko-fi.com/venomxgaming123</b>
  </a>
</p>

> **Requirement:** These mods require **[Poneglyph Mod Loader](https://github.com)** to load into `FINAL FANTASY XIII-2`.

---

## Featured Mods

All mods below are original creations by **VenomXGaming123**:

* **`AccessoryCapacityOverhaul`** — Expands accessory equip capacity and build freedom for deeper character customization.
* **`ChronoHUD_Reforged`** — Custom scaled, compacted, and customizable Battle HUD layout overhaul for clearer battlefield visibility.
* **`CombinedBattleRewards_v1.4`** — Reworks post-battle CP and reward payouts without wasted monster pool splits.
* **`Paradox_255_Consumables_999`** — Raises the maximum held stack capacity to **999** for Battle Items (Consumables) and Monster Materials.
* **Paradox 255 Crystarium Expansion & Difficulty Overhaul v1.1** *(Bundled `.zip` Package)*:
  * **`Paradox_255_Crystarium_Expansion`** — Expands Crystarium progression and level limits.
  * **`Paradox_255_Crystarium_Guard`** — Second protection layer preventing Crystarium step-counter memory corruption past Lv 99.
  * **`Paradox_255_Difficulty` (3 Tiers: `Hard`, `Very Hard`, and `Nightmare`)** — Rebalanced multi-tier combat challenge overhaul letting players choose between Hard, Very Hard, or Nightmare difficulty.
* **`TacticalBattleCam_v1.1`** — Elevated mid-back wide tactical chase camera for Live Battles.

---

## Recent Updates & Fixes (v1.1)

* **`ChronoHUD_Reforged`:** Multiplies container node sizes right after the game computes them for true floating and chain number scaling without compounding, replaces per-frame system calls with direct memory reads/writes for zero lag, and restricts hooks strictly to live battles to prevent field/transition hangs (keep only one `.asi` copy installed; chain gauge bar is left untouched).
* **`TacticalBattleCam_v1.1`:** Hardcoded finalized camera settings (`height 2.3`, `back 5.5`, `view 2 adds 2.3 / 3.5`, `return speed 25`) directly into the `.asi`, removed the `TEST` label, and safely falls back to `10.0` if `distance` is outside `3` to `100`.
* **`Paradox 255 Crystarium Expansion & Difficulty Overhaul v1.1`:** Clamped the Crystarium animation step counter within 97 slots across both `Paradox_255_Crystarium_Expansion.asi` and the new `Paradox_255_Crystarium_Guard.asi` to eliminate Lv 99+ crashes, enforced the strict Lv 255 role ceiling without wrap-around, and raised Strength & Magic calculation + 5-digit UI panel caps to `99,999` for Serah and Noel (Pack Monsters keep their `9,999` limit).

---

## How to Download & Install

1. Install **[Poneglyph Mod Loader](https://github.com/VenomXGaming123X/Poneglyph/releases)** first.
2. Go to the **[Releases](https://github.com)** section on the right side of this repository.
3. Download the individual mod `.zip` archives you want to use and follow the included `Read_Me.txt` inside each package.
4. Launch the game and enjoy!

---


## License & Usage Terms

* All mods listed above are original creations by **VenomXGaming123**.
* **Do NOT re-upload, redistribute, repackage, or convert any of these mods or binaries to other platforms without explicit permission.**

---

## Support the Project

A little support goes a long way! If you enjoy these mods and want to fuel future updates and new releases, you can support the project at **[ko-fi.com/venomxgaming123](https://ko-fi.com)**.
