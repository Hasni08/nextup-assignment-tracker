# Next-Up Plan

**A student planner that tells you what to do next — and what changed when a deadline moves.**

Built as the CS3014 *Applied HCI* course project (Team 14) at FAST-NUCES Islamabad. The D4 prototype was evaluated with nine real students across two rounds of think-aloud testing; **the build in this repository is the D6 submission, with the five fixes that testing produced already applied.**

This repository is not a coding sample. It is a design case study: the problem framing, requirements, expert evaluation, user testing and the redesign that followed. The artefact itself is a single self-contained `index.html` with no build step and no backend.

**Team 14:** Huzaifa Mohammad · Hassan Javaid · Inam ul Haq

![Next-Up Plan in use — ranking, the score behind it, a moved deadline, and the review screen](docs/nextup.gif)

*Walking through the prototype: open the score behind the top-ranked task, switch priority rule, run the simulated deadline change, then review what moved.*

---

## The problem

Students do not lose assignments. They lose the **order** — and the order collapses the moment a teacher moves a deadline.

Two properties of student work made existing planners fail our participants:

- **Plans are pipelines, not bags.** Work on one task changes what is sensible next. A to-do list sorted by date cannot answer "what should I do in the next two hours?"
- **Deadlines are not authoritative.** Instructors move them, often late, sometimes with no clear replacement date. A planner that silently rewrites your week removes your ability to plan around the change.

The measured consequence, from our testing (D5): after a deadline moved, **only 4 of 9 participants could re-plan without help** — 44% against a 90% requirement target.

A second, unanticipated friction appeared in testing: students are often told about an assignment *before* its grade weight or effort estimate is announced. A form that refuses to save without those numbers stops the only moment the student is paying attention.

## Requirements (D2)

| ID | Requirement | Target |
|:--|:--|:--|
| R1 | Deciding factors are visible | The user can say why the top task is first |
| R2 | Re-plan after a deadline change | ≥ 90% unaided, within 2 minutes |
| R3 | Trust that the plan is current | ≥ 80% rate 4+/5 |
| R4 | Low planning effort | Sustained over a 5-day trial |
| R5 | Accessible and understandable | Zero WCAG 2.2 AA failures; ≥ 90% understand every label |

## Design decisions

**The next action explains itself.** A hero card names the task to do next and gives the reason in a sentence built from the same inputs as the ranking — "why this is first: due in 2 days and worth 30% of your grade". The internal numbers still exist, one disclosure away behind *Show the score*. Plain language first, arithmetic second.

**One ranking, three honest factors.** Urgency (linear over 14 days), grade weight and effort are each scaled 0–1 and averaged; the user can switch the rule to deadline-only, weight-only or effort-only. A blank weight or effort is **excluded from the score, never guessed** — a made-up number would quietly corrupt the recommendation.

**Deadline changes are reviewed, never applied silently.** When a date moves, the plan stays untouched and a banner says so. *Review changes* shows Before → After side by side, warns about tasks due within three days of the new date, and offers *Accept new date* or *Keep old date*. Both paths are reversible.

![Review changes screen](docs/review.png)

**Capture first, detail later.** Only a name and a due date are required. A task saved without weight or effort is tagged *Add details* and still ranks — with the missing factor left out.

**Reversibility as a rule.** Done, delete, restore and accepting a date change all offer undo. Undo stays until it is dismissed. Delete asks first. Focus returns to the item the user acted on, not the top of the page.

**Accessibility is a requirement, not a polish pass.** Skip link, visible focus, keyboard-operable menus and tabs, switch roles and live regions, high-contrast mode with 2px borders, three text sizes, and reduced-motion support. The interface ships in English, Urdu (full RTL with Noto Naskh Arabic) and Roman Urdu.

**A daily check, not a notification firehose.** One in-app prompt — "look at GCR for anything new, and add it as a task" — with a *Nothing new today* button. It was the most successful feature in testing: 4 of 4 completed it unaided, median **18 seconds**, mean ease score **6.75/7**.

## Alternatives we considered

Every requirement had more than one defensible answer. Below is the divergence set we worked through: **what shipped**, and what we rejected, with the cost that decided it. The rejections cluster around four costs — scanability, accessibility, data we cannot honestly verify, and scope a single-file prototype cannot carry.

**R1 · Deadline, weight and effort together — shipped: one list with all three factors per row, plus a switchable ranking rule.** Rules are *Balanced*, *Deadline*, *Grade weight* and *Effort*, because participants did not share a rule.

- *Weighted slider* — the student tunes how much each factor matters. Rejected: a continuous slider implies a precision the ranking does not have, is the weakest control for keyboard and low-vision users, and produces a different rule for every position. Four named rules say the same thing and can be tested.
- *Bubble map* — deadline on one axis, weight on the other, effort as radius. Rejected: it reads as a scatter plot, not a plan; ordering by area is hard to judge and impossible to read with a screen reader.
- *Triage swipe cards* ("do now / later / drop"). Rejected: swipe-only contradicts R5, and *drop* is a destructive judgement that needs a confirmation, not a gesture.
- *Course dashboard* — one card per course, weakest course first. The habit behind it (P05-Q8) is real, but a per-course view answers "what is hardest", not "what do I do next", and it hides collisions between courses.

