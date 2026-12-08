================================================================================
   PARADOX 255 CRYSTARIUM EXPANSION & DIFFICULTY OVERHAUL
   An Exclusive Poneglyph Mod Loader Creation for FINAL FANTASY XIII-2
================================================================================

  +--------------------------------------------------------------------------+
  |  CREATOR & COMMUNITY LINKS                                               |
  |                                                                          |
  |  Watch Showcases, Guides & Updates on YouTube:                           |
  |     https://www.youtube.com/@VenomXGaming123                             |
  |                                                                          |
  |  Download Poneglyph Mod Loader (REQUIRED):                               |
  |     https://github.com/VenomXGaming123X/Poneglyph                        |
  |                                                                          |
  |  Support the Creator:                                                    |
  |     A little support goes a long way! If you'd like to help us keep      |
  |     creating, you can do so at https://ko-fi.com/venomxgaming123         |
  +--------------------------------------------------------------------------+

  Version     : 1.1 (Crystarium crash fix + Strength/Magic ceiling 99,999)
  Target game : FINAL FANTASY XIII-2 (PC)
  Made by     : VenomXGaming123
  Needs       : Poneglyph Mod Loader (this mod does not work without it)


================================================================================
   QUICK START (THE 30-SECOND VERSION)
================================================================================

  1. Install Poneglyph (link above) and point it at your FINAL FANTASY XIII-2 folder.
  2. Install the file in folder  1_Core_Mod_(Required)  .
  3. Install ONE file from folder  2_Difficulty_Tier_(Choose_ONE)  (Hard, Very Hard or Nightmare).
  4. Install the file in folder  3_Crystarium_Guard_(Required)  (the second crash-protection layer).
  5. Start the game. A "DIFFICULTY MODE" badge appears in the TOP-RIGHT corner for a few seconds.
  6. Enjoy. Keep a backup of your save the first time, just to be safe.

  The mod is made of THREE parts:
     - the CORE MOD (Crystarium expansion, Lv 255, doubled gains, shared abilities, unified Pack HP)
     - ONE DIFFICULTY TIER (how tough the enemies are)
     - the CRYSTARIUM GUARD (second crash-protection layer, see section 8)
  Never install more than one difficulty tier at the same time.


================================================================================
   THE STORY & DEEP DIVE OF EVERY FEATURE
================================================================================

  Everything below runs exclusively through Poneglyph's native runtime engine.
  Nothing on your game disk is rewritten: the mod works while the game is running,
  and Poneglyph can switch it off at any time.


--------------------------------------------------------------------------------
 1. LEVEL 255 CEILINGS (SERAH, NOEL & PACK MONSTERS)
--------------------------------------------------------------------------------
  WHY    The original game stops Serah and Noel at Lv 99 in every role, long before the
         story's toughest fights. Players asked for more room to grow.
  WHAT   Serah's and Noel's roles now go all the way up to Lv 255. Pack Monsters keep
         their Lv 255 ceiling as well.
  WHEN   As soon as you finish a role at Lv 99, the Crystarium simply keeps going.
  WHERE  The Crystarium screen and the character screen ("COM Lv 255", "RAV Lv 255"...).
  HOW    The original game stores each role level in ONE byte of memory, which can only
         hold the numbers 0 to 255. That is exactly why 255 is the highest level that
         can be shown and saved safely, with no wrap-around to "Lv 00". Pack Monsters
         have always lived under the same rule. Poneglyph's runtime engine unlocks
         Serah's and Noel's roles right up to that limit, and stops cleanly there.


--------------------------------------------------------------------------------
 2. EXPANDED CRYSTARIUM (LEVELS 100 TO 255 ACROSS ALL ROLES)
--------------------------------------------------------------------------------
  WHY    Reaching Lv 99 should not be the end of the road. Late-game and post-game
         progression should stay rewarding.
  WHAT   156 new levels (Lv 100 to Lv 255) in each of the six roles: Commando, Ravager,
         Sentinel, Saboteur, Synergist and Medic, for both Serah and Noel.
  WHEN   Right after Lv 99 of a role. Every new level is one more Crystarium node.
  WHERE  The Crystarium screen, exactly like the nodes you already know.
  HOW    The new nodes follow the game's own Crystarium pattern for each role (for
         example Commando favours Strength, Ravager favours Magic). The CP cost of each
         node follows the game's authentic cost growth curve and stops at 100,000 CP per
         node, so progress always feels earned. HP, Strength and Magic all stop at
         99,999 for Serah and Noel (Strength / Magic show as 5-digit numbers, see section 7).


