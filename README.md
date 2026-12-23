# Hokuto Remix

**by Dan Hero · Sega Mega Drive / Genesis · Fan-made ROM patch**

[Italiano](README.it.md)

![Hokuto Remix title screen](images/title.png)

A remix of **Hokuto no Ken – Shin Seikimatsu Kyuuseishu Densetsu** (1989), the Japanese game that became *Last Battle* overseas.

This project grew out of a simple wish: to make a game I’m fond of more enjoyable, starting with its lengthy maze stages. All four have been rebuilt as side-scrolling combat sections, using the original backgrounds and enemies from their respective chapters.

The adventure keeps its original structure, map locations, story encounters and bosses. An Italian edition is also available, with a translation inspired by the names and dialogue of the Italian anime dub.

## Downloads — latest release and previous betas

| Edition | Patch | Output CRC32 |
| --- | --- | --- |
| **Gameplay remix + Italian translation · v20 Final** | [Download BPS](patches/Hokuto-Remix-v20-Finale-IT.bps) | `23898F73` |
| **Gameplay remix + original Japanese text · v20 Final** | [Download BPS](patches/Hokuto-Remix-v20-Finale-JP.bps) | `FB67E93C` |
| Gameplay remix + Italian translation · v0.11 | [Download BPS](patches/Hokuto-II-v11-Italiano.bps) | `5DD1D3C1` |
| Gameplay remix + original Japanese text · v0.11.1 | [Download BPS](patches/Hokuto-Remix-v11-1-JP.bps) | `EE123EAF` |

All patches require the **original Japanese ROM**, not the *Last Battle* ROM. The Japanese edition retains the original text; it is not an English translation.

v20 Final is the latest release for both editions, featuring the complete Remix soundtrack, including Love Song during the ending. Earlier beta releases remain available for reference.

All patches require the **original Japanese ROM**, not the *Last Battle* ROM. The Japanese edition retains the original text; it is not an English translation.

v20 is the latest release for both editions. Earlier beta releases remain available for reference. Japanese v0.11.1 fixed the entrance to the first prison in v0.11.

## What’s changed?

The following changes describe the latest version.

- **Four redesigned maze stages:** combat sections populated with enemies from their respective chapters.
- **All concluding events preserved:** the Harn brothers, Lui the Celestial Empress, the fight with Han in his arena, and the seal at Taiseiden.
- **Visual and event adjustments:** corrected floor graphics and improved spacing between characters during story encounters.
- **A more gradual approach to Han:** a short stretch without enemies leads into the transition to his arena.
- **Optional infinite health:** enabled through a title-screen code and switched off by default.
- **Italian edition:** translated dialogue, introduction, chapter headings, status window and ending, with names adapted to the Italian anime dub.
- **Japanese edition:** the same gameplay changes with the original Japanese text. Only the added title credit and cheat confirmation are in English.
- **New soundtrack:** music by Luke McQueen.
- **Boss Battle Intros:** the opponent’s name and, where applicable, title are displayed before the fight.
- **Improved fonts:** refined lettering on inter-stage screens.
- **Bug fixes:** various corrections and additional refinements.

![Combat in the redesigned prison](images/corridor.png)

| Italian edition | Japanese edition |
| :---: | :---: |
| ![Boss Battle Intro in Italian](images/falcoit.png) | ![Boss Battle Intro in Japanese](images/falcojp.png) |

## Soundtrack

Special thanks to **Luke McQueen** for the Remix soundtrack.

| Track | Where it plays |
| --- | --- |
| Tough Boy Full | Prologue |
| Tough Boy Loop | Stages |
| Ai Wo Torimodose | Boss battles |
| Heart of Madness | Map and interludes |
| Love Song | Ending |

## Applying the patch

1. Start with a clean copy of the Japanese ROM: **524,288 bytes, CRC32 `1B6585E7`**.
2. Choose your edition and version, then apply the corresponding patch with a BPS-compatible patcher.
3. The resulting ROM should be **4,194,304 bytes (4 MB)** for v20, or **1,048,576 bytes (1 MB)** for the earlier beta releases, with the output CRC32 shown in the download table.
4. Start a new game rather than loading a save state from an earlier version.

Each patch includes all changes for its edition. Always apply it to the original ROM; do not apply it over another patch or an earlier remix release.

The game ROM is not included.

## Optional cheat

At the title screen, press and release each button separately:

**↑ ↓ ← → A B C**

Think of it as my attempt to draw the Big Dipper with a Mega Drive controller. Bear with me — I’m working with what I’ve got!

A brief flash and **GOD MODE ON** confirm that infinite health is enabled. Repeat the sequence at the title screen to turn it off, or reset the console. It stays enabled between chapters.

Kenshiro still reacts to enemy hits, and you still need to complete the encounters and events required to progress.

## Testing

**All released versions of Hokuto Remix, both Italian and Japanese, have been personally tested and played through to completion by Dan Hero on real Sega Mega Drive hardware.**

Hardware testing is complemented by targeted Genesis Plus GX checks covering corridor entrances, scrolling, enemies, dialogue, transitions to concluding events, the ending and the cheat.

That doesn’t mean every possible issue has been ruled out. If you spot something wrong, your feedback will help improve the patch.

## Feedback and credits

Bug reports are welcome! Please open an **issue** and include the edition and version you’re using, your console or emulator, and where the problem occurs. If possible, add steps to reproduce it and the CRC32 of your patched ROM.

Screenshots and short videos are useful. Please do not attach ROM files.

Project by **Dan Hero (Danilo Dellafrana)**, with development assisted by ChatGPT/Codex. Adaptation decisions and real-hardware testing by Dan Hero.

- **Luke McQueen** - Soundtrack.
- **Bisboch** - Wisdom and invaluable advice.

Hokuto Remix is an unofficial fan project. The original game, characters, graphics and audio belong to their respective rights holders. The original in-game credits have been preserved.
