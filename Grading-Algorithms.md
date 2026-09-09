# Grading Algorithms

Exact formulas. The teacher-facing version with worked examples is
[How Grading Works](How-Grading-Works).

---

## KenKen: per-game score

`js/kenken.js`, on completion:

```
unsolved = size*size - hintsGiven
score    = round( ( unsolved / guesses  +  2.5 * unsolved / time ) * size * 10 )
score    = min( score, round( nextRankThreshold * 1.3 ) )
```

- `size` — grid side length (`floor(rank) + 2`, capped at 9).
- `guesses` — number entries the player made.
- `time` — seconds elapsed.
- The cap keeps one lucky puzzle from vaulting a student past a rank.

Posted to `POST /api/kenken/score` as `{ score, size, class_id }`.

## KenKen: rank

`server/rankTable.js`. `LEVEL_STARTS = [0, 50, 84, 116, 144, 168, 188]` (must match `js/kenken.js`).

```
avg   = AVG(score) over all of the student's kenken_scores    # all-time, all classes
level = highest i where avg >= LEVEL_STARTS[i-1]              # 1..7
# interpolate within the level:
start = LEVEL_STARTS[level-1]; end = LEVEL_STARTS[level]
rank  = level + clamp( (avg - start) / (end - start), 0, 1 )
```

`grid = floor(rank) + 2` (max 9). Sub-rank (fractional part) sets hint count:

| Sub-rank | Hints |
|---|---|
| 0.0–0.1 | `floor(cells / 3)` |
| 0.1–0.3 | `floor(cells / 4)` |
| 0.3–0.5 | `floor(cells / 5)` |
| 0.5–0.8 | `floor(cells / 6)` |
| 0.8–1.0 | `floor(cells / 7)` |
| rank ≥ 7 | 0 |

---

## Daily-practice grade (`GET /api/teacher/grades`)

`server/routes/teacher.js`. Inputs: `class_id`, `start`, `end`.

### Per class

```
settings   = gradebook_settings[teacher]            # or {100, 100, 0}
MAX        = settings.assignment_max_score
NOSUB      = round(MAX * settings.no_submission_score_pct / 100)
COMPLETION = round(MAX * settings.completion_score_pct / 100)

meetDates  = SELECT DISTINCT date FROM wbl_attendance
             WHERE class_id = ? AND date BETWEEN start AND end
windowDays = meetDates.length  ||  dayCount(start, end)
```

`dayCount(a,b) = round((Date.parse(b+'T00:00:00') - Date.parse(a+'T00:00:00')) / 86400000) + 1`
— inclusive.

If any attendance has been pulled for the class, `windowDays` is **meeting days**; otherwise it's
**calendar days**.

### Per student

```
effStart = max(start, enrolled_on || start)
effEnd   = min(end,   exited_on   || end)
if effStart > effEnd:  → { grade: null, exempt: true }   # no score row emitted

enrolledMeetDays = count of meetDates within [effStart, effEnd]
enrolledDays = meetDates.length
             ? (enrolledMeetDays || dayCount(effStart, effEnd))   # calendar fallback for a narrow slice
             : dayCount(effStart, effEnd)

prorate(r) = enrolledDays < windowDays
           ? max(1, round(r * enrolledDays / windowDays))
           : r

if !user_key:  → { grade: NOSUB, unlinked: true }        # not linked to an app account

sMs = effStart 00:00:00 (local) ; eMs = effEnd 23:59:59 (local)

threshold    = AVG(score) over ALL of the student's kenken_scores      # all-time, all classes
kenkenCount  = COUNT kenken_scores  WHERE user_key AND submitted_at∈[sMs,eMs] AND score >= threshold AND class_id = :class_id
satCount     = COUNT sat_scores     WHERE user_key AND submitted_at∈[sMs,eMs]                        AND class_id = :class_id
satMathCount = COUNT sat_math_scores WHERE user_key AND submitted_at∈[sMs,eMs]                        AND class_id = :class_id
```

