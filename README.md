# Lost Heroes — English & Latin American Spanish Fan Translation

**English** | [Español (Latinoamérica)](README_ES.md)

An unofficial, free fan translation of **Lost Heroes** for Nintendo 3DS, presented by **Gyasuke**.

**IMPORTANT — Browser compatibility:** The HTML patcher may not work correctly in some browsers, such as Brave. A recent version of Microsoft Edge or Google Chrome is strongly recommended.

**Version:** 0.7.0  
**Release:** Initial release; ongoing maintenance  
**Supported editions:** Japanese Original and BONUS EDITION (recommended)  
**Game translation:** English or Latin American Spanish  
**Patcher interface:** English or Spanish, independent of the game language.

One offline HTML patcher supports both editions and both languages, with optional music replacement. The game and music are not included. Use your own clean, decrypted Japanese game dump and any audio files you wish to import.

**AI-assisted project:** AI was used in translation, editorial and terminology review, ROM hacking, graphics work, and tool development. Gameplay feedback helps identify and correct issues.

**IMPORTANT:** Always patch a clean, unmodified, decrypted Japanese game. Do not patch a previously translated game, an official update, or a DLC package. Compatibility with official updates and additional content has not been established.

## Downloads

[Release 0.7.0 — patcher and documentation](https://github.com/gabalva98-hub/Lost-Heroes-3DS-English-Spanish-Translation/releases/tag/v0.7.0)

## Screenshots

Screenshots from the project (Spanish build).

| Title | Story |
| --- | --- |
| ![BONUS EDITION title](screenshots/title.webp) | ![Story dialogue](screenshots/story.webp) |

| Camp | Battle |
| --- | --- |
| ![Camp menu](screenshots/camp.webp) | ![Battle menu](screenshots/battle.webp) |

## What's included

- English and Latin American Spanish story dialogue, battle text, descriptions, menus and system messages.
- Revised line breaks, terminology, character and enemy names, and interface layout.
- Translated Japanese graphical labels, including battle indicators, base menus, area names, and the BONUS EDITION title logo. Graphics originally written in English are generally retained in both languages.
- Revised small-font glyphs for readability and Spanish accented characters.
- A single offline HTML patcher with automatic edition detection and optional Premium or personal music imports.

## What's new in 0.7.0

- Initial bilingual release based on the internal V67-F3 development build.
- Support for the original Japanese release and BONUS EDITION, including its separate executable and graphics layouts.
- Preservation of BONUS EDITION's additional voices, revised balance, and edition-specific features.
- Adapted BONUS EDITION title menus, copyright notices, startup notice and equipment names; the main logo now reads **LOST HEROES — BONUS EDITION**.
- Cumulative fixes for dialogue, character and skill names, text spacing, reserve-action labels, minimap graphics and other interface elements.

### Story, battle dialogue and terminology

The Japanese script is the reference for character intent and context. The English and Spanish translations share consistent character, enemy and hero names. Proper names use the same English nomenclature across both languages, while descriptions and dialogue follow the selected translation. Spanish text is written for Latin American readers.

### Menus, graphics and fonts

Unlike the BX translation, Lost Heroes includes localized menu text in both languages. Graphic elements that were originally English, such as **PRESS START** and **EX NEW GAME**, remain English. The small F3 font uses revised strokes, while the Spanish font extension supplies accented letters without replacing the four additional Japanese glyphs found in BONUS EDITION. Some tutorial illustrations are intentionally left in Japanese.

## Which edition should I use?

**BONUS EDITION is recommended.** It is an enhanced version of the first Lost Heroes game, not Lost Heroes 2. It adds character voices during attacks, balance adjustments and other gameplay improvements. The translation was adapted to preserve these features rather than overwrite them with the original edition's data.

| Feature | Original | BONUS EDITION |
| --- | --- | --- |
| English and Spanish translation | Yes | Yes |
| Optional Premium/custom music | Yes | Yes |
| Additional attack voices and revised balance | Original behavior | Preserved |
| Recommended edition | Supported | Recommended |

## Installation

1. Back up your game dump and save data. Download the patcher ZIP, extract it, and open the included HTML file in a compatible browser. Do not open it from inside the ZIP or a file preview.
2. Select your clean, decrypted Japanese Lost Heroes or Lost Heroes BONUS EDITION game in the **Original game** field. Use **Check original game** to verify that the patcher accepts your dump. The edition is detected automatically.
3. Select **English** or **Latin American Spanish** under **Embedded translation**. You can change the patcher's interface language separately at the top of the page.
4. Leave **Enable optional music (P02)** unchecked for the original soundtrack, or configure the music as explained below.
5. Select **Rebuild translated game**. Keep the browser tab open until reconstruction finishes, then use the **Download** button to save the output.
6. Use the appropriate installation method on your own Nintendo 3DS setup. The corrected BONUS EDITION title screen was verified in Azahar 2126.2; broader emulator compatibility has not been established. Keep the original game and a separate save backup.

### Required game

| Property | Original | BONUS EDITION |
| --- | --- | --- |
| Region | Japan | Japan |
| Title ID | `0004000000090E00` | `0004000000147000` |
| Input | Clean, decrypted game | Clean, decrypted game |
| Supported input formats | `.cia`, `.cxi`, `.cci`, `.3ds` | `.cia`, `.cxi`, `.cci`, `.3ds` |

The filename may vary, but the game contents must pass the patcher's verification. A ZIP archive is not a valid game input. All relevant contents must be decrypted. Simply renaming a file does not convert its format or decrypt it.

### Rebuilt game and storage

The output retains the input format. The 0.7.0 patcher generates names such as `LH1_0.7.0_EN.cia` or `LH1_BONUS_0.7.0_ES.cia`; `_Vocal_P02` is added when optional music is used. The public release version is 0.7.0; V67-F3 is its internal build identifier.

The patcher reconstructs the game image directly; it does not generate a separate LayeredFS or DLC patch. Rebuilt game images cannot retain the original Nintendo signatures. Use a compatible setup to run them.

Large files can require substantial browser memory and free storage. If patching fails on Android, try Chrome or Edge on a computer. Always start from the clean Japanese game when updating; releases are cumulative and do not require earlier patches.

The original and BONUS EDITION have different Title IDs. Do not assume that saves can be transferred between them. Keep independent backups before attempting any migration.

## Optional Premium and custom music

The soundtrack feature is entirely optional. It replaces selected musical themes without requiring any modification to the original voice bank. It supports both editions of the first Lost Heroes.

There are **16 selectable theme slots** and **20 selectable tracks from Lost Heroes 2 Premium Edition**. You can keep the original song, select a Premium track, or import your own BCSTM in each slot. One track can be selected per slot. The patcher does not distribute audio recordings.

### Option A — Use tracks from Lost Heroes 2 Premium Edition

1. Enable **Enable optional music (P02)**.
2. Select your own compatible, decrypted **Lost Heroes 2 Premium Edition CIA** in the donor field. A regular Lost Heroes 2 game or an encrypted CIA is not a supported substitute.
3. Review the individual hero slots. Related Premium themes are grouped separately from manual reassignments. The initial selections replace BLACK RX, W, OOO, Mebius and Zero themes; all other slots initially retain their original music.
4. Change any unwanted replacement to **Original LH1**. You can also choose an alternative Premium recording in any slot. Where two recordings share a hero, the track numbers identify the source files rather than guarantee the order of the song titles.
5. Rebuild the translated game and download it. Test the music in combat.

The donor is only needed if at least one Premium track is selected. It is not required for a translation-only build or for a build using only personal BCSTM imports.

### Option B — Convert your own MP3 music with μ-wave

Use the same recommended converter as the BX project: [μ-wave (Mu-wave)](https://kazuki-4ys.github.io/web_apps/mu-wave/), by kazuki-4ys. It accepts MP3, WAV and OGG audio and can create BCSTM files. Conversion is a separate step; the Lost Heroes patcher does not accept MP3 or WAV directly.

1. Prepare your own audio recording in stereo at **44,100 Hz (44.1 kHz)**. If necessary, resample it to stereo 44.1 kHz WAV before opening it in μ-wave.
2. Load the recording in μ-wave. Select two channels, enable looping and set the loop start/end in samples for the new recording. Choose the BCSTM output format. Do not use BRSTM or BFSTM.
3. Export the BCSTM. Lost Heroes requires stereo **DSP ADPCM**, 44.1 kHz, a valid loop, BCSTM version 2.0 or 2.2, a 64-byte header and a 256-byte INFO section. Each custom file must be no larger than 64 MiB. The patcher checks these requirements; converter output is not automatically guaranteed to pass.
4. In the Lost Heroes patcher, enable optional music, select **Import own BCSTM** in the desired hero slot and load your converted `.bcstm` file there. No special filename or music ZIP is needed: the slot determines where it is inserted.
5. Set unused slots to **Original LH1**. If you want to use personal music without a Premium donor, clear all default Premium selections or replace them with your own BCSTM files.
6. Rebuild and download the game. Check the track, volume and loop in actual gameplay.

**Do not use BX's 32 kHz conversion settings for Lost Heroes.** Renaming an MP3 to `.bcstm` is not conversion. The loop positions must match the new recording, not necessarily the original game's track.

### Available music slots

| Group | Slots |
| --- | --- |
| Kamen Rider | Kamen Rider 1, BLACK RX, Den-O, W, OOO |
| Gundam | Nu Gundam, Z Gundam, God Gundam — 1, God Gundam — 2, Wing Gundam Zero Custom, 00 Gundam |
| Ultraman | Ultraman, Ultraseven, Ultraman Taro, Ultraman Mebius, Ultraman Zero |

Original music is the default when the optional feature is disabled. In BONUS EDITION, the patcher updates the corresponding BCSTM 2.0 and 2.2 variants of the selected theme. The separate voice bank is not replaced. To restore the original soundtrack, rebuild from the original Japanese dump with optional music disabled.

## Compatibility and testing

### Hardware and emulator testing

- Gameplay testing was carried out personally by Gyasuke on a real Nintendo 3DS, without an external testing team. The emulator title-screen check described below is separate from these hardware gameplay tests.
- During development, decrypted CIA images were rebuilt in both languages for the original and BONUS EDITION. The original BONUS EDITION audio resources and numerical balance tables were checked during the translation-only port.
- Playback of the earlier Premium music selections (P01) was confirmed during gameplay. Additional P02 selections, individual custom recordings and their loops still require broader listening tests.
- The final 0.7.0 BONUS EDITION logo was resized to respect the original layout. On December 16, 2026, the Spanish build was reconstructed and booted in Azahar 2126.2, reaching PRESS START with the full logo visible and no clipping. The English build uses the byte-identical logo texture; it was not separately boot-tested in this final check. The original edition and a full emulator playthrough were not covered by this check.

## Known limitations and bug reports

- This is the initial 0.7.0 release, not a claim of complete playthrough coverage. Some text, graphics, line wrapping or character names may still need corrections.
- Tutorial images can remain in Japanese. Some edition-specific resources and optional menus have not been fully checked in-game.
- BONUS EDITION's additional combat voices, all music combinations, save behavior, every optional event and hardware configuration have not been exhaustively tested.
- Additional content and official game updates have not been verified as supported inputs or as compatible with the translated game.

If you find a crash, untranslated text, truncated dialogue, incorrect terminology, graphical issue or music problem, please provide:

- Release version and internal build, translation language (EN/ES), and game edition (Original/BONUS).
- Your Nintendo 3DS setup or emulator and version.
- The cube, area, room, battle, character or menu where the issue occurs, and the steps to reproduce it.
- A screenshot or short video; for crashes, a log and a relevant save may help.
- Whether optional music was enabled, the affected hero slot and the audio format, if relevant.

Back up your save before attempting to reproduce a problem. Do not include copyrighted game dumps or commercial audio recordings in bug reports.

## Credits

**Project presentation:** Gyasuke.

**Gameplay testing:** Gyasuke, on a real Nintendo 3DS. There were no external testers.

Thanks to everyone who supports the project, and to kazuki-4ys for the external μ-wave conversion tool. The converter is independent of this translation project.

## Distribution

This is an unofficial, non-commercial fan translation. It is not affiliated with or endorsed by Bandai Namco or the original rights holders. Original game content, music, trademarks and characters belong to their respective owners.

**The patch is free and must not be sold or placed behind a paywall.** No game ROM, DLC, BIOS or commercial audio recordings are supplied. Use your own game and audio files in accordance with applicable laws.

Thank you for playing **Lost Heroes** in English or Spanish!
