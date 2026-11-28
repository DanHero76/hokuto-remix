# Hokuto Remix

**by Dan Hero · Sega Mega Drive / Genesis · Fan-made ROM patch**

[Italiano](README.it.md)

![Hokuto Remix title screen](images/title.png)

A gameplay remix of the 1989 Japanese **Hokuto no Ken – Shin Seikimatsu Kyuuseishu Densetsu**, the game adapted internationally as *Last Battle*.

The four maze stages become side-scrolling combat corridors, using the original environments and enemies from their respective chapters. Map nodes, story events, bosses and progression are preserved.

## Download — beta editions

| Edition | Patch | Output CRC32 |
| --- | --- | --- |
| Italian translation + remix · v0.11 | [Download BPS](patches/Hokuto-II-v11-Italiano.bps) | `5DD1D3C1` |
| Original Japanese text + remix · v0.11.1 | [Download BPS](patches/Hokuto-Remix-v11-1-JP.bps) | `EE123EAF` |

The Japanese edition is **not an English translation**. Both patches require the Japanese game; neither supports the *Last Battle* ROM. Japanese v0.11.1 replaces the faulty Japanese v0.11 release and fixes first-corridor entry direction. Italian v0.11 is unaffected.

## Features

- Four rebuilt combat corridors with chapter-appropriate enemies.
- Original concluding events: the Nanto twins, the Empress, Ronn's arena and the Hokuto sanctuary seal.
- Improved camera positioning, floor graphics and spacing at story events.
- A longer approach before the transition to Ronn's arena.
- Optional infinite-health cheat, disabled by default.
- Italian edition: translated dialogue, introduction, chapter headings, status labels and ending, with names adapted to the Italian anime dub.
- Japanese edition: original Japanese text. Added title credit and cheat feedback use English.
- Original music retained.

![Combat in the rebuilt prison](images/corridor.png)
![Original Japanese dialogue at the concluding event](images/event-jp.png)

Screenshots captured in emulation during testing.

## Apply the patch

1. Use a clean dump of the original Japanese ROM: **524,288 bytes, CRC32 `1B6585E7`**.
2. Download **one** of the BPS patches above.
3. Apply it with a BPS-compatible patcher to a copy of that clean ROM.
4. Check the resulting ROM: **1,048,576 bytes**, with the output CRC32 shown above.
5. Start a new game. Do not reuse save states from earlier versions.

The patches are cumulative alternatives. Do not apply them over each other or over a previously modified ROM. This repository distributes patches only; it does not include the game ROM.

## Optional god mode

At the title screen, press and release each button separately:

**↑ ↓ ← → A B C**

A brief flash and **GOD MODE ON** confirm activation. Repeat the sequence to disable it. Reset disables it; chapter transitions preserve it. Hit reactions and progression requirements remain in place.

## Testing status

- v0.10: complete real Mega Drive playthrough reported by the project owner.
- Italian v0.11: targeted Genesis Plus GX tests, including cheat and ending.
- Japanese v0.11.1: targeted Genesis Plus GX tests covering map entry, scrolling, enemies and concluding events in all four corridors, up to the boss arena for Ronn; cheat also checked.
- Real-hardware confirmation of these exact downloadable builds is pending.

Emulator checks use RAM fixtures to reach scenes and do not constitute full playthroughs. The initial Japanese v0.11 entry-direction bug was found during real-hardware testing and is corrected in v0.11.1.

## Feedback

Please open an issue with the edition and version, ROM output CRC32, hardware or emulator used, chapter/location, steps to reproduce, and a screenshot or short video if possible. Do not attach ROM files.

## Credits

Project: **Dan Hero**. Development assisted by ChatGPT/Codex; adaptation choices and real-hardware testing by Dan Hero.

An unofficial fan project. Original game, characters, graphics and audio belong to their respective rights holders. Original in-game staff credits are retained.
