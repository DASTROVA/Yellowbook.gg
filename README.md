# YELLOWBOOK.GG — Expanded SAT Study Workspace

A mobile-first HTML/CSS/vanilla JavaScript SAT + English study platform designed for SPCK Editor.

## Features
- Expanded curriculum mapped across SAT Math and Reading & Writing domains
- Independent skill lesson pages with strategies, formulas/examples, and common mistakes
- Original SAT-style MCQ and numeric SPR practice questions with hints and explanations
- Subject/domain/difficulty/question-type filters and custom practice sets
- Timed practice with countdown, question navigator, mark-for-review, answer tracking, option elimination, and result review
- Floating, draggable, resizable Desmos Graphing Calculator panel inside the test experience
- Local mistake book, bookmarks, answer history, accuracy, and theme preference
- Expanded English vocabulary library with Uzbek translations, definitions, examples, search, and browser pronunciation
- Personal scratchpad and formula reference
- Responsive mobile-first layout, dark mode, SVG favicon, PWA manifest

## SPCK setup
1. Extract the ZIP.
2. Open the `YELLOWBOOK.GG` folder in SPCK Editor.
3. Launch `index.html` with SPCK Preview / local server.
4. Keep `data/content.json` and `data/vocabulary.json` in the `data` folder.

The app uses `fetch()` to load JSON, so use a local preview server rather than opening the file directly as `file://`.

## Desmos
The test screen opens an embedded Desmos Graphing Calculator in a floating panel that can be moved and resized. The integration uses the Desmos Graphing Calculator API and requires internet access. The included API key is the public demo key shown in Desmos documentation; for a production deployment, obtain and configure your own key at https://www.desmos.com/my-api. Desmos account sign-in is controlled by Desmos; YELLOWBOOK does not collect Desmos passwords.

## Data and privacy
Study activity and scratchpad data are stored locally in browser LocalStorage. They do not sync across devices. Clear browser storage only if you intend to reset local progress.

## Content note
This package includes original practice content, not copied Greenbook or College Board questions. It is not affiliated with Greenbook, College Board, or Desmos. The bank is expanded but still not a complete 30–80-question bank for every individual subtopic, and it is not an official full-length SAT exam.

## Firebase
Firebase Hosting configuration is provided as a deployment starting point. Firestore rules deny all access by default. No Firebase account synchronization is enabled until you configure authentication and secure per-user database rules.


## Official SAT question sources

College Board publishes thousands of official SAT questions in its Student Question Bank. Access may require a College Board account: https://satsuite.collegeboard.org/practice/student-question-bank. Official full-length practice tests are available at https://satsuite.collegeboard.org/practice/practice-tests/paper and digital practice through Bluebook at https://satsuite.collegeboard.org/practice/practice-tests/bluebook. Do not label independently authored practice questions as previously administered official SAT questions.