**R2/R3 · Re-planning after a moved deadline — shipped: change-first review, nothing applied silently.** Affected tasks only, Before → After, a *due within three days* warning, *Accept new date* or *Keep old date*, both reversible.

- *Personal buffer deadlines* — the manual habit P01-Q9 describes. We kept the intent, not the mechanism: the review warns when a new date lands close to another task instead of quietly maintaining a second date per task the student has to remember.
- *Deadline reliability layer* — how firm each date is, plus a safe start date. Rejected: it needs a confidence signal no LMS exposes; a wrong *firm* label is worse than no label.
- *Drag-to-preview what-if* — strongest next candidate, deferred: precise dragging is the weakest input for the participants who needed the most help, and preview-then-commit doubles the state that has to stay truthful.
- *Re-rank automatically on change* — rejected outright. It is the failure the review screen exists to prevent, and the one R3 measures trust against.

**Effort · Underestimation and its spillover — shipped: effort is one of the three factors, and a blank effort is excluded, never guessed.**

- *Workload timeline* — tasks as bars per day with overloaded days flagged. Deferred: it needs a week-scale view the phone-first reading path cannot show without a new navigation level, and the same arithmetic is already visible in the ranking.
- *Estimate calibrator* — planned against actual time, reported back as a personal bias. Rejected: it needs multi-week retention and storage, and one tracked estimate is not evidence.
- *Split-before-estimate, halfway check-in, protected slack* — each adds a step to a flow whose entire win was 18 seconds. Better as a v2 mode than as the default path.

**R3/R4 · Getting work in without manual effort — shipped: capture-first (name and due date only) and one daily check.**

- *Forwarded-email inbox, browser button, calendar feed, lock-screen widget, chat bot* — rejected as one group. Each needs an account, a third-party integration or a backend, and each adds a place where the plan can silently disagree with the source of truth. They are the right answer for a product; here they would have replaced the thing under test with an integration we could not verify.

**R5 · Accessibility and language — shipped: English, full RTL Urdu and Roman Urdu; three text sizes; high-contrast mode; reduced-motion support.**

- *Icon-plus-word labels* — half adopted: every factor icon accompanies a plain word, never replaces it.
- *Voice in and out* — rejected: recognition accuracy in Urdu is uneven, and a misheard due date is a silent data error that the review flow would then present as fact.
- *Focus mode* — not a separate mode: the large-text, high-contrast and reduced-motion settings already compose into it, and a fourth mode adds a state the student must understand before they can benefit.
- *Bilingual chat planner* — rejected with the rest of the integration layer: it reproduces the language coverage the interface already has, at the cost of an unverifiable channel.

---

## How we evaluated it

### Part A — Expert evaluation

Three team members inspected the same build **independently**, then merged logs:

- Nielsen's ten heuristics and Shneiderman's eight golden rules
- Cognitive walkthroughs of the core tasks (3, 5 and 7 step versions)
- Lighthouse 13.5 / axe-core 4.13.0 (scored **100** on accessibility: 25 audits passed, 0 failed)
- Manual keyboard pass and NVDA screen-reader pass
- Source-code inspection

**34 raw findings** were merged and checked against the prototype's code into **20 distinct issues**: 7 at severity 3, 11 at severity 2, 2 at severity 1. Severity used frequency / impact / persistence ratings on Nielsen's 0–4 scale; eight claims were discarded because the code or evidence contradicted them.

### Part B — Think-aloud user testing

Two moderated rounds with **nine undergraduate students** (eight computing, one business; 1st–4th year), one session each, desktop only.

| | Round 1 | Round 2 |
|:--|:--|:--|
| Facilitator | Inam ul Haq | Hassan Javaid |
| Participants | 5 (I1–I5) + internal dry run | 4 (H1–H4) + 1 pilot |
| Tasks | 4 goal-based | 4 goal-based |
| Success scoring | Y / P / N (unaided, partly, failed) | 2 / 1 / 0 (unassisted, assisted, failed) |
| Extra measure | — | Single Ease Question after each task (1–7) |

Protocol: read-aloud goal statements, no click instructions, neutral prompts only ("What are you thinking right now?"), local storage reset to the same seed data before each session, screen and audio recorded with consent. Every task was traced to a D2 requirement and to the Part A issues it targeted. The Round 2 pilot showed three draft tasks gave the answer away, so they were rewritten before testing.

### Results

Round 1 (n = 5, 20 attempts): 13 unaided, 6 partial, 1 stopped at the 180 s limit — 95% completed, 7 logged errors (3 navigation, 1 missed feedback, 1 mistake, 1 slip, 1 terminology).

Round 2 (n = 4, 16 attempts):

