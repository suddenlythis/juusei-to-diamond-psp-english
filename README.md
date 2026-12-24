# Juusei to Diamond (PSP) English translation v1.0

An unofficial fan translation patch for **Juusei to Diamond** (Juusei to Diamond / 銃声とダイヤモンド).
It contains only the changes to the game's files, not the game. You need your own copy of
**Juusei to Diamond (Japan)** (UCJS-10092), the Redump version.

Juusei to Diamond is a negotiation adventure novel from Sony Computer Entertainment, released in Japan in 2009 for the PlayStation Portable. Its English subtitle is Diamond and the Sound of a Gunshot. A hostage negotiator talks armed men down in timed negotiations, and six cases that look unrelated turn out to be one story. The scenario was supervised by Kazuya Asano, known for the Chunsoft sound novels. This release has the whole game in English.

Near-future Tokyo. Hostage crises are on the rise. To end them without spilling a drop of blood, the Metropolitan Police set up Zero Section, a small negotiation unit, and hire Yoichi Onizuka, a freelance negotiator trained with the NYPD. He is good at his job and hard to work with. Six cases follow, from a lone gunman in a convenience store to a hijacked night bus and a bank raid in Nagoya. They look unrelated, but one line runs through them all, and at its end is a diamond called the Tear of Africa.

**[Download the patch (v1.0)](https://github.com/suddenlythis/juusei-to-diamond-psp-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English credit above the copyright line">
</p>

## Progress

Version 1.0: the whole game in English, from the prologue, the six episodes and both endings to the menus, the relation chart, the profiling screens and the pictures with text.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font in the dialogue, the captions and the menus, with line wrapping for the longer English |
| Story | Done | All 671 scenes. The prologue, Episodes 1 to 6, the Council Room chapter, both endings, every negotiation, interrogation and debate with their branches, retries and bad ends, and the bonus episode |
| Menus and system text | Done | Title menu, pause menu, save and load, help screens, chapter select, the controls screen, the button guides and the game's title in the PSP menu |
| Choices and results | Done | Choices, result screens, profiling keywords and their descriptions, the relation chart profiles and the ending list |
| Pictures with text | Done | 466 sprites. Episode title cards, chapter select entries, negotiation objectives, the start banners, result titles, menu headings, name badges and three signs in the scenery |
| Tested on | PPSSPP | |

## About the game

| | |
|---|---|
| Released | 18 June 2009, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | Sony Computer Entertainment |
| Developer | Zener Works |
| English subtitle | Diamond and the Sound of a Gunshot |
| Scenario supervision | Kazuya Asano |
| Platform | PSP |
| Product code | UCJS-10092 |

It was never released outside Japan.

Near-future Tokyo. Hostage crises are on the rise. To end them without spilling a drop of blood, the Metropolitan Police set up Zero Section, a small negotiation unit, and hire Yoichi Onizuka, a freelance negotiator trained with the NYPD. He is good at his job and hard to work with. Six cases follow, from a lone gunman in a convenience store to a hijacked night bus and a bank raid in Nagoya. They look unrelated, but one line runs through them all, and at its end is a diamond called the Tear of Africa.

## Screenshots

| | |
|---|---|
| ![The notice before the game starts](screenshots/02_disclaimer.png) | ![The prologue. Onizuka faces the gunman in a convenience store](screenshots/03_first_scene.png) |
| ![Shouted lines are drawn larger, as in the original](screenshots/04_big_text.png) | ![A caption names the speaker when a character is introduced](screenshots/05_caption.png) |
| ![A negotiation begins, with its objective](screenshots/06_negotiation.png) | ![The game explains a negotiation the first time](screenshots/07_help.png) |
| ![A choice during a negotiation](screenshots/08_choices.png) | ![The emotion meter. Anger the gunman and it fills up](screenshots/09_emotion_meter.png) |
| ![The pause menu](screenshots/10_pause_menu.png) | ![The controls screen](screenshots/11_controls.png) |
| ![The save screen](screenshots/12_save.png) | ![The backlog](screenshots/13_backlog.png) |
| ![The ending list before any ending is seen](screenshots/14_ending_list.png) | ![Onizuka and Kanzaki question the store manager](screenshots/15_interview.png) |
| ![A briefing in the command vehicle](screenshots/16_command_vehicle.png) | ![The load screen](screenshots/17_load.png) |

## How to patch

Short version: patch your `Juusei to Diamond (Japan).iso` with the `.xdelta` file and open the result
in a PSP emulator such as PPSSPP, or a PSP with custom firmware that runs unencrypted EBOOTs.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Saves on the memory stick work.

## About this translation

- Names are in Western order, given name first, and use the game's own spellings from the relation chart. Characters call each other by surname, as in the Japanese.
- The game has no voice acting. Every line is text, so the whole script reads in English.
- The text engine was changed to space the English letters by their real widths and to keep more text in memory, because English needs more characters than Japanese.
- The spelling is American.

## What is in English

- All 671 scenes, from the prologue to both endings and the bonus episode.
- Every negotiation, interrogation and debate, with their branches, retries and bad ends.
- Choices, result screens, profiling keywords and their descriptions.
- The relation chart and every character profile, and the ending list.
- The title menu, the pause menu, save and load, help screens, chapter select, the controls screen and the button guides.
- The pictures with text: title cards, chapter select entries, objectives, banners, result titles, menu headings, name badges and three signs.
- The game's title in the PSP menu.
- A proportional English font added for the text.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- A proportional English font, and the code that draws it with the real width of each letter.
- The game keeps more text in memory, because English needs more characters than Japanese.
- Long English lines wrap, and messages can have more lines than the Japanese ones.
- The pictures with text listed above were redrawn in English in the style of the original.
- The program is stored unencrypted. Emulators and custom firmware run it as before.
- The title screen has the English credit above the copyright line.

## Not translated

- The title logo. It is kept as it is, because it already carries the English subtitle Diamond and The sound of a Gun shot.
- A few small props in the background art, such as papers on a desk and posters, still show Japanese print.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English. |

---

This is an unofficial, non-commercial fan work. Juusei to Diamond and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
