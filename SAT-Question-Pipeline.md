# SAT Question Pipeline

How questions get into the platform, and how the adaptive engine decides what to serve.

---

## Source

Questions come from the **College Board SAT Suite Question Bank** — the official practice-question
export. Each exported PDF block carries: `Question ID`, `Assessment`, `Test`, `Domain`, `Skill`,
`Difficulty` (Easy/Medium/Hard), the question text, four choices, the correct letter, and a rationale.

Three assessments, six banks (all static JSON under `SAT-Questions/`, fetched directly by the
browser):

| Assessment | English bank | Math bank |
|---|---|---|
| SAT | `SAT-English-Questions.json` | `SAT-Math-Questions.json` |
| PSAT/NMSQT & PSAT 10 | `PSAT-English-Questions.json` | `PSAT-Math-Questions.json` |
| PSAT 8/9 | `PSAT89-English-Questions.json` | `PSAT89-Math-Questions.json` |

Each record: `{ ID, Question, A, B, C, D, Answer, Rationale, Difficulty, Test, Assessment, Domain,
Skill, image? }`. Math records that need a figure get `"image": "math-images/<ID>.png"`.

---

## Extraction scripts (`SAT-Questions/*.py`)

### `extract_questions.py` — English / Reading & Writing

The R&W PDFs have a real text layer. Parsed with **`pdfplumber`**.

- Splits the full text on `Question ID:` markers into per-question blocks.
- `parse_metadata` finds the 2-row metadata table (header row + values row) and pulls Difficulty
  (always last), Test, Domain (matched against the known SAT/PSAT domain names), Skill (the text
  between Domain and Difficulty), and Assessment.
- `parse_choices` walks `A … B … C … D` lines, accumulating multi-line choices.
- Question text is everything between the `Question` and `Answer` markers; rationale is everything
  after `Rationale`.
- `--assessment` overrides the label for PSAT exports where the PDF metadata is missing/wrong.
- Any question whose text mentions a visual keyword (`graph|chart|figure|table|diagram|image|plot|bar|
  pie|scatter|histogram`) is written to a `*_flagged.txt` list for manual screenshotting.

### `extract_math_questions.py` — Math

The Math PDFs have **no text layer** — every page is vector paths. So:

- Each page is rasterized at **200 DPI** with **PyMuPDF** (`fitz`) and run through **Tesseract OCR**
  (`pytesseract`, `--psm 3`).
- Same block/metadata/choice parsing as the English script, but with OCR-tolerant regexes (colons
  read as pipes, stray spaces in keywords, lowercase embedded choice letters like `c.` / `d.`).
- Domain and Skill strings are **fuzzy-matched** (`difflib.get_close_matches`) to a canonical list
  per domain, so OCR noise still lands on the right label.
- **Student-Produced-Response** (free-response, numeric answer, no ABCD) questions are detected and
  **skipped** — listed in `math_spr.txt`.
- A merged-choices post-process splits `"60 c. 700"` into `C: 700` when OCR runs choices together.
- Flags: `image-only-question`, `visual-keyword`, `merged-choices`, `incomplete-choices`,
  `missing-metadata`, `embedded-image`. Image-needing flags go to `math_flagged.txt` with page
  numbers.

### `extract_math_images.py`

Runs after the two above, using `SAT-Math-Questions.json` + `math_flagged.txt`. Per flagged question:

1. If the PDF page has an embedded raster image, save the largest one.
2. Otherwise (pure vector chart), use OCR word bounding boxes to find the `Answer` heading, then crop
   from near the top of the page down to just above it — capturing the question text and any figure.
   Falls back to the top 55% of the page.

Saves `math-images/<ID>.png` and adds `"image": …` to the JSON **in place**.

### `classify_domains.py`

Backfills `Domain`/`Skill` on questions the parsers couldn't tag, by keyword-matching the combined
question + rationale text against per-domain pattern sets. Overwrites the file in place.

### `patch_*.py`

Targeted one-offs applied to specific banks: `patch_ocr_choices.py`, `patch_merged_choices.py`,
`patch_math_flags.py`, `patch_assessment.py`. Not part of the normal flow — re-run only when
re-extracting.

### Re-extraction, end to end

```bash
pip install pdfplumber pymupdf pytesseract          # + a Tesseract binary for Math
python extract_questions.py <english.pdf> SAT-English-Questions.json --assessment SAT
python extract_math_questions.py <math.pdf> SAT-Math-Questions.json --assessment SAT
python extract_math_images.py --pdf <math.pdf> --json SAT-Math-Questions.json --flagged math_flagged.txt
python classify_domains.py SAT-Math-Questions.json
```

---

## Client load

`js/SATmain.js` / `js/SATmathmain.js`:

1. Resolve `assessmentType` from the selected class (`daily-progress?class_id=`), default `sat`.
2. `fetch` the matching bank.
3. Filter out `question_reports`-suspended IDs (`GET /api/questions/suspended`).
4. Bucket by domain into `questionTypes[0..3]`.
5. On a class switch, drop the cache (`questionTypes = null`) and reload — a different class may use a
   different bank.

Given a `{ domainIdx, skill, difficulty }` from `/next`, `pickQuestion` tries exact skill+difficulty,
then any difficulty for that skill, then difficulty only, then anything in the domain pool.

---

## Adaptive serving

`GET /api/sat/next` (and `/api/sat-math/next`). Constants: `ACCURACY_THRESHOLD = 0.70`,
`MIN_ATTEMPTS = 5`, difficulties `['Easy','Medium','Hard']`.

1. **Allowed domains** — from the one class in `?class_id=` (`sat_english_domains` / `sat_math_domains`
   on `classes`, CSV of 0–3). No `class_id`, or `NULL` column ⇒ all four. If the resolved set is
   empty, return a random allowed domain at Easy.

2. **Recency window** — a SQL `ROW_NUMBER() OVER (PARTITION BY domain_idx, skill, difficulty ORDER BY
   submitted_at DESC)` keeps the **last 25** attempts per `(domain, skill, difficulty)` for this
   `user_key`. **Global** — not filtered by `class_id`; a student's skill is the same person in every
   class.

3. **Accuracy map** — aggregate those rows into `{ "d|skill|diff": { attempts, correct, accuracy } }`.

4. **Candidates:**
   - Every allowed domain **never seen** → `{ domain, skill:'', difficulty:'Easy', weight: 1.0 }`.
   - Every seen `(domain, skill)` in an allowed domain:
     - **Target difficulty** by walking up the tiers: start Easy; advance to Medium only if the Easy
       tier has `attempts ≥ 5` **and** `accuracy > 0.70`; same bar Medium→Hard; stop at the first
       tier that fails the bar.
     - **Weight** = `max(0.05, 1 − accuracy_at_target)`. 0% → 1.0, 75% → 0.25, 100% → 0.05 (a floor,
       so mastered areas still resurface).

5. **Weighted random pick** — a random number in `[0, Σweights)` walked through the candidate list.
   Returns `{ domainIdx, skill, difficulty }`.

The engine never sees question content — it works purely from the attempt log. Difficulty is
therefore *requested*; the client falls back through `pickQuestion` if the bank has no exact match.

---

## Domain indices

**English (0–3):** Information and Ideas · Craft and Structure · Expression of Ideas · Standard
English Conventions.

**Math (0–3):** Algebra · Advanced Math · Problem-Solving and Data Analysis · Geometry and
Trigonometry.