| Task | Completed | Median time (benchmark) | Mean SEQ |
|:--|:--|:--|:--|
| Triage — decide what to work on now | 4/4 | 38.5 s (45 s) | 4.75 |
| Review — handle a moved deadline | 4/4 | 84.0 s (90 s) | 4.00 |
| Capture — save a task with unknown weight/effort | **2/4** | 68.5 s (60 s) | **2.25** |
| Habit — dismiss the daily check | 4/4 | **18.0 s** (30 s) | **6.75** |

The pooled themes — each traced to a register issue — did the most work in the redesign:

- **5 of 9** hesitated over "Undo change" on the review screen (A-08, A-18)
- **3 of 4** tested never saw that the new deadline clashed with another task, because unchanged tasks were hidden (A-16)
- **4 of 4** tried to save without weight and effort and were blocked; one typed `5` and `2` just "to get past this screen" (A-02)
- **4 of 4** could not explain what "effort 1.00" meant in the recommendation (A-03)
- **5 of 9** tried to open a task by clicking the card and found only the title worked (A-15, A-12)

Verbatim, anonymised:

> "If I click Undo change, does it undo the teacher's date, or does it undo something I did? … shouldn't it say Reject or Keep old?" — H2

> "It won't let me save! … But the teacher hasn't told us yet!" — H2

> "Wait, what does effort 1.00 mean? Does that mean it takes 1 hour, or 100% effort? … Why not just say it's due soon and heavy?" — H1

> "The undo button disappeared before I could even read it!" — H4

> "That was super clean … That builds a good daily habit, honestly." — H2, on the daily check

---

## What changed (D5 → D6)

Five recommendations from the testing, all implemented in the submitted build:

| Finding | Change in the current build |
|:--|:--|
| A-02 — save blocked without weight and hours | Both optional; blanks are left out of the ranking, not guessed; task is tagged *Add details* |
| A-08 / A-16 — "Undo change" unclear, clashes hidden | *Accept new date* / *Keep old date*, plus a heads-up listing tasks due within 3 days of the new date |
| A-03 — "effort 1.00" not understood | A plain-language reason; the score moved behind *Show the score* |
| A-15 / A-12 — only the title opens a task | The whole card opens the task; visible *Edit task*; restore can be undone |
| A-06 / A-10 / A-01 — undo vanishes, focus jumps, no delete check | Undo stays until dismissed; focus stays on the acted-on item; Delete asks first |

These five changes have **not yet been re-tested with users** — that is the next step, not a claim of success.

The mixed-language gap (A-09) remains: form labels and some messages stay in English in Urdu and Roman Urdu modes. It was seen by one participant, so it was left at medium priority for the next iteration.

## Limitations

- Nine convenience participants from one university; eight of nine in computing; none who use a screen reader or large-text settings
- One session each, desktop only — no mobile, touch or real push notifications; habit and trust (R3, R4) need a multi-day trial
- The two rounds used different task sets and success scales, so rates are reported per round and only qualitative themes are pooled
- The same person ran, recorded and coded each round; no second coder
- The prototype runs on a fixed demo date (Wed 4 Nov 2026) with seed data and a button that simulates a teacher moving a deadline; real Google Classroom integrations were not evaluated
- The five fixes above are not yet re-tested

## Design principles carried into GymTrack

Next-Up Plan is the direct design ancestor of **GymTrack**, the Expo/React Native fitness app I am building now. The same rules travel:

- a recommendation has to explain itself in plain words, not a score
- never block capture on data the user does not have yet
- show what changed instead of silently rewriting the plan
- make every destructive action reversible, and let undo wait
- optimise the low-effort daily habit, not the elaborate first-time setup
- treat accessibility settings as product features, not extras

## Running it

No build step, no dependencies to install:

```bash
start index.html          # Windows
# or
python -m http.server 8000
```

Notes:

- The prototype uses a fixed demo date of **Wed 4 Nov 2026** and seed tasks
- The *Demo control* button at the bottom of the task list simulates a teacher moving the Project deadline one week later
- State is stored in `localStorage` under `nextup-desktop1`; clear it to reset
- Publishing note: one contrast fix was applied when this repository was published — the *Show the score* disclosure inside the blue hero card inherited a muted colour and was unreadable

## Evaluation notes and AI use

Participants are anonymised (I1–I5, H1–H4); names, emails and student numbers appear nowhere. Recordings and raw transcripts are held privately by the team, not in this repository.

As recorded in the D5 report: AI tools helped with log and protocol templates, wording, merging the two rounds and formatting this kind of summary; they were not used as evaluators, and no participant, observation, time, score or quote was generated or altered. Every finding was produced by a team member and checked against the prototype's code or the session recordings.

## Team

**Team 14 — CS3014 Applied HCI**

- Huzaifa Mohammad
- Hassan Javaid — [github.com/Hasni08](https://github.com/Hasni08)
- Inam ul Haq

*Course prototype, December 2026. Kept public as a design case study.*