> **Note:** the `class_id = :class_id` clause means only submissions the student attributed to this
> class count. A one-time migration backfilled `class_id` for students in exactly one class.

```
ra = classes.required_activity
kenken      → baseRequired = required_kenken_count           ; actual = kenkenCount
sat         → baseRequired = required_sat_count              ; actual = satCount
sat-math    → baseRequired = required_sat_math_count         ; actual = satMathCount
both        → baseRequired = req_kenken + req_sat            ; actual = kenkenCount + satCount
sat-both    → baseRequired = req_sat + req_sat_math          ; actual = satCount + satMathCount
kenken-math → baseRequired = req_kenken + req_sat_math       ; actual = kenkenCount + satMathCount
all         → baseRequired = req_kenken + req_sat + req_sat_math ; actual = sum of all three
either      → baseRequired = max(req_kenken, req_sat)        ; actual = max(kenkenCount, satCount)

required = prorate(baseRequired)          # NOT multiplied by day count — see below

if actual == 0:
    grade = NOSUB
else:
    grade = round(actual / required * MAX)
    grade = actual >= required ? max(grade, COMPLETION) : max(grade, NOSUB)
grade = min(grade, MAX)
```

### The `required` quirk

`required` is the raw **per-day** count (optionally prorated *down* for partial enrollment). It is
**not** `perDayCount × numberOfDays`. So over a multi-day window a grade push is effectively "did the
student do at least the daily amount, at all, in this window" — a participation check — rather than a
day-by-day audit. Push short windows for tighter enforcement. The student-facing `daily-progress`
pill uses `required_*_count` as a true per-day target, so the two views differ by design.

### Timezone note

`sMs`/`eMs` are built from local-midnight parsing (`new Date('YYYY-MM-DDT00:00:00')`), while
`submitted_at` is UTC epoch-ms. For a US-Eastern deployment this shifts the effective day boundary a
few hours; it only matters for submissions right at midnight on a window edge.

---

## Work-Based Learning

### Attendance ratio (`wbl/logic.js` → `attendanceRatio`)

Per meeting day in `[from, to]` for `(program, class, student)`:

| `wbl_attendance.code` | Contribution |
|---|---|
| `UNV` with a matching `wbl_called_outs` row | **dropped** — neither credit nor a counted day |
| `UNV` (no called-out) | 0 credit, 1 counted day |
| `UXT` | 0.5 credit, 1 counted day |
| anything else (blank = present, `EXT`, …) | 1 credit, 1 counted day |

`ratio = credit / counted`. Returns **`null`** (not 0) when there are no attendance rows in range —
callers use that to mean "nothing pulled yet."

### Work Event score

Per participant with a Holistic Call:

```
tierPct   = wbl_holistic_tier_points[program, call.tier].points_pct    # default 0/50/85/100
att       = attendanceRatio(program, class, student, participant.joined_on, participant.left_on || event.closed_on || today)
points_pct = att ? round(0.8 * tierPct + 0.2 * (att.ratio * 100), 2) : tierPct
score      = round( points_pct / 100 * workEventMaxPoints, 2 )
```

Participants without a Holistic Call aren't scored and aren't on the PowerSchool assignment.

### Credential progress (`credentialProgress`)

A **demonstration** of a skill counts only when it is `result = 'mastered'`, on a Work Event whose
Holistic Call reached the credential's `min_holistic_tier`, and demonstrations are counted across
**distinct** Work Events (one job = at most one demonstration per skill). A `wbl_skill_check` also
counts as one demonstration. A skill is **satisfied** when its demonstrations ≥
`required_demonstrations`; a **credential is earned** when every required skill is satisfied.

### Phase (`effectivePhase`, `recomputePhase`)

`computed_phase = 2` once the student has earned every credential in `wbl_phase2_prereqs`, else 1.
`effectivePhase = COALESCE(override_phase, computed_phase)`.

### Habits of Work — dispositional (`dispositionalScore`)

