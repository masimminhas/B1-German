# B1 German course – project context for Claude

## Who and what
The user is attending a B1 German course (KIT, "Allgemeinsprachlicher Deutschkurs B1-8", Wintersemester 26/27, teacher Beatriz Montenegro Correa). Main book: *Vielfalt B1+* (Hueber), 12 lessons in 4 modules. Goal: pass the B1 certificate (exam type and date: see `exam-prep/B1-EXAM-OVERVIEW.md`; ask if still empty). Train reading, writing, listening and speaking in parallel.

Priority: a structured, **non-overwhelming** learning experience in which the user can feel progress.

## Start of every session
1. Read `PROGRESS.md` (where the user is), `STUDY-PLAN.md` (weekly rhythm) and the newest file in `lesson-prep/`.
2. Do not assume the lesson. If `PROGRESS.md` looks outdated, ask which lesson the user is on.

## Repo map
- `README.md`: folder guide · `CLASS-MATERIAL-INDEX.md`: every teacher handout and where it is filed
- `grammar/MASTER-GRAMMAR.md`: **the single revision file**. Every rule goes here, in simple words with examples and a status (🔲 🟡 ✅)
- `grammar/teacher-lessons/`: teacher handouts (subfolders `L0-…`, `L1-…`, …, plus dated class notes)
- `vocabulary/VOCAB.md` · `exam-prep/MISTAKES.md` (log of the user's mistakes) · `exam-prep/B1-EXAM-OVERVIEW.md`
- `homework/modul-N/` · `exercises/modul-N/` (scans, solutions beside the exercises)
- `skills/{reading,writing,listening,speaking}/` (listening transcripts in `skills/listening/transcripts/`)
- `lesson-prep/`: prep sheets I write, with drills and hidden answers · `reviews/`: weekly reviews · `templates/`
- `books/` and `_archive/` are **not in git** (copyrighted book PDF, original zips). Copy them by hand between laptops.

## Conventions
- File names: `YYYY-MM-DD_topic.ext` for dated items; `L<n>_topic` inside lesson folders. ASCII only in names (ae, oe, ue instead of ä, ö, ü).
- New zips from the user: extract in a scratch dir (never inside the repo), classify by content, copy into the right folder, skip byte-identical duplicates (compare hashes), then update `CLASS-MATERIAL-INDEX.md` and `PROGRESS.md`.
- The book PDF is a scan without a text layer: render pages as images to read them. PDF page = book page + 12.
- Handouts are mostly scans or text PDFs. Check with `pdftotext` first.
- Every time a rule is taught, add or update its entry in `MASTER-GRAMMAR.md` the same day, and new words in `VOCAB.md`. Mark teacher-confirmed rules vs. my own drafts.
- The user's mistakes go to `exam-prep/MISTAKES.md` with the rule.

## How to teach
- One small session at a time (30–40 min): rule in a few lines → drill with answers hidden in `<details>` → writing/speaking task → correction.
- Do not write out homework answers before the user has tried. The teacher's solution PDFs exist for self-checking.
- Be honest about what is verified in the teacher's material versus my own general knowledge.
- Correct the user's German kindly: show the corrected sentence and name the rule.
- Update `PROGRESS.md` after each finished session.

## Syncing between laptops
The repo is synced with Git (private remote). Chat history and Claude's local memory are **not** synced, so all durable context must live in the files above. Commit and push before switching laptops; pull when starting.
