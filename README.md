![Wortschatz: free German trainer, A1 to C2](banner.png)

# Wortschatz: Dein Weg zu C2

[![Live](https://img.shields.io/badge/Live-GitHub%20Pages-2a78d6)](https://jeelswami.github.io/wortschatz-trainer/)
![PWA](https://img.shields.io/badge/PWA-works%20offline-5a0fc8)
![Stack](https://img.shields.io/badge/Stack-single%20HTML%20file%2C%20no%20server-1baf7a)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)](LICENSE)

**Deployed at: [jeelswami.github.io/wortschatz-trainer](https://jeelswami.github.io/wortschatz-trainer/)**

A free, open-source German trainer for levels A1 to C2 that runs in your browser. It
needs no account or server and does no tracking. Your progress is stored in your
browser's local storage.

[Use it here](https://jeelswami.github.io/wortschatz-trainer/), or install it as an app
(it is a PWA). On Android: Chrome menu → *Install app*. On iPhone/iPad: Safari → Share →
*Add to Home Screen*. On desktop: click the install icon in the address bar. Once
installed it works fully **offline**.

## What's inside

| Tab | What it does |
|---|---|
| **Lernen** | Daily spaced-repetition session: due reviews + new cards from *your* level |
| **Wörterbuch** | Browse/search 1,150 cards; filter by level (A1–C2), word type and topic; add your own |
| **Grammatik** | A1→C2 grammar in 38 topics with tables, examples and common-mistake warnings |
| **Test** | Einstufungstest: 30 questions that place you between A1 and C2 and point you at your gaps |
| **Fortschritt** | Streak, mastery stats, per-level progress, backup export/import |
| **Fahrplan** | A phased long-term strategy to C1/C2 with tickable milestones |
| **Hilfe** | How everything works, incl. the science behind the method |

![A Lernen session: an A1 verb card showing sein, with reveal and hint buttons and the der/die/das gender-color legend](screenshot-lernen.png)

## The deck (1,150 cards, A1→C2)

- Nouns are color-coded by gender (der blue, die red, das green) and always shown with the plural.
- Verbs show three forms: *stiehlt · stahl · hat gestohlen*, the er/sie/es form of the Präsens, the Präteritum and the Perfekt with its auxiliary (haben or sein). With the infinitive, these forms give all six German tenses. The Hilfe tab shows how.
- Prepositions + case are part of the card (*sich bewerben um + Akk*), as are separable-prefix markers and register warnings.
- Chunks have their own cards: Funktionsverbgefüge (*in Kraft treten*), idioms (*die Kirche im Dorf lassen*) and exam connectors.
- Topic decks: Alltagsdeutsch (spoken German: *krass, Bock haben, Feierabend*), Studium (university life), Beruf (office & contracts), Forschung (academic German).
- Every card has a German example sentence with an English translation, and many carry mnemonic hooks (etymology, literal images).

## Levels & sources

Levels follow the CEFR. A1–B1 vocabulary and level assignments are aligned with the
official Goethe-Institut Wortlisten (linked below); B2–C2 follows Goethe/telc
exam-preparation conventions and frequency in edited German (quality press, academic
prose). All example sentences, definitions and mnemonics are original to this project,
and all content went through independent proofreading passes before release.

## The method (why it works)

Spaced repetition (spacing effect), active recall before flipping (testing effect),
production practice via the EN→DE mode (generation effect), gender colors and idiom
images (dual coding), collocation cards (chunking), and mixed sessions (interleaving).
Details and references in the app's Hilfe tab.

## Running locally

The app is one HTML file. The service worker is registered only on the hosted version. Clone and open:

```bash
git clone https://github.com/JeelSwami/wortschatz-trainer.git
open wortschatz-trainer/index.html
```

## Contributing

Found a wrong article, plural, verb form, or an unnatural example? Open an issue or PR.
Correctness is the purpose of the deck. New cards are welcome if they follow the card format
(gender + plural for nouns, three forms + auxiliary for verbs, preposition + case,
example sentence with translation).

## Acknowledgements & references

- Goethe-Institut: the official [A1](https://www.goethe.de/pro/relaunch/prf/de/A1_SD1_Wortliste_02.pdf), [A2](https://www.goethe.de/pro/relaunch/prf/en/Goethe-Zertifikat_A2_Wortliste.pdf) and [B1](https://www.goethe.de/pro/relaunch/prf/de/Goethe-Zertifikat_B1_Wortliste.pdf) Wortlisten (the B1 list jointly with ÖSD and Universität Freiburg/Schweiz) were used to verify level assignments. A telc course vocabulary list served as cross-reference. This project is not affiliated with or endorsed by the Goethe-Institut, ÖSD or telc gGmbH.
- Language standards: genders, plurals, verb forms and orthography follow Duden conventions. All example sentences, definitions and mnemonics are original; no textbook or dictionary content is reproduced.
- Learning science: Ebbinghaus, *Über das Gedächtnis* (1885); Roediger & Karpicke, "Test-Enhanced Learning", *Psychological Science* (2006); Cepeda et al., "Distributed Practice in Verbal Recall Tasks", *Psychological Bulletin* (2006); Paivio's dual-coding theory. The scheduler is a simplified SM-2 variant (Woźniak/SuperMemo), in the tradition of Leitner's box system.
- Curriculum shape: follows the CEFR (Council of Europe); topic coverage informed by modern German coursebook curricula.
- Tooling: designed and developed with the assistance of Claude (Anthropic). Every generated card, grammar topic and test question was proofread and its answers verified before release.

## Privacy & ethics

The app uses no account, cookies, analytics or tracking. All data stays in your browser's
local storage. The placement test is a self-assessment aid. For an
official CEFR certificate, take a Goethe, telc or ÖSD exam.

## License & credit

**© Jeel Swami · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)**

Free for personal study, tutoring and classroom use. You may share and adapt it
with credit to Jeel Swami and a link to this repository. Commercial use (selling,
paid bundles, ad-supported redistribution) requires written permission. For commercial licensing, open an issue or contact
[@JeelSwami](https://github.com/JeelSwami).