--------------------------------------------------------------------------------
 3. DOUBLED GAINS AFTER LEVEL 99 (2x GROWTH)
--------------------------------------------------------------------------------
  WHY    Pushing toward Lv 255 should feel impactful against endgame threats.
  WHAT   From Lv 100 onward every level-up gives DOUBLE the normal stat gain.
         - Serah and Noel: HP, Strength and Magic gains are doubled.
         - Pack Monsters: Strength and Magic gains are doubled.
         Nothing changes at Lv 99 or below.
  WHEN   Only after Lv 99, on every single level-up.
  WHERE  Serah's and Noel's Stats Screen shows the doubled gains. Pack Monsters feel
         the stronger Strength and Magic when you fight.
  HOW    It is a flat multiplier on each level-up's gain, never on the whole total:
         New Total = Current Total + (Base Gain x 2).
         Example: a node that would give +18 HP and +10 Strength gives +36 HP and +20
         Strength instead.


--------------------------------------------------------------------------------
 4. LIVE BATTLE UNIFIED PACK MONSTER HP POOL (PARADIGM SHIFT STABLE)
--------------------------------------------------------------------------------
  WHY    With three Pack Monsters in the Paradigm slots, switching roles mid-battle used
         to hand you a different HP number each time.
  WHAT   All three Paradigm Pack monsters share ONE combined HP pool in combat.
         Example: 6,209 + 6,759 + 2,541 = 15,509 HP, shared by all three.
  WHEN   From the start of every battle, and after every Paradigm Shift.
  WHERE  The battle HP gauge of your Pack Monsters.
  HOW    Poneglyph's runtime engine hands the combined total to the battle every time
         the game builds or rebuilds a monster member, so the pool stays complete and
         consistent through every Paradigm Shift. No more HP mismatches when you switch
         roles.


--------------------------------------------------------------------------------
 5. THREE CUSTOM DIFFICULTY TIERS + TOP-RIGHT DIFFICULTY BADGE
--------------------------------------------------------------------------------
  WHY    Stronger heroes need stronger enemies. Pick the challenge you want.
  WHAT   Three tier files. Install ONE.

            TIER         ENEMY HP   STRENGTH / MAGIC   STAGGER POINT   CHAIN RESISTANCE   ENEMY ATB SPEED
            Hard         x20        x2.00              x2.00           x2.00              +10%
            Very Hard    x35        x2.70              x2.70           x2.70              +15%
            Nightmare    x55        x4.00              x4.00           x4.00              +20%

         Safety limits: enemy HP never goes above 99,999,999; stagger point stops at 999;
         chain resistance stops at 99 (enemies that are immune to chaining stay immune,
         and a resistance of 0 stays 0); Strength and Magic stop at 65,535.
  WHEN   The tier is active from the moment the game starts, for every enemy and boss.
  WHERE  Every battle. At game start, a small "DIFFICULTY MODE: <tier> - ACTIVE" badge
         appears in the TOP-RIGHT corner of the screen for a few seconds, so you always
         know which tier is running. The badge then fades away.
  HOW    The tier scales each enemy's stats as the game loads it, and speeds up how fast
         enemies fill their ATB bar. Serah and Noel keep their own normal ATB speed.
         Switching tiers is as easy as turning one file off and another on in Poneglyph.

         Tip: pick a tier that matches how far you pushed your Crystarium.


--------------------------------------------------------------------------------
 6. SHARED ROLE ABILITIES FOR SERAH AND NOEL (BONUS)
--------------------------------------------------------------------------------
  WHAT   Serah and Noel can learn each other's role abilities (in the same role), so any
         ability one of them has and the other normally lacks becomes learnable.
  WHEN   After Lv 99 of a role.
  WHERE  The first new Crystarium nodes after Lv 99 of that role are the extra abilities
         (one node per ability, paid with CP like any other node).
  HOW    You simply buy the nodes. The abilities are then available in live battle.
         The stats those nodes would have given are moved to the next nodes of the same
         role, so your totals do not change.


--------------------------------------------------------------------------------
 7. STRENGTH / MAGIC CEILING OF 99,999 (SERAH & NOEL)
--------------------------------------------------------------------------------
  WHY    The original game stops Strength and Magic at 9,999 and only has room for four
         digits on the Crystarium stat panel. With 255 levels that is far too low.
  WHAT   Serah's and Noel's Strength and Magic can now reach 99,999 (the same ceiling as HP)
         and the Crystarium stat panel shows them as 5-digit numbers.
  WHEN   From the first level-up after Lv 99 of any role. Stats you already earned are kept.
  WHERE  Crystarium screen (stat panel on the right). Pack Monsters are NOT changed
         (their Strength / Magic stay limited to 9,999).
  HOW    Two limits had to move: the game's own stat calculation (it cut Strength and
         Magic at 9,999) and the number field of the stat panel (it only had four digits,
         so it could never display more). Both are changed safely at run time.


