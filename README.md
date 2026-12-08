# GemaCrypt

**Hebrew gematria & cryptography toolkit** — decode Hebrew words to find hidden meanings. Calculate the numerical value of any word, run it through the classical Hebrew ciphers, and explore the letter-level systems behind them.

![Hebrew letter matrix](img/matrix-hebrew.jpg)

Gematria holds that words sharing the same numerical value are spiritual synonyms. GemaCrypt puts the whole toolbox in one place: seventeen ways to count a word, fourteen classical cipher tables, the word-manipulation methods of *Temurah*, and a fully illustrated reference manual covering the Hebrew alphabet, vowels, cantillation and grammar.

## Live applications

| App | Link | What it does |
| --- | --- | --- |
| Home | <https://radius.center/gemacrypt/> | Landing page and entry point |
| Gematria Database | <https://radius.center/gemacrypt/app1.php> | The calculator: transpose a word through every gematria method, cipher and transformation at once |
| Gematria Books | <https://radius.center/gemacrypt/app2.php> | GemaThesaurus — deeper text-analysis view of Hebrew sources |
| Gematria Matches | <https://radius.center/gemacrypt/gematriamatches.php> | Find Hebrew, Greek and Aramaic words that share a numerical value |
| Help & Reference | <https://radius.center/gemacrypt/help.html> | The illustrated manual described below |

The apps share a Hebrew on-screen keyboard, hot-key combos, selectable themes, and a multilingual interface (English, French, Spanish and more in `app1.php`).

## What it does

### Gematria values (17 methods)

Ragil · Katan (small value) · Kadmi · Klali · Perati · Mispar ha-merubah ha-klali · Meshulash · Bone'eh (building value) · Mispar kidmi (preceding value) · HaAkhor · Ne'elam (hidden number) · Misafi · Kolel · Miluy (filling) · Mispari · Mispar hechrachi (absolute value) · Mispar gadol (large value), plus Greek isopsephy for comparison.

### Cipher tables (13 classical temurah ciphers)

AL-BaM · AT-BaSh · ACh-BI · AYiK-BeCheR · AChaS-BeTA · AT-BaCh · Miluy · Ofanim · ThShRQ · AiY-BaK · ABaG-BeGeD · ATz-BaPh · AL-BeTh.

### Word transformations

Leap · Skip · Elision · Acronym · knit-a-word exchange · ananagrams · crowns (Tagin) · gematria matches against the word database.

### The reference manual

`help.html` is a standalone, modernized reference covering **64 topics in 8 chapters**, with 60 value and cipher charts and 267 reference images:

| Chapter | Topics |
| --- | --- |
| Getting started | 7 |
| Gematria values | 20 |
| Cipher tables | 14 |
| More encoding methods | 5 |
| Letters & meanings | 11 |
| Reading Hebrew | 2 |
| Grammar & marks | 3 |
| Writing styles | 2 |

It documents every button of the apps, plus the Hebrew alphabet, final (sof) letters, niqqud, cantillation marks, Tagin, verb conjugation, transliteration and the four major writing styles. Sections have stable anchors (for example `help.html#AL_BaM` or `help.html#Four_Major_Writing_Styles`) so the apps can deep-link into the manual. It supports a dark and light theme, offers a filterable table of contents, and prints cleanly.

## Repository layout

```
index.html               landing page
app1.php                 Gematria Database (calculator)
app2.php                 GemaThesaurus (Gematria Books)
gematriamatches.php      value-matching search page
insert.php               database insert/lookup helper for word matches
help.html                the full help & reference manual
help_files/              images used by help.html
img/                     shared site imagery
app1/, app2/             alternate single-page builds
DEMO1.html, DEMO2.html   demos
tauri/                   experimental desktop wrapper (Tauri + PHP)
INSTALL.sh               installs runtime packages for app1/app2
WEBSERVER_INSTALL.sh     deploys the app under Apache
```

## Running locally

- `index.html` and `help.html` are static — open them directly in a browser.
- `app1.php`, `app2.php`, `gematriamatches.php` and `insert.php` need **PHP 8.1+** and a **MySQL/MariaDB** database named `gematriaDB` (the word database powers the Gematria Matches feature). Database settings live at the top of `insert.php` and the other PHP pages.
- Quick start with the built-in server: `php -S localhost:8080`, then open <http://localhost:8080/>.
- For a full Apache deployment, review and run `INSTALL.sh` and `WEBSERVER_INSTALL.sh`.

## Desktop app

The `tauri/` folder contains an experimental Tauri wrapper that packages the PHP application as a native desktop app (Windows first). Build notes are in `tauri/PROJECT_SUMMARY.md` and `tauri/BUILD_INSTRUCTIONS.md`.

## License

MIT — Copyright (c) 2024 Radius1k. See [LICENSE](LICENSE).
