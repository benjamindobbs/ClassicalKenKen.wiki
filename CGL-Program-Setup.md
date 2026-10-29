# CGL Program Setup

How to set up a **Graphics & Printing Technology (Classical Graphics Lab)** program from scratch, and
what to do each day once it's running. The curriculum's data files live in the main repo under
`.refs/cgl/`.

> Steps marked **Admin** run a command on the server, so ask the site admin to do them. Everything
> else is in the Teacher Portal → **Work-Based Learning** tab.

---

## 1. Load the credential catalog

**A new program:**
1. Go to **Catalog → Micro-credentials**.
2. Set **Demos per skill** to **2**, then use **Import CSV** with `graphics-printing-catalog-v2.csv`.

That creates the 8 credentials and 42 skills with their criteria. **Habits of Work** isn't in the
file on purpose: it's scored by the Do Now and Exit Slip, never as hard skills.

**A program that already has the old (v1) catalog:** don't re-import it, because that would duplicate
every reworded skill. **Admin** runs the changelog tool on a copy first, then for real:

```
node tools/apply-credential-changelog.js --db <db> <programId> \
     .refs/cgl/credential-changelog-2026-10-21.csv .refs/cgl/graphics-printing-catalog-v2.csv --demos 2 [--apply]
```

---

## 2. Load templates, machines, roles and the pacing floor (Admin)

One command loads all four from `cgl-work-event-templates.json`:
- the 54 practicals, library projects and business modules;
- the 10 machines;
- the 6 shop roles;
- the pacing floor.

Run it without `--apply` first. That's a dry run that lists what would change.

```
node tools/seed-cgl-templates.js --db <db> <programId> [--apply]
```

It's safe to run again. Re-running doesn't touch:
- brief links you've pasted in;
- machine status or notes;
- the term start date.

If a skill named in the file can't be found (for example, a credential's skill links were edited),
the template or role keeps the skills it already has and the tool lists the miss.

Then, in the portal:
- **Catalog → Work Event Templates:** paste each brief's Shared Drive link.
- **Catalog → Machines:** check the list. Each gated machine shows its gate practical.

---

## 3. Shop Ready → Phase 2

1. Go to **Catalog → Shop Ready → Phase 2** and choose **Use Onboarding Set**. This ticks IL-00,
   IL-04, IL-15, IL-01, IL-02, IL-03 and the safety sign-off.
2. Choose **Save Prerequisites**.

How it works after that:
- A template counts once a Work Event started from it has a Holistic Call of **Meets spec** or better.
- Record each student's safety sign-off under **Roster → Phase**.
- Students move to Phase 2 on their own when every prerequisite is met.
- To move a student by hand, use **Roster → Phase**. Pinning a student's phase needs a reason.

---

## 4. Set the term start

Go to **Catalog → Term & Pacing**, enter the first day of the term and choose **Save**. Each student's week
counts from that date. The floor is:

| By the end of week | Minimum |
|---|---|
| 3 | Shop Ready |
| 8 | Adobe Illustrator + one equipment credential |
| 13 | 4 credentials |
| 18 | All 8 credentials |

Habits of Work isn't counted. A student who misses a milestone is flagged **below floor** on the
Roster and sorted to the top.

---

## Running the shop

- **Practicals, projects and modules:**
  - **Work Events → Start from Template**, or **Start Template** on a Roster row.
  - These are signed off in one step: pick each criterion's result and the Holistic Call, then choose
    **Sign Off**.
- **Live jobs:** **Work Events → Import Job Packet**.
  - Paste or pick the packet exported from the CGL website.
  - Re-importing the same job number updates the job; it never creates a second one.
  - The packet (due date, sizes, placement, Drive links) shows on the job page and on each
    participant's student page.
- **Roles:** when you add participants to a job, tick their role or roles.
  - Each student shows a suggested next role.
  - **Roster → Role Rotation** shows who has held what.
  - A role's skills lead the participant's Hard Skills list.
- **Machines on a job:**
  - Tick the machines when adding participants.
  - A student not cleared on a machine needs an override reason, for example "supervised first run".
- **Gate clearances:**
  - After a Meets spec sign-off on a gate practical, choose **Clear for solo use**.
  - Clear or revoke directly under **Roster → Gates**. A revoke needs a reason, and the history is kept.
- **Stations tab:** set each machine Available, In use or Down, and see who's on it.
- **Coverage tab:** for each skill, how many students have 0, 1 or 2+ qualifying demonstrations.
  Use it to plan jobs and stations.
- **Students** get a **Today** card:
  - one next step: their job, then anything they've started, then onboarding, then a station
    practical whose machines are free and that they're cleared for, then a library project;
  - a progress bar per credential;
  - the station board.

The CGL website's side of the integration (the job packet format and the gate check its Job Sheet calls)
is in `.refs/cgl/job-packet.schema.md` in the main repo.