--------------------------------------------------------------------------------
 8. CRYSTARIUM CRASH PROTECTION (TWO LAYERS)
--------------------------------------------------------------------------------
  WHY    Levelling roles far above Lv 99 in one Crystarium visit could crash the game.
  WHAT   Two independent protection layers: one is built into the core mod, the other is
         the small "Crystarium Guard" file. If one is missing the other still protects you.
         Both layers are installed on purpose; the second one writes a short log file
         (Paradox_255_Crystarium_Guard.asi.log) that lists only real events.
  WHEN   Always, while the Crystarium screen is open.
  WHERE  Crystarium screen.
  HOW    See "WHAT WENT WRONG" below for the full explanation.


================================================================================
   WHAT WENT WRONG & HOW IT WAS FIXED (VERSION 1.1 CHANGE LOG)
================================================================================

  Why this section exists: when a mod breaks something, players deserve to know what
  happened and why. This is the honest account of version 1.1.

  PROBLEM 1 - THE GAME CRASHED IN THE CRYSTARIUM WHEN LEVELLING ROLES ABOVE Lv 99
    What you saw : leveling Serah's Commando or Saboteur (more than 100 levels in one
                   visit) eventually closed the game with no warning. It happened over and
                   over, so a Commando could not reach Lv 145.
    The cause    : while the Crystarium animation plays, the game keeps a step counter that
                   is used to pick a slot in two lists that only have room for 97 entries
                   (one 98-level stage). The original game never goes past Lv 99, so it
                   never needed more. With levels above 99 the counter reached 400 or more
                   and the game wrote data far past the end of those lists, into the
                   neighbouring memory (the pop-up manager and the game's memory heap). The
                   damage stayed hidden until later, when the game crashed while freeing
                   memory.
    The fix      : the step counter is now kept inside the 97 slots at the three places
                   that advance it. Two earlier protections (skipping empty or invalid
                   pop-up slots) are kept as extra safety. The same fix lives in BOTH layers.
    Result       : tested with Serah and Noel levelling Commando, Ravager and Saboteur far
                   beyond Lv 200 in long sessions: no crash.

  PROBLEM 2 - ROLE LEVELS PASSED 255 AND WRAPPED BACK TO A LOW NUMBER (TEST BUILD ONLY)
    What you saw : in one test build Noel's Commando at Lv 319 showed "Lv 63" and Serah's
                   Saboteur at Lv 267 showed "Lv 11".
    The cause    : the game stores a role level in a single byte (0 to 255). A test build
                   was compiled without the 255 level limit, so the level counter ran past
                   255 and wrapped around.
    The fix      : the build uses the 255 limit again. Levels stop cleanly at 255.
    Result       : Ravager and Saboteur stop at Lv 255; no wrap-around in the final build.

  PROBLEM 3 - STRENGTH AND MAGIC WERE STUCK AT 9,999
    What you saw : Strength and Magic of Serah and Noel never went above 9,999.
    The cause    : there were TWO limits. The game's own stat calculation cuts Strength and
                   Magic at 9,999, and the stat panel on the Crystarium screen only has
                   four digits, so even a larger value could not be shown.
    The fix      : both limits were raised (99,999 and five digits). Pack Monsters keep
                   their own 9,999 limit on purpose.
    Result       : tested in game: Strength 18,344 and Magic 13,811 were shown correctly.

  KNOWN COSMETIC NOTE (NO EFFECT ON STATS)
    While many level-ups are queued very quickly, the small "<Role> Bonus" label above the
    pop-up numbers can look slightly narrower than its text for a moment. It does not change
    any value and does not cause crashes. It is being looked at for a future update.

  CHANGED FILES IN 1.1
    - 1_Core_Mod_(Required)\Paradox_255_Crystarium_Expansion.asi : crash fix, Strength / Magic 99,999
    - 3_Crystarium_Guard_(Required)\Paradox_255_Crystarium_Guard.asi : NEW, second protection layer
    - 2_Difficulty_Tier_(Choose_ONE) files : unchanged


================================================================================
   WHERE TO INSTALL (ALL PLATFORMS & DIRECTORIES)
================================================================================

  Find your FINAL FANTASY XIII-2 game folder (the one that contains the game executable):

  - Steam (Windows Default):
      C:\Program Files (x86)\Steam\steamapps\common\FINAL FANTASY XIII-2\
  - Steam (Custom Drive / Secondary Library):
      <YourDrive>:\SteamLibrary\steamapps\common\FINAL FANTASY XIII-2\
  - Epic Games Store / Windows Store / Xbox PC:
      <YourInstallFolder>\FINAL FANTASY XIII-2\
  - Linux / Steam Deck (Proton / SteamOS):
      ~/.local/share/Steam/steamapps/common/FINAL FANTASY XIII-2/
      (or /run/media/<SDCard>/steamapps/common/FINAL FANTASY XIII-2/)
  - Custom / Portable Installs:
      Your root FINAL FANTASY XIII-2 folder, the one that holds the game executable
      (ffxiii2img.exe / FINAL FANTASY XIII-2.exe).

  Poneglyph keeps its add-ons in a folder called  .Poneglyph-Addons  inside that game folder.


================================================================================
   STEP-BY-STEP INSTALLATION & UNINSTALLATION IN PONEGLYPH
================================================================================

  PREREQUISITES
    Download and set up Poneglyph Mod Loader first:
    https://github.com/VenomXGaming123X/Poneglyph

  HOW TO INSTALL
    1. Extract the mod archive  "Paradox 255 Crystarium Expansion & Difficulty Overhaul".
    2. Choose ONE difficulty tier file (Hard, Very Hard or Nightmare) from the folder
       2_Difficulty_Tier_(Choose_ONE). The core mod file is in 1_Core_Mod_(Required) and the
       Crystarium Guard file is in 3_Crystarium_Guard_(Required).
    3. Open Poneglyph.exe (Poneglyph Mod Manager), check that your FINAL FANTASY XIII-2
       game directory is selected, and install / import the core mod file, the Crystarium Guard file and your chosen
       tier file with Poneglyph's safe install workflow (Add-ons > Install ZIP..., or put the
       .asi files in the .Poneglyph-Addons folder). Poneglyph creates automatic backups.
    4. Enable the mod in Poneglyph and launch FINAL FANTASY XIII-2. Confirm the Difficulty
       Badge appears in the TOP-RIGHT corner of the screen.

  HOW TO SWITCH DIFFICULTY TIERS
    1. Disable or remove the active tier in Poneglyph.exe and activate your preferred tier
       (Hard, Very Hard or Nightmare). Only one tier may be active.

  HOW TO UNINSTALL
    1. Open Poneglyph.exe, select "Paradox 255 Crystarium Expansion & Difficulty Overhaul",
       and click Remove / Disable to restore your clean game state through Poneglyph's
       built-in backup system.

  GOOD TO KNOW
    - Keep a backup copy of your save files before your first run (good habit with any mod).
    - Do not mix this mod with other mods that also change the Crystarium, character levels
      or enemy HP and stats.
    - The core mod and the tiers write no log files. The Crystarium Guard writes one small log
      (Paradox_255_Crystarium_Guard.asi.log) that only lists real events; you may delete it.
    - If you ever report a problem, send that log file together with a short description.


