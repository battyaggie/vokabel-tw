# Vokabel Trainer – UAS Technikum Wien: Project Brief

Owner: Mark Adams (teaches Technical English; works on this only through Claude, cannot program).
Keep this file up to date whenever something changes. When it gets too long, split it into blocks and move old parts to an archive file.

## What it is
A vocabulary trainer for Technical English students at FH Technikum Wien, plus a live class game for the lecturer.
- `public/index.html` – the **student app** (study modes, and a phone client to join a class race).
- `public/race.html` + `public/race-net.js` – the **lecturer / projector screen** for the live "Vocabulary Race" (the lecturer presses GO; students join with a 4-character code on their phones).
- `public/decks/vocab.csv` – the **vocabulary deck**. The programme dropdown, semesters and weeks are built from this file, so adding words = adding rows.

## Where it lives
- GitHub: battyaggie/vokabel-tw (public). Changes merged into `main` are published automatically by GitHub Actions.
- Hosting: Firebase Hosting, project `vocabtrainer-c1499` (almost certainly https://vocabtrainer-c1499.web.app – not yet confirmed). Firebase project is on the free Spark plan.
- Race data: Firestore in the same Firebase project (anonymous sign-in). Firestore rules are managed in the Firebase console, not in this repo.

## Deck format (`public/decks/vocab.csv`)
Columns: `english, german, definition, semester, week, programme`. `german` may be empty (the German-direction modes are then simply not offered for that word).

## History
- 2026-09-02/03: Project created; student app, vocabulary deck, class race (projector + phone), Firestore read-cost reductions.
- 2026-11-19: Repo tidied for Mac/PC use.
- 2026-12-10: Sample deck replaced by the real vocabulary from the 12 "Technical English Readers 2026_7" PDFs (TE_WS26_*): 2,136 words, 12 programmes, semester 1. Each reader has 3 units with 3 topics each, and every topic has a "Useful vocabulary" list of 20 words (9 lists per reader). Mark: three weeks of vocabulary, numbered as the course weeks: **Week 3 = Product Descriptions, Week 4 = Process Descriptions, Week 5 = Impact Analysis** (Mark's course weeks) (about 60 words per programme per week). Terms and definitions are English only (the readers contain no German). 25 repeated entries (inside the source lists, or between the lists of one week) were kept once; Mark is fine with that as long as the word is still in each programme.

## Programme codes in the readers
BBE Biomedical Engineering · BEE Renewable Energies · BEL Electronic Engineering · BHE Hydrogen Engineering · BIC Information and Communication Systems and Services · BIF Computer Science · BIW International Business and Engineering · BMB Mechanical Engineering · BMR Mechatronics and Robotics · BSE Sports Engineering and Ergonomics · BUB Sustainable Environmental and Bioprocess Engineering · BWI Business Informatics

## To do / ideas
- New live game: Kahoot-style multiple choice (definition shown, 4 answers, timed, faster correct answers earn more points).
- German translations for the words (the deck has an empty `german` column).
- Week labels currently say "Week N"; the unit names (Product / Process Descriptions, Impact Analysis) are not shown in the app.