> This is the **WBL** dispositional score. The standalone non-WBL flow is a different calculation —
> see [Habits of Work (non-WBL classes)](#habits-of-work-non-wbl-classes) at the bottom of this page.

For `(program, class, student, softSkillCode, from, to)` — `from`/`to` are the PS marking-period
dates, clamped to the student's enrollment span:

- `dates = meetingDates(class, effFrom, effTo)`. No meeting days ⇒ **no score** (blank).
- For each meeting date:
  - No `wbl_do_nows` row that day → **0** (counts for all three dispositional codes).
  - Do Now exists but this code isn't among its `wbl_do_now_skills` picks → **excluded** (not a data
    point).
  - This code was picked, and a `wbl_exit_slips` row exists:
    - voided (`wbl_exit_slip_voids`) → **0**
    - no verification row → **excluded** (student-claimed, not yet reviewed)
    - latest verification has `rating` (0–4) → **`rating × 25`**
  - Picked but no Exit Slip row → **0**.
- Score = **average of the values that counted**. No countable days ⇒ blank.

### Habits of Work — transfer

`SUM(score) FROM wbl_transfer_claims WHERE verdict = 'verified'` per kind, capped at the shared max
points. **Only synced once at least one enrolled student in the class has `effectivePhase == 2`;**
Phase-1 students on that assignment are left blank.

### Sync state → PowerSchool score (`content.js`, DobbsCore extension)

| State | Earner | Non-earner |
|---|---|---|
| `not_started` | — item not synced at all | — |
| `in_progress` | 100 | blank (`null`, no score row) |
| `due` | 100 | 0 |

Auto-promotion: `GET /api/wbl/sync/progress` lazily flips any `not_started` credential/skill row to
`in_progress` when `hasSkillEvidence` finds any `mastered` assessment or `wbl_skill_check` for a
roster student.

---

## Habits of Work (non-WBL classes)

The standalone Do Now / Exit Slip flow for classes **not** in a WBL program
(`server/routes/how.js`, `GET /api/how/sync`). Unrelated to the WBL dispositional score above —
no attendance, no phase, no marking-period window; just the teacher's per-category ratings.
Teacher-facing: [Habits of Work](Habits-of-Work). Internals: [Habits of Work Internals](Habits-of-Work-Internals).

Inputs: a `class_id` and a `week` (any date inside the target ISO week; defaults to today).
`wkStart = weekStart(week)` (that week's Monday), `wkEnd = wkStart + 6`.

1. Pull every teacher rating (`how_exit_slip_ratings.rating`, 1–4) on a **non-voided** exit slip in
   the class dated `≤ wkEnd`. The category comes from the **rating row**, so a weekly slip feeds all
   three category buckets and a daily slip feeds one.
2. Bucket by `(category, normalizedStudent)` → `weekStart → { sum, n }`. Students no longer on the
   roster are dropped; ratings from weeks after `wkStart` are ignored.
3. Per category, per rostered student:

```
RATING_TO_PCT = 25                              # same rating × 25 mapping as WBL dispositional

weeklyScore   = round2( thisWeek.sum / thisWeek.n * 25 )        # only if the student has a bucket for wkStart

recentWeeks   = last ≤3 week keys ≤ wkStart that have data
standingScore = round2( mean( for each w in recentWeeks: w.sum / w.n * 25 ) )
```

- Voided and unrated slips never count. **No zero-fill** for absences — non-WBL classes pull no
  attendance.
- A student with no bucket for a category is simply **absent from that category's `scores` array** →
  no PowerSchool score row (blank).
- The extension scales each `score` (0–100) to the assignment's max points and writes it to a PS
  assignment flagged `iscountedinfinalgrade: false`. Six assignments per class: 3 categories ×
  `{ weekly, standing }`.
- Cadence-agnostic: a `daily`, `weekly`, or `weekly_log` class all produce the identical payload
  shape. Daily evidence-log entries are never part of the score.