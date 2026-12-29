# Verne World - English Translation v1.1

English translation patch for **Verne World** (Super Famicom, Banpresto, 1995): all story dialogue, the Host Guide, menus, items, battles, name entry, the title logo and the staff credits

**Download:** [VerneWorld_English_v1.1.zip](VerneWorld_English_v1.1.zip) (one BPS patch plus README.txt)

Previous version: [VerneWorld_English_v1.0.zip](VerneWorld_English_v1.0.zip)

Requires your own original Japanese ROM, Verne World (Japan). No game files are included.

**Spanish / Español:** [Verne World - Traducción al español](https://github.com/RetchERez/Verne-World-Spanish)

This is a machine translation using Claude, AI-directed by Retch.

## Screenshots

| | | |
|---|---|---|
| <img src="screenshots/01_title.png" width="300"><br>Title | <img src="screenshots/02_arrival_dialogue.png" width="300"><br>Arrival Dialogue | <img src="screenshots/03_train_station_signs.png" width="300"><br>Train Station Signs |
| <img src="screenshots/04_battle.png" width="300"><br>Battle | <img src="screenshots/05_shop.png" width="300"><br>Item Shop | <img src="screenshots/06_rodolphe_de_hatz.png" width="300"><br>Rodolphe de Hatz |

## Readme

```
VERNE WORLD (SUPER FAMICOM) - ENGLISH TRANSLATION
English Translation Patch | v1.1 | 2026-12-21

This ZIP contains a BPS patch and this README only. No ROM, patched ROM,
save file or emulator is included. You need your own copy of the game.

This is a machine translation using Claude, AI-directed by Retch.

ABOUT THE GAME
The year is 2028. To mark the 200th anniversary of Jules Verne's birth, the
theme park Verne World is holding a special pre-opening, and a group of
children from around the world are among its first guests. The park's hosts
are robots playing the heroes of Verne's novels: Phileas Fogg, Captain Nemo,
Professor Lidenbrock and more. Every island is an adventure from the books,
and the robots know their scripts by heart... until the park starts going
off-script. A light, warm adventure RPG for all ages.

QUICK START
1. Extract this ZIP. Keep README.txt for reference.
2. Supply your own clean, HEADERLESS Japanese ROM (see SOURCE ROM below).
   Check its SHA-1 or CRC32 before patching.
3. Apply VerneWorld_EN_v1.1.bps with one of the tools under HOW TO PATCH.
4. Check the patched ROM against PATCHED ROM below, then play.

SOURCE ROM (required, not included)
  Name:    Verne World (Japan).sfc
  Size:    2,621,440 bytes (20 Mbit, no copier header)
  CRC32:   832c8449
  SHA-1:   f892f9dbcb8715ad5c71e5b43df7bf2523d39e50
  SHA-256: 846816f045b8ac4daedb59adbaca5c86d091ef431919af1fce7c341f1dff46a1

PATCHED ROM (what you should get)
  Size:    4,194,304 bytes (32 Mbit, expanded LoROM)
  CRC32:   d4199b8d
  SHA-1:   c919b78dee7641e34c7564b1fa19da14ee9e4d34
  SHA-256: 1a8f45abf9df9f60a62d9cd0cdf7518470decaca7f80c2a8b714ae652afb4146

PATCH FILE
  VerneWorld_EN_v1.1.bps (256,721 bytes)
  SHA-1:   ddbdbd57599a616881e859dbd5e3a7fca5eb5523
  SHA-256: bfacd1d3753deaf9eb2c7c83d390c9387012231cb0029a406e20ff3055e40a55
(No CRC32 is listed for the .bps: a BPS file ends with its own CRC32, so
the CRC32 of any intact BPS file is always 2144df1c. Use SHA-1/SHA-256.)
The ZIP also stores a standard CRC32 for each file it contains.

HOW TO PATCH
The patch is in BPS format. BPS checks the source ROM, so a wrong or
headered ROM is reported instead of silently producing a broken game.

Floating IPS (Flips), Windows/Linux:
  1. Open Flips and choose "Apply Patch".
  2. Select VerneWorld_EN_v1.1.bps, then your clean Japanese ROM.
  3. Save the result with a new name, e.g. "Verne World (English).sfc".
  If Flips says the patch is not intended for this ROM, stop: do not
  force it. Check the SOURCE ROM hashes and the header section below.
  Command line:
    flips --apply VerneWorld_EN_v1.1.bps "Verne World (Japan).sfc" "Verne World (English).sfc"

Online patchers:
  Browser-based patchers that support BPS (for example Rom Patcher JS)
  work too: load the ROM, load the .bps, apply, and save the output. The
  files stay on your computer with patchers that run in the browser.

Other tools: any patcher with BPS support (beat, MultiPatch, etc.) works.
The final check is always the same: the patched ROM must match the
PATCHED ROM hashes above.

HEADERLESS ROM REQUIRED (removing a 512-byte copier header)
The clean ROM is exactly 2,621,440 bytes. A file of 2,621,952 bytes (often
named .smc) has a 512-byte copier header, and the patch will not apply.
To remove it:
  - Rom Patcher JS and some other patchers offer a "remove header" option.
  - Or, in a hex editor (e.g. HxD), delete the first 512 bytes (offsets
    0x000-0x1FF) and save as .sfc.
  - Or, in PowerShell, in the ROM's folder (keeps the original file):
    $b=[IO.File]::ReadAllBytes("$PWD\game.smc")
    [IO.File]::WriteAllBytes("$PWD\game.sfc",[byte[]]$b[512..($b.Length-1)])
Afterwards the size must be 2,621,440 bytes and the hashes must match.
Do not patch a ROM that was already patched by anything else.

WHAT'S TRANSLATED
  - All story dialogue, including signs and announcements
  - The Host Guide / Library (island descriptions and character profiles)
  - Location and shop banners
  - Menus, items and item descriptions, key items, equipment
  - Enemy names, skills, battle text and battle messages
  - Speaker name tags
  - The title logo
  - Name entry: upper case, lower case, digits and punctuation, with
    BACK / NEXT / DONE
  - The staff credits, file/save screens, settings and every other menu

FEATURES
  - A complete translation: about 4,500 dialogue boxes, 193 Host Guide
    pages, 214 location names and over 2,000 menu, item, enemy and battle
    strings, translated from the Japanese and edited for one consistent
    voice per character.
  - A new variable-width font for dialogue and prompts, drawn to match the
    original style, fitting about 36 characters per line (Japanese boxes
    held 14).
  - English text types at the same pace as the original Japanese, and
    holding A or B fast-forwards the current box (you still press A to
    move on, so no box is skipped by accident).
  - Mixed case everywhere, including a new 8x8 menu font with lower case
    letters and punctuation.
  - New English title logo in the style of the original.
  - Item names in full wherever the screen has room (battle and pickup
    messages); clear short forms in fixed-width lists.
  - Speaker name plates drawn with proportional spacing, so most names
    appear in full under the portrait, including the names you enter.
  - Standard English names and book titles for everything from Jules
    Verne's novels (see NAMING NOTES).
  - The ROM is expanded to 32 Mbit so no text had to be cut to fit.
  - Faithful to the original: the whole script was checked line by line
    against the Japanese for meaning, and nothing was censored or toned
    down.
  - Every box, page, banner, menu and battle message the game can show was
    displayed in the real game engine and checked for overflow, clipping
    and leftover Japanese, and the game was played through to the end
    credits in English.

NAMING NOTES
  - Characters from Verne's novels use their standard English names from
    the books (Phileas Fogg, Passepartout, Detective Fix, Aouda, Captain
    Nemo, Professor Lidenbrock, Axel, Hans, and others).
  - Where the game itself deliberately spells a name differently from
    the books, the game's spelling is kept: the diva is Stella (Verne's
    La Stilla) and the baron is Rodolphe de Hatz (Verne's de Gortz).
    Gillermin is spelled as in the game's own background art.
  - The park's own characters and the children use simple romanised
    names (Kei, Nikolai, David, Som, Xiaolin, Emma, Chris).
  - Real-world names and references in enemy, item and place names are
    translated as written in the original, not replaced or softened.
  - The hero and heroine are named by the player at name entry.
  - Honorifics are dropped or given English equivalents (Mr., Professor,
    Captain, Detective, Count).

EMULATOR AND HARDWARE NOTES
  - Tested in Mesen 2 (see QA SCOPE for what was covered). Also run in
    Snes9x 1.63 and bsnes-mercury v094: boot, opening dialogue, every
    menu, name entry, a battle, save / reset / load, a shop and long
    idle runs all behaved the same as in Mesen 2.
  - The patched ROM is expanded to 32 Mbit (4 MB) LoROM with battery
    save RAM; the header and checksum are updated. This is a standard
    layout, but flash carts (FXPak/SD2SNES, EverDrive) and real hardware
    are UNTESTED for this release. Reports are welcome.
  - Use a current emulator. Very old emulators may not handle 32 Mbit LoROM.
  - Save files made with the Japanese ROM have not been tested with the
    patch. Starting a new game is recommended.

QA SCOPE
  - The patch was applied to the clean ROM with Flips and reproduced the
    tested build byte for byte; the ZIP was re-opened and checked.
  - Text audit of the patched ROM: 0 round-trip errors, 0 unmapped
    characters, 0 lines over the box width, 0 boxes over 3 lines.
  - Every dialogue box in the game (4,537), every Host Guide page (193) and
    every location banner (214) was displayed in the real game engine and
    checked automatically for overflow, clipped text, stray Japanese and
    layout problems: 0 defects. Every name plate was compared with its
    expected name.
  - All 214 maps were visited: banners, signs and field screens checked, no
    crashes.
  - Played from power-on through the opening, name entry, the first battles,
    item use, saving and reloading, including a run with custom hero and
    heroine names; the finale, ending and complete staff credits were played
    in English.
  - All 243 enemies were fought; battle commands, special moves, items,
    status effects, victory, level-up and defeat messages were checked on
    screen.
  - Item, clothing and restaurant shops were used through every window (buy,
    sell, quantity, not enough EP).
  - Every menu, item, enemy, skill and description string was drawn with the
    real fonts at its real window width: nothing is cut off.
  - The full script was reviewed line by line against the Japanese for
    meaning, in addition to editing and style passes.

KNOWN ISSUES
  - Some fixed-width lists (item, enemy and skill lists) can only show 8
    letters, so longer names appear in short forms there (for example
    "BrgrMeal"); the full names are shown in battle and pickup messages.
  - A few names keep the original game's own spellings and real-world
    references on purpose (see NAMING NOTES).
  - A few speaker names are too wide for the name plate and are shortened
    there (Passepa, Lidenbr, Kerbemo, Barbica, Maelstr).
  - As in the original, the battle cursor can rest on a greyed-out command;
    press another command to continue.
  - Tested in Mesen 2, with a shorter run in Snes9x and bsnes. Flash carts
    and real hardware are untested.

TROUBLESHOOTING
  - "Patch not intended for this ROM" / checksum mismatch: the source ROM
    is a different dump, has a copier header, or was already patched.
    Compare its size and hashes with SOURCE ROM above.
  - Patched ROM hashes differ: re-extract the ZIP (check the .bps
    against PATCH FILE above) and patch a fresh clean ROM again.
  - Black screen or garbled graphics: confirm the patched hashes first,
    then try Mesen 2, the main tested emulator.
  - The game does not save: make sure your emulator keeps battery saves
    (.srm) for the patched ROM's file name.
  - When reporting a problem, include the emulator and version, where in
    the game it happened, and a screenshot if possible.

CHANGELOG
  v1.1
  - Tighter lower-case j in the dialogue font (no gap before a j).
  - The Library menu lines now fit inside their panels.

  v1.0 (first release)
  - Complete English translation of all story dialogue, the Host Guide /
    Library, location banners, menus, items, key items, equipment,
    enemies, skills, battle messages, speaker tags, name entry, file and
    settings screens and the staff credits.
  - New variable-width dialogue font and English 8x8 menu font.
  - New English title logo; English name-entry buttons.
  - ROM expanded to 32 Mbit for the English text.
  - English text speed matched to the original; hold A/B to fast-forward.
  - Speaker name plates with proportional spacing and full names.
  - Portraits, colours and name plates change in the same frame when the
    speaker changes (the original could show a wrong face for one frame).

CREDITS
  Translation, hacking and tools: RetchERezzed
  This is a machine translation made with Claude (Anthropic), AI-directed
  by Retch. All text was translated, edited and checked by Claude under
  Retch's direction.
  Floating IPS (Flips) by Alcaro. Mesen 2 by Sour. The asar 65816
  assembler and its contributors.
  Verne World is the property of its original rights holders. This is an
  unofficial fan translation, not affiliated with or endorsed by them.

PATCH-ONLY RELEASE: never distribute the original or patched ROM. Share
this ZIP or the patch file only. Please support the original game.

Build: git 557d3c32984c, tools/build.py
```

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
