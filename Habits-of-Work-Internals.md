# Habits of Work Internals

The non-WBL **Do Now / Exit Slip** flow: a parallel, `class_id`-scoped system that deliberately
reuses none of the `wbl_*` tables or routes. Teacher-facing usage is in
[Habits of Work](Habits-of-Work).

- **Catalogue:** `server/how/catalog.js`
- **Routes:** `server/routes/how.js`, mounted at `/api/how` in `server/index.js`
- **Schema:** the `how_*` block in `server/db.js` (+ two columns on `classes`)
- **Extension:** `content.js` in [`benjamindobbs/DobbsCore`](https://github.com/benjamindobbs/DobbsCore)
  &mdash; `HOW_BTN_ID` button, `showHowSyncPanel`, `doHowSync`

Nothing here shares code with `server/routes/wbl.js` or `server/wbl/logic.js` beyond a few pure
date/roster helpers (`isoWeek`, `today`, `isDate`, `resolveStudent`, `normalizeStudentId`).

---

## The catalogue

`server/how/catalog.js` &mdash; a hard-coded constant, **not** teacher-authored. Three categories
by `code`: `gravitas`, `dignitas`, `pietas`. Each has `groups[]`, each group has `bullets[]` with a
`code` (`grav_*` / `dig_*` / `pie_*`) and display `text`.

Helpers: `isCategory`, `isBullet`, `categoryOf(bulletCode)`, `categoryName(code)`,
`bulletText(code)`. The PowerSchool sync aggregates per **category**, so a bullet code only ever
needs to resolve back to its category.

WBL keeps its own separate `wbl_soft_skills` vocabulary. The two never mix.

---

## Modes

A class runs in one of three modes, derived from two columns on `classes`:

| `how_cadence` | `how_weekly_log` | Mode | Do Now key (`how_do_nows.date`) |
|---|---|---|---|
| `daily` (default) | &mdash; (always 0) | `daily` | the calendar day |
| `weekly` | `0` | `weekly` | that week's **Monday** |
| `weekly` | `1` | `weekly_log` | that week's **Monday** |

`how_do_nows.cadence` **snapshots** the mode at creation time, so flipping the class setting never
re-interprets existing rows. `PATCH /api/how/classes/:classId/cadence` takes
`{ cadence: 'daily'|'weekly', weekly_log?: bool }`; `weekly_log` only bites when `cadence` is
`weekly`.

- **`daily`** &mdash; one Do Now per day; exactly one category + one bullet; one Exit Slip; teacher
  rates that one category.
- **`weekly`** &mdash; one Do Now per ISO week; one bullet in **each** of the 3 categories; one
  end-of-week Exit Slip (self-rating + evidence + improve per category); teacher rates all 3.
- **`weekly_log`** &mdash; like `weekly`, but the student adds dated evidence notes per category
  through the week, and the Exit Slip drops the per-category `evidence` field (stored as `''`).

Date helpers in `how.js`: `weekStart(dateStr)` &rarr; that week's Monday (UTC, Mon=1&hellip;Sun=7);
`addDays`; `periodKey(mode, date)` &rarr; the day itself, or its week Monday.

---

## Schema (`server/db.js`)

Additive; no backfill; safe on the live Fly volume. `PRAGMA foreign_keys = OFF`, so every
`REFERENCES` is documentation &mdash; but the **triggers still fire**.

| Table | Key columns | Notes |
|---|---|---|
| **how_do_nows** | `id`, `class_id`, `student_id`, `date`, `cadence`, `submitted_at`, `UNIQUE(class_id, student_id, date)` | One per student per class per **period** (`date` is the day, or the week's Monday). `cadence` snapshots the mode. |
| **how_do_now_skills** | `(do_now_id, category)` PK, `sub_bullet` | The chosen focus bullet(s): one row (daily) or three (weekly). `sub_bullet` must be a catalogue bullet of `category`. |
| **how_exit_slips** | `id`, `do_now_id` `UNIQUE`, `class_id`, `student_id`, `date`, `submitted_at` | One per Do Now. **Immutable** &mdash; trigger blocks `UPDATE`. |
| **how_exit_slip_skills** | `(exit_slip_id, category)` PK, `goal_rating` 1&ndash;4, `evidence`, `improve` | The student's own reflection per category. `evidence` is `''` in `weekly_log`. Immutable (trigger). |
| **how_exit_slip_ratings** | `(exit_slip_id, category)` PK, `rating` 1&ndash;4, `rated_by`, `note`, `rated_at` | The teacher's verdict per category. **Editable** &mdash; upsert (`ON CONFLICT&hellip;DO UPDATE`). This is what feeds the PS sync. |
| **how_exit_slip_voids** | `exit_slip_id` PK, `reason`, `voided_by`, `voided_at` | Junk escape hatch &mdash; voids the **whole** slip. The slip is never mutated; a voided slip drops out of the PS aggregate. `DELETE` = undo. |
| **how_evidence_entries** | `id`, `do_now_id`, `category`, `date`, `note`, `created_at` | `weekly_log` only. Append-only (trigger blocks `UPDATE`). `date` is clamped server-side to the Do Now's Mon&ndash;Sun week. |
| **how_sync** | `(class_id, category, kind)` PK, `ps_assignment_id`, `ps_assignmentsection_id` | `kind` &isin; `weekly` / `standing`. PS assignment IDs the extension created/reused &mdash; the server never talks to PowerSchool. Mirrors `wbl_habits_sync`. |

New columns on **classes**: `how_cadence TEXT NOT NULL DEFAULT 'daily'`,
`how_weekly_log INTEGER NOT NULL DEFAULT 0` (guarded `ALTER TABLE`, no backfill).

Triggers: `trg_how_exit_slip_no_update`, `trg_how_exit_slip_skills_no_update`,
`trg_how_evidence_no_update` &mdash; all `BEFORE UPDATE &hellip; RAISE(ABORT, &hellip;)`. `DELETE`
stays permitted (records-retention purges; auditable by absence), matching `wbl_exit_slips`.

> **Pre-release guard.** The first cut of this feature shipped a flatter schema (category / rating
> columns directly on `how_do_nows` / `how_exit_slips`). `db.js` checks `PRAGMA table_info` and, if
> a dev DB still has that shape, **drops and rebuilds** the `how_*` tables. Nothing was ever
> committed or deployed on the old shape, so there is no production data to lose.

---

## Routes (`/api/how`)

Teacher routes gate on `requireTeacher`; student `/me/*` routes on `requireAuth`. Teacher routes
resolve ownership through `ownedNonWblClass()` &mdash; the teacher owns the class **and** it has no
`wbl_class_programs` row (else `409 class_is_wbl`).

### Catalogue

| Method | Path | Notes |
|---|---|---|
| GET | `/catalog` | `{ categories }` &mdash; the full framework. Either role. |

### Student (`requireAuth`)

| Method | Path | Notes |
|---|---|---|
| GET | `/me/classes` | Non-WBL classes the student is actively enrolled in, each with its `cadence`. |
| GET | `/me/day?class_id=&date=` | This period's Do Now, its Exit Slip, and (in `weekly_log`) the evidence log. `period` = `day`/`week`; includes `week_start`/`week_end`. |
| POST | `/me/do-now` | `{ class_id, date?, skills:[{category, sub_bullet}] }`. Daily = exactly one category; weekly/weekly_log = one bullet in each of the 3. A flat `{ category, sub_bullet }` body is accepted for the 1-category case. One per class per period (`409 already_started`). |
| POST | `/me/evidence` | `weekly_log` only. `{ do_now_id, category, note, date? }`. Append-only; `date` clamped to the Do Now's week; `409 week_closed` once the Exit Slip is in. |
| POST | `/me/exit-slip` | `{ do_now_id, skills:[{category, goal_rating, evidence, improve}] }`, one entry per category the Do Now picked. Flat 1-category body accepted. `evidence` optional in `weekly_log`. `409 already_submitted`. |
| GET | `/me/history?class_id=` | All the student's Do Nows for the class, each with self-ratings, teacher ratings, void reason, and evidence entries; category/bullet codes resolved to display text. |

### Teacher (`requireTeacher`)

| Method | Path | Notes |
|---|---|---|
| PATCH | `/classes/:classId/cadence` | `{ cadence, weekly_log? }`. Returns the resolved `mode`. |
| GET | `/classes/:classId/exit-slips?status=&q=&week=` | Review list. `status=pending` &rarr; not voided, not fully rated. `week` filters to that ISO week. In `weekly_log`, non-`pending` views also surface open weeks as `{ id:null, in_progress:true }` rows (no rating controls). |
| POST | `/exit-slips/:id/rate` | `{ category, rating }` **or** `{ ratings:[{category, rating, note?}] }`. Rating 1&ndash;4. Upsert &mdash; re-rating overwrites. |
| POST | `/exit-slips/:id/void` | `{ reason }`. `409 already_voided`. |
| DELETE | `/exit-slips/:id/void` | Undo a void. |
| GET | `/sync?class_id=&week=` | The aggregation payload consumed by the extension (below). |
| POST | `/sync/ids` | `{ class_id, assignments:[{category, kind, ps_assignment_id, ps_assignmentsection_id}] }` &mdash; stores what the extension created (upsert on `how_sync`). |

---

## Sync aggregation (`GET /api/how/sync`)

`week` is any `YYYY-MM-DD` inside the target ISO week (defaults to today). `wkStart` =
`weekStart(week)`, `wkEnd` = `wkStart + 6`.

1. Pull every teacher rating on a **non-voided** slip in the class dated `<= wkEnd`
   (`how_exit_slip_ratings` &#8904; `how_exit_slips`, `LEFT JOIN how_exit_slip_voids` where NULL).
   The **category comes from the rating row**, so a weekly slip naturally feeds all three category
   buckets and a daily slip feeds one.
2. Bucket by `(category | normalizedStudent)` &rarr; `Map(weekStart &rarr; { sum, n })`. Students no
   longer on the roster are skipped; ratings from weeks after `wkStart` are ignored (safety).
3. Per category, per rostered student:
   - **Weekly score** &mdash; if there's a bucket for `wkStart`: `round2(sum / n * 25)`.
   - **Standing score** &mdash; take the **last up to 3** week keys `<= wkStart` that have data,
     compute each week's `sum / n * 25`, and average those:
     `round2(mean(perWeekAverages))`.

`RATING_TO_PCT = 25` &mdash; the same `rating &times; 25` mapping WBL's `dispositionalScore` uses,
so a 1&ndash;4 rating lands on the 0&ndash;100 scale the extension scales against max points.

Response shape:

```jsonc
{
  "class_id", "class_name",
  "cadence": "daily" | "weekly" | "weekly_log",
  "week": "2026-W37", "week_start": "2026-09-08", "week_end": "2026-09-14",
  "students": [{ "student_id", "student_name" }],
  "categories": [{
    "category": "gravitas", "name": "Gravitas",
    "weekly":   { "ps_assignment_id", "ps_assignmentsection_id", "scores": [{ "student_id", "score" }] },
    "standing": { "ps_assignment_id", "ps_assignmentsection_id", "scores": [{ "student_id", "score" }] }
  }, ...]
}
```

A student absent from a category's `scores` array gets **no PowerSchool score row** &mdash; that's
"leave blank."

---

## The extension side

`content.js` shows the `HOW_BTN_ID` button (**"Sync Habits of Work"**) on a PowerSchool section
page when the section is registered in DobbsCore and its class has **no** WBL program.

`doHowSync(ctx, classId, f)`:

1. `GET /api/how/sync?class_id=&week=` for the aggregates; `GET /ws/xte/student` for the DCID map.
2. For each category &times; `{ weekly, standing }` (6 total): reuse the stored
   `ps_assignment_id` if it still resolves, else `POST /ws/xte/section/assignment` with
   **`iscountedinfinalgrade: false`**. Name pattern: `HoW <Category> — Weekly` /
   `HoW <Category> — Standing`.
3. `PUT /ws/xte/score` with each student's `score` (rows with no score are simply omitted).
4. `POST /api/how/sync/ids` with the 6 `{ category, kind, ps_assignment_id, ps_assignmentsection_id }`.

Cadence-agnostic: a `weekly` class produces the exact same payload shape as a `daily` one, so
nothing in the extension branches on it. Daily evidence-log entries are **never** synced &mdash;
only the teacher's ratings are.

See [Extension Integration](Extension-Integration) for the shared PS-API mechanics.