================================================================================
   LICENSE, PERMISSIONS & ANTI-CONVERSION TERMS
================================================================================

  COPYRIGHT & OWNERSHIP
    Created by VenomXGaming123 (https://www.youtube.com/@VenomXGaming123).
    Exclusive to Poneglyph Mod Loader (https://github.com/VenomXGaming123X/Poneglyph).

  PERSONAL USE ALLOWED
    Free to download and play for personal, non-commercial use.

  STRICTLY PROHIBITED WITHOUT EXPLICIT WRITTEN PERMISSION FROM VenomXGaming123
    * You are NOT allowed to convert, port, unpack, recompile, or adapt this mod (or any of
      its files, tables, scripts, or assets) for other mod loaders, formats, or games.
    * You are NOT allowed to re-upload, mirror, redistribute, bundle into modpacks, or sell
      this mod on any website or platform.

  CREDIT REQUIREMENT FOR VIDEOS / STREAMS
    Gameplay showcases and streams are welcome! Please credit:
      "Paradox 255 Crystarium Expansion & Difficulty Overhaul by VenomXGaming123"
    and link:
      https://www.youtube.com/@VenomXGaming123
      https://github.com/VenomXGaming123X/Poneglyph


================================================================================
   THANK YOU FOR PLAYING!
================================================================================

  YouTube            : https://www.youtube.com/@VenomXGaming123
  Poneglyph Mod Loader: https://github.com/VenomXGaming123X/Poneglyph
  Support            : A little support goes a long way! If you'd like to help us keep
                       creating, you can do so at https://ko-fi.com/venomxgaming123

================================================================================
