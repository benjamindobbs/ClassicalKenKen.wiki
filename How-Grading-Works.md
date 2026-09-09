# How Grading Works

This page explains **exactly** how a daily-practice grade is calculated when you push grades to
PowerSchool (or export a CSV). Read it before your first real grade push. Work-Based Learning grades
work differently and are covered separately — see [below](#work-based-learning-grades) and the
[Work-Based Learning Guide](Work-Based-Learning-Guide).

Grades are computed **on demand** for a **class** and a **date range** ("the window"). Nothing is
stored — the number is recomputed every time you push or export.

---

## The three settings

Set once, in **Classes → Gradebook Settings** (they apply to all your classes):

| Setting | Symbol below | Meaning |
|---|---|---|
| **Assignment Max Score** | `MAX` | Point value of a full-credit assignment. |
| **Completion Score** (%) | `COMPLETION%` | The floor, as a percent of `MAX`, for a student who **met the requirement**. |
| **No Submission Score** (%) | `NOSUB%` | The floor, as a percent of `MAX`, for a student who did **some but not enough**, plus the **exact** grade for a student who did **nothing** or **isn't linked**. |

---

## The formula

For each linked, enrolled student the server computes:

1. **`actual`** — the number of that student's **qualifying submissions** in the window that are
   **attributed to this class** (see [what counts](#what-counts-as-a-qualifying-submission) and
   [multiple classes](#students-in-more-than-one-class)).

2. **`required`** — the class's **per-day count** for the required activity, **prorated down** if the
   student wasn't enrolled for the whole window (see [proration](#enrollment-dates--proration)).
   Never rounded below 1.

   > ⚠️ **Important:** `required` is the **per-day count**, not per-day × number-of-days. A class set
   > to "SAT English 2 / day" produces `required = 2` whether the window is 1 day or 3 weeks. In
   > practice this makes a grade push a **participation check over the window** ("did they do at least
   > the daily amount"), not a day-by-day audit. If you want tighter enforcement, push **shorter
   > windows** — one assignment per day, or per few days. The student-facing daily pill still tracks
   > the true per-day target.

3. **`grade`:**

   ```
   if actual == 0:
       grade = round(MAX * NOSUB%   / 100)          # did nothing
   else:
       ratio = actual / required
       grade = round(ratio * MAX)
       if actual >= required:
           grade = max(grade, round(MAX * COMPLETION% / 100))   # met it: floor at completion
       else:
           grade = max(grade, round(MAX * NOSUB%   / 100))      # partial: floor at no-submission
   grade = min(grade, MAX)                            # never above max
   ```

So: meeting the requirement earns at least the Completion Score. Doing nothing earns exactly the No
Submission Score. Doing *some* work lands on the `actual / required` fraction of `MAX`, but never
below the No Submission Score.

---

## What counts as a "qualifying submission"

| Required activity | A submission counts when… |
|---|---|
| **KenKen** | its score is **≥ the student's all-time average KenKen score**. (The bar is the student's own global average; the count is limited to this class.) |
| **SAT Math** | the answer was **correct**. |
| **SAT English** | the answer was **correct**. |

If the class requires **more than one** activity, `required` and `actual` are the **sums** across
those activities. In **"either" mode** (no activity checked), `required` and `actual` are the
**larger** of the KenKen and SAT English figures — doing one well is enough.

---

## The window (date range)

You choose **From** and **End** dates when you push or export. The window is **inclusive of both
ends**.

- Submission timestamps are compared against the window as `From 00:00` to `End 23:59`.
- The **number of days** in the window matters for proration (below). By default it's the plain
  calendar day count — but see the next section.

---

## Section meeting exceptions (school days vs. calendar days)

If you have **pulled PowerSchool attendance** for the class (via the extension's **Sync Attendance
from PS** — see [The DobbsCore Extension](The-DobbsCore-Extension#pull-ps-attendance)), the platform
knows **which dates the section actually met**. Proration then counts **meeting days**, not calendar
days:

- A window of Mon–Fri that includes a holiday the section didn't meet counts as **4 meeting days**,
  not 5.
- Weekends inside a window never count.
- A student's enrolled slice of the window is likewise measured in meeting days.

If you have **not** pulled attendance for the class, proration falls back to **plain calendar days**,
exactly as it always did. Pulling attendance only ever makes proration *more* accurate; it never
changes a grade for a student who was enrolled the whole window with no missed section days.

> This is the "section meeting exceptions" mechanism. It uses the section's own attendance record as
> its calendar, so a section that meets every other day, or on a rotating block schedule, is counted
> correctly once its attendance is pulled.

---

## Enrollment dates & proration

Each roster row has an **Enrolled** date and (if withdrawn) an exit date. These clamp the student's
graded slice of the window:

- **effective start** = the later of {window start, enrolled date}
- **effective end** = the earlier of {window end, exit date}

Then:

- If the effective slice is **empty** (the student's enrollment doesn't overlap the window at all) →
  the student is **exempt**. No score row is written for them at all — they simply don't appear in
  the push.
- Otherwise `required` is prorated:

  ```
  required = max(1, round( perDayCount × enrolledDays ÷ windowDays ))
  ```

  where `enrolledDays` and `windowDays` are both meeting-day counts if attendance is pulled, else
  calendar-day counts. A student enrolled for the whole window has `enrolledDays == windowDays`, so
  `required` is not reduced. Proration only ever **lowers** the bar for a late arrival or early
  leaver — it never raises it.

A **blank** Enrolled date means "enrolled since before we tracked dates" and is treated as the whole
window.

**Re-sync Roster** stamps these dates from PowerSchool automatically. You can also edit them by hand
on the roster.

---

## Absences

The daily-practice grade is based on the class's **meeting days** and the student's **enrollment
span** — **not** on that individual student's personal attendance. An individual student's absence on
a meeting day is **not** automatically excused from a daily-practice grade.

If you need to excuse specific individual absences from a daily-practice assignment, either:

- push a **narrower window** that excludes those dates, or
- adjust the affected students' scores in PowerSchool after the push.

Per-student attendance **does** feed grading in one place: **Work-Based Learning Work Event** scores
blend in the student's attendance ratio for that job's window (see [below](#work-based-learning-grades)).

---

## Unlinked students

A roster student who has **not** been linked to a signed-in app account receives **exactly the No
Submission Score**, marked "unlinked" in the push. Their work — if any — has nowhere to attach.
Fix by having them sign in once and running **Link Accounts** (see
[Managing Classes & Rosters](Managing-Classes-and-Rosters#linking-students-to-their-accounts)).

---

## Students in more than one class

A submission is attributed to the **one class the student chose** in the practice app's class menu
when they did it. A grade push for Class A counts only submissions attributed to Class A.

- Existing submissions from before this feature were **automatically assigned** to a student's class
  **if they are in exactly one class**. Nothing changes for single-class students.
- For students who were **already in two or more classes** before the change, their older
  submissions aren't attributed to any class and won't count. Their first grade push after the
  change may need a one-time manual adjustment.

See [Daily Practice & Assignments](Daily-Practice-and-Assignments#students-in-more-than-one-class).

---

## Worked examples

Assume **`MAX = 100`, `COMPLETION% = 100`, `NOSUB% = 0`** unless noted. Class requires **SAT English,
2 / day**. Window is **Mon Sep 1 – Fri Sep 12** (two school weeks).

### 1. Full-time student, met the bar

Enrolled the whole window. Got **9 correct** SAT English answers, all attributed to this class.

- `required = 2` (whole window, no proration)
- `actual = 9`
- `9 ≥ 2` → `grade = min(100, max(round(9/2 × 100), 100)) =` **100**

### 2. Full-time student, did a little

Enrolled the whole window. Got **1 correct** answer.

- `required = 2`, `actual = 1`
- `1 < 2` → `grade = max(round(1/2 × 100), 0) =` **50**

### 3. Full-time student, did nothing

- `actual = 0` → `grade = round(100 × 0/100) =` **0** (the No Submission Score)

### 4. Late arrival

Joined **Wed Sep 10** (enrolled date set by Re-sync Roster). Window is 10 school days; the student
was enrolled for 3 of them. Got **2 correct** answers after joining.

- `required = max(1, round(2 × 3 ÷ 10)) = max(1, 1) = 1`
- `actual = 2`
- `2 ≥ 1` → **100**

### 5. No overlap

A student who withdrew **Aug 29**, before the window started. Effective slice is empty → **exempt**,
no score pushed.

### 6. With a No Submission floor

Same as example 2, but `NOSUB% = 50`. `actual = 1`, `required = 2`, raw `round(1/2 × 100) = 50`,
floored at `max(50, 50) =` **50**. A student who did *nothing* would also get **50** here.

### 7. Holiday in the window (attendance pulled)

Window Mon–Fri (5 calendar days) but the section didn't meet Wednesday (a holiday) and attendance was
pulled. `windowDays = 4`. A student who joined Thursday was enrolled for 1 meeting day:
`required = max(1, round(2 × 1 ÷ 4)) = 1`.

---

## Practical guidance

- **Want day-by-day accountability?** Push **short windows** — daily or every few days — so
  `required` (the per-day count) actually reflects the period being graded.
- **Don't want zeros?** Raise **No Submission Score** (e.g. to 50).
- **Want "did the work" = full credit?** Keep **Completion Score** at 100.
- **Pull attendance** before grading any window that spans a holiday, a break, or a non-daily
  schedule, so proration for late arrivals is measured in real meeting days.
- **Link accounts** right before a push so nobody is scored "unlinked" by mistake.

---

## Work-Based Learning grades

WBL pushes are separate assignments with their own rules — always completion- or tier-based, never a
partial fraction:

| Item | Score |
|---|---|
| **Skill** (formative) | `100` if the student has satisfied it; otherwise `0` if the skill's sync state is **Due**, or **blank** if **In Progress**, or the skill isn't synced at all if **Not Started**. |
| **Credential** (summative) | `100` if earned; same Due/In Progress/Not Started rules. A credential earned in another class or a prior year is left **blank** here. |
| **Work Event** | The Holistic Call tier's configured percentage of the Work Event max points — **blended 80/20 with the student's attendance ratio** for that job's date span, *when attendance has been pulled* for the section. Only participants with a Holistic Call are scored; others aren't on the assignment. |
| **Habits of Work** (5 soft skills) | Not counted toward the traditional final grade. Dispositional skills score from a cumulative rating average over the marking period; transfer skills from verified transfer-claim scores, and only sync once a student reaches Phase 2. |

Details and formulas: [Work-Based Learning Guide](Work-Based-Learning-Guide) and
[Grading Algorithms](Grading-Algorithms#work-based-learning).

---

## Habits of Work (non-WBL classes)

Classes **not** in a WBL program get a separate [Habits of Work](Habits-of-Work) Do Now / Exit Slip
flow. Its grades are their own PowerSchool assignments, pushed from the extension's **Sync Habits of
Work** button, and **never count toward the traditional final grade**.

| Item | Score |
|---|---|
| **`HoW <Category> — Weekly`** (Gravitas / Dignitas / Pietas) | The mean of your 1–4 ratings for that category's exit slips in the chosen ISO week, put on a 0–100 scale (`rating × 25`) and scaled to the assignment's max points. |
| **`HoW <Category> — Standing`** | The mean of that student's last up to three weekly category scores, up to and including the chosen week. |

Voided and unrated exit slips are ignored. There is **no zero-fill for absences** — non-WBL classes
pull no attendance. A student with nothing rated in range is left **blank**. Six assignments total
(3 categories × weekly + standing); re-running for the same week updates them in place.

Formula: [Grading Algorithms](Grading-Algorithms#habits-of-work-non-wbl-classes).