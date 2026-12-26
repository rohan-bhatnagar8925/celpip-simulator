# CELPIP practice simulator (unofficial)

Free, timed practice for the CELPIP-General English test. It runs in a web browser, with nothing to install and no account.

**[Try it here](https://rohan-bhatnagar8925.github.io/celpip-simulator/)**

![Timed Reading screen with a text on the left and questions on the right](docs/reading.png)

> A learning project, not a product. It is not for sale, and it is not made, approved or endorsed by Paragon Testing Enterprises, which owns the CELPIP name. The questions are original practice material, not real test questions. Every level shown is an estimate.

## Why I built it

I was preparing for the test myself. I needed realistic timing, plenty of practice and feedback on my mistakes, so I described the tool I wanted and built it with Claude, an AI assistant.

## Who it can help

- People preparing for CELPIP for immigration, work or study
- Anyone who cannot pay for a course or for many practice tests
- Teachers and community groups who want free practice material
- Product people who are curious about building with AI

## What it does

| Section | What you get |
| --- | --- |
| Listening and Reading | 6 complete mock tests, 38 questions in each section, with an explanation for every answer |
| Writing | 26 sets of two tasks, with a timer and a word count |
| Speaking | 26 sets of eight tasks, with preparation and recording timers |
| Guided help | Heavy texts in small pieces, and a writing plan beside the page |
| Notes | Short strategy notes, speaking and writing scripts, and a nine-day plan |

Answers and progress stay in your own browser. The site has no server and no tracking code. It loads its font from Google Fonts, and your browser may use an online voice to read the listening scripts.

## What needs AI

The simulator was first made to run inside Claude, where AI can also:

- estimate a level for Writing and Speaking, and correct the text
- write Listening and Reading for Mocks 7 to 26, then check its own answer key

These features are in the code but switched off on the public site.

## How it was made

| Me | Claude |
| --- | --- |
| The problem, the user and the goal | The code |
| Requirements and priorities | The practice texts, questions and notes |
| Feedback from preparing for the test | Automated checks of the questions and screens |

## Known limits

- Level estimates have not been compared with official results.
- Some Listening times and the lower Listening bands are approximate.
- Voices depend on your browser, so Listening sounds less natural than the real test.
- The practice content was written by AI and may contain mistakes. Please [report them](https://github.com/rohan-bhatnagar8925/celpip-simulator/issues).

## Run it on your computer

1. Press **Code**, then **Download ZIP**, and unzip it.
2. Open `index.html` in Chrome or Edge.

| File | Purpose |
| --- | --- |
| `index.html` | The page and its styles |
| `app.js` | Screens, timers, audio, recording and saved progress |
| `core.js` | Test structure, scoring bands, checks and AI prompts |
| `data/` | Tests, writing and speaking tasks, pictures and notes |

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE.md). You may use, study, change and share it for any non-commercial purpose. You may not sell it.

Required Notice: Copyright 2026 Rohan Bhatnagar (https://github.com/rohan-bhatnagar8925/celpip-simulator)