# Habits of Work (non-WBL classes)

A lightweight **Do Now / Exit Slip** reflection flow for classes that are **not** part of a
Work-Based Learning program. Students set a behaviour goal, reflect on it, you rate the reflection
1&ndash;4, and those ratings sync to PowerSchool as habit grades that don't count toward the final
grade.

It mirrors the WBL dispositional Do Now / Exit Slip, but it is standalone: keyed straight to a
class (no program), and built on a fixed district framework &mdash; **Gravitas / Dignitas /
Pietas** &mdash; instead of the WBL soft-skill vocabulary.

> **Two different things share the name "Habits of Work."** WBL classes keep their own version
> (Persistence / Commitment to Excellence / Academic Curiosity + two transfer skills, graded
> through **Sync Work-Based Learning** &mdash; see the
> [Work-Based Learning Guide](Work-Based-Learning-Guide#do-now--exit-slip-dispositional-soft-skills)).
> This page is only about the non-WBL version. A class is one or the other, never both.

---

## Who gets it

**Automatic** for every class you own that is **not linked to a WBL program**. There is no opt-in
toggle. Link the class to a WBL program and the WBL flow takes over instead.

---

## Where it lives

**Teacher** &mdash; the **Classes** tab &rarr; a class &rarr; the **Habits of Work** panel, directly
beneath **Assignment Requirements**.

**Student** &mdash; the **My Progress** page &rarr; **Habits of Work** section. If the student is in
more than one non-WBL class, a class menu picks which one; a student in exactly one is selected
automatically.

---

## The framework

Three fixed categories, each with a short list of "I can&hellip;" bullets. Not editable &mdash;
this is a district framework, transcribed once into the app.

| Category | About |
|---|---|
| **Gravitas** | Preparation for and engagement with learning &mdash; showing up ready, on time, with materials, and giving full effort without distraction. |
| **Dignitas** | Treating others with respect in how you speak and how you listen. |
| **Pietas** | Contributing to and keeping the learning community safe and supportive. |

---

## Cadence

The **Do Now cadence** dropdown in the panel sets how often students set a goal. Changing it only
affects Do Nows created **after** the change &mdash; entries already in flight keep the mode they
were started under.

### Daily

- One Do Now **per calendar day**. The student picks **one** category, then **one required bullet**
  from it.
- One Exit Slip that day: a 1&ndash;4 self-rating of whether they met the goal, an **evidence**
  note, and a free-text **"where I can improve."**
- You rate that **one** category 1&ndash;4.

### Weekly

- One Do Now **per week** (anchored to the week's Monday). The student picks one bullet in **each of
  the three** categories.
- **One** end-of-week Exit Slip covering all three &mdash; self-rating + evidence + improve per
  category.
- You rate **all three** categories from a single review card.

### Weekly + daily evidence log

Tick **"Let students log evidence daily through the week"** (shown only when cadence is Weekly).

- The student sets the three weekly goals as usual, then adds **short dated notes** per category on
  any day something happens.
- The end-of-week Exit Slip then carries only the 1&ndash;4 self-rating + "where I can improve"
  &mdash; the log **is** the evidence.
- Open weeks (goals set, notes accruing, no Exit Slip yet) appear in your review list as **dashed
  "in progress" cards** so you can watch the log fill. They carry no rating controls until the week
  closes.

---

## Reviewing and rating

In the **Habits of Work** panel:

- **Search by student name**, filter **Needs rating / All**, and filter by **Week of** a date (or
  **All weeks**).
- Each card shows the chosen bullet(s), the student's 1&ndash;4 self-rating, their evidence (or the
  dated evidence log), and their "where I can improve."
- **Rate each category 1&ndash;4** with the buttons. Re-clicking a different number **overwrites**
  &mdash; there is no Witnessed/Confirmed confidence gradient here, just the number.
- **Void** a junk slip with a reason (**Undo** puts it back). A voided slip is never mutated and is
  dropped from the PowerSchool aggregate.

Exit Slips are **immutable** &mdash; never edited or resubmitted. Voiding is the only correction.

---

## Pushing to PowerSchool

The non-WBL Habits of Work sync **replaces the WBL sync button** for these classes. On the
PowerSchool section page (section registered in DobbsCore, **not** linked to a WBL program), the
extension shows **Sync Habits of Work**.

1. Pick a **week** (any date inside it), a **due date**, and **max points**.
2. Click **Sync Habits of Work**.

It creates or updates **six assignments**, all flagged **not counted in the final grade**:

| Assignment (&times;3, one per category) | Score per student |
|---|---|
| **Weekly** &mdash; `HoW <Category> — Weekly` | Mean of your 1&ndash;4 ratings for that category that ISO week, &times; 25 (a 0&ndash;100 scale), then scaled to max points. |
| **Standing** &mdash; `HoW <Category> — Standing` | Mean of that student's **last up to 3** weekly category averages, up to and including the picked week. |

- Voided and unrated slips **don't count**. There is no zero-fill for absences &mdash; non-WBL
  classes pull no attendance.
- A student with no ratings in range simply gets **no score** for that assignment (left blank).
- Re-running for the same week **updates the same six assignments** rather than duplicating them.
- Works identically whether the class runs its Do Now daily or weekly &mdash; the sync is driven
  purely by your per-category ratings.

---

## See also

- [How Grading Works](How-Grading-Works#habits-of-work-non-wbl-classes) &mdash; where this sits
  among the grade pushes.
- [The DobbsCore Extension](The-DobbsCore-Extension#sync-habits-of-work-non-wbl-classes) &mdash; the
  button walkthrough.
- [Habits of Work Internals](Habits-of-Work-Internals) &mdash; tables, routes, and the scoring math.
