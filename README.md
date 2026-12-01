# Next-Up Plan

**A student planner that tells you what to do next — and what changed when a deadline moves.**

Built as the CS3014 *Applied HCI* course project (Team 14) at FAST-NUCES Islamabad, end to end: ten discovery responses, an affinity wall, three personas, a requirements set, five candidate designs, and a prototype evaluated in two rounds of think-aloud testing. **The build in this repository is the D6 submission, with the five fixes that testing produced already applied.**

This repository is not a coding sample. It is a design case study: how the problem was framed, what the evidence could and could not support, what was built and what was rejected, how it was evaluated, and what changed as a result. The artefact itself is a single self-contained `index.html` with no build step and no backend.

**Team 14:** Huzaifa Mohammad · Hassan Javaid · Inam ul Haq

| Stage | Deliverable | Due | Where it is below |
|:--|:--|:--|:--|
| **D1A** | Research question, materials and protocol (piloted 17 Sep) | — | [How we found out](#how-we-found-out-d1) |
| **D1B** | Fieldwork evidence and research reflection | 4 Oct 2026 | [How we found out](#how-we-found-out-d1) |
| **D2** | Synthesis and requirements | 13 Oct 2026 | [Personas](#who-we-designed-for) · [Framing](#problem-framing) · [Requirements](#requirements-d2) |
| **D3** | Ideation — five candidate designs | 22 Oct 2026 | [Alternatives we considered](#alternatives-we-considered) |
| **D4** | Prototype | 4 Nov 2026 | [Design decisions](#design-decisions) |
| **D5** | Expert evaluation and user testing | 23 Nov 2026 | [How we evaluated it](#how-we-evaluated-it) |
| **D6** | Iterate and deliver — demo, report, presentation | 29 Nov 2026 | [What changed](#what-changed-d5--d6) |

*Deadlines as set in the course's Google Classroom.*

![Next-Up Plan in use — ranking, the score behind it, a moved deadline, and the review screen](docs/nextup.gif)

*Walking through the prototype: open the score behind the top-ranked task, switch priority rule, run the simulated deadline change, then review what moved.*

---

## The problem

Students do not lose assignments. They lose the **order** — and the order collapses the moment a teacher moves a deadline.

Two properties of student work made existing planners fail our participants:

- **Plans are pipelines, not bags.** Work on one task changes what is sensible next. A to-do list sorted by date cannot answer "what should I do in the next two hours?"
- **Deadlines are not authoritative.** Instructors move them, often late, sometimes with no clear replacement date. A planner that silently rewrites your week removes your ability to plan around the change.

The point-of-view statement we carried from discovery into design (D2), left word for word as it was synthesised:

> **University students juggling overlapping deadlines** need to **see deadline, grade weight and effort for their tasks together** in order to **decide what comes next**, because **they decide what to do next with several different rules, and many hold more than one at once.**

A second POV came from the effort cluster: students need a realistic sense of their workload before committing time, and room when a task overruns, because they misjudge how long work takes and the miss spreads onto other work.

The measured consequence, from our testing (D5): after a deadline moved, **only 4 of 9 participants could re-plan without help** — 44% against a 90% requirement target.

A second, unanticipated friction appeared in testing: students are often told about an assignment *before* its grade weight or effort estimate is announced. A form that refuses to save without those numbers stops the only moment the student is paying attention.

## How we found out (D1)

D1 ran in two halves. D1A fixed the research question, consent, sampling and protocol. D1B is the fieldwork and the reflection on it; the notes it produced are the ones cited throughout this section.

**Research question.** *How do university students currently prioritize and adjust their study plans when multiple academic deadlines overlap or their workload changes?* It deliberately asks about existing behaviour, not about wanting an app.

**Method.** Ten undergraduates, P01–P10 (P01–P05 in D1B, P06–P10 in a later addendum), purposive sampling with convenience recruitment through class networks, anonymised to participant codes. The protocol was designed as a 15–20-minute semi-structured interview; fieldwork ran as **written responses over WhatsApp on 4 October**, with the two warm-up and eight core questions sent as one numbered list and the wording lightly simplified for reading. These ten are the discovery sample; the nine people who tested the prototype in D5 are a separate group.

**The protocol was piloted before it was used** (17 September 2026, a third-year student outside the team), and the pilot changed three things: the deadline-change question was ambiguous about *who* moved the date, so it was reworded to say instructor-initiated; two questions overlapped and were reordered with a bridging line; and a soft time check was added after the third core question because the walkthrough answer overran. This is the first iteration in the project, and it happened before any design existed.

**The format was a logged deviation, not an interview.** Written responses were a deadline decision, recorded in D1B as a deviation with its cost: the interviewer could not probe, so P02's one-line answers on how they decide what to keep, and on what makes planning easier, were never unpacked; one answer ("had to wake up late") stayed ambiguous; and P04 numbered two answers "8", so answers had to be mapped back to questions by their order. The responses were left unedited rather than interpreted, so nothing entered the analysis that a participant did not write.

**What the pilot revision bought.** The rewritten deadline-change question held: P01 and P05 each described an instructor extending a deadline, P03 described re-planning around a new one, and P02 understood the question although it had not happened to them — none confused it with their own workload building up, which was the pilot's failure. Concrete examples survived the written format (P01's whiteboard during finals week, the overnight web development assignment), and no participant drifted into describing an app they wanted, which was the protocol's stated aim. The team's own reflection names what to change next time: recruit in the week after D1A approval, recruit across years and departments rather than personal networks, and keep the live format, because the written one cannot probe.

**Affinity wall.** Five clusters, with every claim carrying the note IDs behind it:

| Cluster | What it says | Need it produced | Notes |
|:--|:--|:--|:--|
| **A · Order of work is a personal mix** | 26 notes, and five participants hold more than one rule at once | See deadline, weight and effort together | 10 deadline-first, 6 weight-first, 10 long-or-hard-first; P01, P05, P08, P09 and P10 appear under more than one |
| **B · Deadlines move** | Extensions are common enough that a deadline is treated as provisional | Know how firm a deadline is; re-plan without starting over | 9 notes on extensions (P02-Q6a/b, P03-Q6, P04-Q6, P05-Q6, P07-#6, P08-#8a, P09-#6, P10-#6a) |
| **C · Effort is underestimated** | Duration is misjudged, and the miss spreads onto other work | Realistic workload before committing; room for an overrun | 3 notes on underestimation, 7 on the cascade; six participants |
| **D · Tracking is scattered** | All ten track deadlines, in different places | One trusted view with minimal re-entry | 12 notes on many tools; four participants combine two or more, three rely on memory or nothing |
| **E · Late starts are deliberate** | Waiting for topics to be taught, or working better close to the date — but P01 does the opposite | Confidence that early work will not be wasted | 9 notes, 7 of them from P06 and P08 |

**What the wall could not support.** Cluster B's claim that students *pay* for moved deadlines rests on two notes (P06-#7a, P06-#7b), and "how firm a deadline is" was inferred from three others. Cluster E is thin, with seven of its nine notes from two participants, and two notes that contradict Cluster C were not placed on the wall. These limits are recorded in D2 and are repeated here rather than quietly dropped.

## Who we designed for

Three personas cover the range in the evidence: how much structure a student puts around planning, and when they start. They are labels for patterns, not individuals — no invented age, background or goals, and where the evidence was silent the persona says so.

| | Tracks work in | Orders by | When the plan breaks | Wants |
|:--|:--|:--|:--|:--|
| **A · Calendar Planner** (P01, P06, P09) | Calendar plus a list; GCR copied into a calendar | Nearest deadline, grade share, task length | Keeps majors, delays minor homework, drops optional reading, moves low-weight work last | A stricter tracker with status updates; less effort moving GCR items |
| **B · Deadline-Driven Minimalist** (P04, P05, P10; P02 partly) | GCR, the LMS, or memory | Earliest due date, then difficulty | Adjusts priorities or switches to another task | **Nothing stated** — all three do nothing extra today |
| **C · Strategic Delayer** (P08, P03; P07 partly) | GCR notifications; LMS plus class group plus phone notes | Grade weight and difficulty; deadline and difficulty | Uses the rubric to lose the fewest points; does what they can | To know how firm a deadline is and when work is safe to start |

Persona B is the constraint that shaped the build. It has no stated wants: those participants do nothing extra to ease planning today (P04-Q9, P05-Q9, P10-#9), and P10 finds the LMS and emails sufficient. Any design that adds setup loses them — which is why capture asks for a name and a date and nothing else.

## Problem framing

**Hierarchical task analysis, top level.** The plan loops, and that loop is the brief: adjustment is not an error state, it is a normal step.

- **0.** Decide what to work on and keep the plan workable when deadlines overlap or change.
- **1.** Find out what is due → **2.** Decide the order → **3.** Do the work.
- **4.** Adjust the plan when it breaks → return to 2.
- *Plan 0:* do 1, then 2, then 3. If a deadline changes or a task overruns at any time, do 4, then return to 2.

**Journey map — where it hurts.** Each stage below is evidenced; the quote is the participant's own words.

| Stage | What happens | What the student says | Opportunity |
|:--|:--|:--|:--|
| 1 · Find out what is due | LMS, GCR or class group, then dates copied into a calendar, notes or a list (P09-#9) | "in my mind" (P05-Q1b) | One trustworthy view, with minimal re-entry |
| 2 · Decide the order | Deadline, weight and length compared in the head, by different rules | "Mostly the panic of an approaching deadline" (P01-Q4a) | The three factors, visible together |
| 3 · Do the work | Early or late, in bursts, heavy tasks handed to AI | "Early means more time and rechecking" (P08-#8b) | Confidence that early work is not wasted |
| 4 · The plan breaks | Other readings skimmed, everything else postponed, extensions requested | "dedlines r dedlines. So I have to adjust" (P02-Q6b) | Realistic workload, and how firm a date is |
| 5 · Re-plan and give things up | Majors kept, optional work dropped, dates edited, weakest course first (P05-Q8) | "going with the flow" (P02-Q8) | Re-plan without starting again |

**How might we…** (D2)

- …help students weigh deadline, grade weight and effort together when choosing what to do next?
- …help students judge how long a task will really take before they commit time to it?
- …help students keep a workable plan when a deadline moves or a task overruns?

## Requirements (D2)

Three user stories, one per persona, each anchored to the notes behind it:

- **As a Calendar Planner,** I want to see the deadline, grade weight and effort of all my upcoming tasks together, so that I can choose what to do next without working it out in my head. *(P01-Q2a, P01-Q2b, P01-Q3, P09-#2, P06-#2a)*
- **As a Deadline-Driven Minimalist,** I want to know what is due next without extra setup or upkeep, so that planning does not cost more effort than the work itself. *(P04-Q9, P05-Q9, P10-#9, P09-#9)*
- **As a Strategic Delayer,** I want to know how firm a deadline is and when work is safe to start, so that I do not waste early effort on work that may change. *(P08-#4b, P08-#8a, P08-#8b, P08-#8c, P06-#6)*

| ID | Requirement | Success criterion | Traces to |
|:--|:--|:--|:--|
| R1 | Visibility of the deciding factors | ≥ 90% of first-time users, shown six tasks, correctly report deadline, weight and effort of any three named tasks — within 60 s, unaided | Cluster A; story 1 |
| R2 | Re-planning after a change | ≥ 90% bring the plan up to date in ≤ 2 min, unaided, entering only the changed task | Cluster B; stories 1, 3 |
| R3 | Trust in what is shown | After a trial in which one deadline changes, ≥ 80% rate ≥ 4/5 on "I trust that what I see is up to date" | Clusters B, D; story 3 |
| R4 | Low planning effort | In a 5-day trial, median maintenance ≤ 2 min/day; ≥ 80% of users who currently do nothing extra set up in ≤ 5 min | Cluster D; story 2 |
| R5 | Accessible and understandable | Zero WCAG 2.2 AA failures (contrast, 200% resize, keyboard and screen reader on the core screens); ≥ 90% understand every label, including mixed Urdu/English testers | P10's mixed-language answers; stories 1–3 |

Two honest notes. R4 is a tolerance test, not a stated need, because Persona B stated no wants. And the thresholds are the team's proposals — D2 flags that they were not ratified by the instructor, so they are targets we measured against, not externally agreed criteria.

## Design decisions

**The next action explains itself.** A hero card names the task to do next and gives the reason in a sentence built from the same inputs as the ranking — "why this is first: due in 2 days and worth 30% of your grade". The internal numbers still exist, one disclosure away behind *Show the score*. Plain language first, arithmetic second.

**One ranking, three honest factors.** Urgency (linear over 14 days), grade weight and effort are each scaled 0–1 and averaged; the user can switch the rule to *Deadline*, *Grade weight* or *Effort*. A blank weight or effort is **excluded from the score, never guessed** — a made-up number would quietly corrupt the recommendation.

**Deadline changes are reviewed, never applied silently.** When a date moves, the plan stays untouched and a banner says so. *Review changes* shows Before → After side by side, warns about tasks due within three days of the new date, and offers *Accept new date* or *Keep old date*. Both paths are reversible.

![Review changes screen](docs/review.png)

**Capture first, detail later.** Only a name and a due date are required. A task saved without weight or effort is tagged *Add details* and still ranks — with the missing factor left out.

**Reversibility as a rule.** Done, delete, restore and accepting a date change all offer undo. Undo stays until it is dismissed. Delete asks first. Focus returns to the item the user acted on, not the top of the page.

**Accessibility is a requirement, not a polish pass.** Skip link, visible focus, keyboard-operable menus and tabs, switch roles and live regions, high-contrast mode with 2px borders, three text sizes, and reduced-motion support. The interface ships in English, Urdu (full RTL with Noto Naskh Arabic) and Roman Urdu.

**A daily check, not a notification firehose.** One in-app prompt — "look at GCR for anything new, and add it as a task" — with a *Nothing new today* button. It was the most successful feature in testing: 4 of 4 completed it unaided, median **18 seconds**, mean ease score **6.75/7**.

## Alternatives we considered

D3 (Ideation) carried five candidate concepts. Two were combined into the build; the rest were rejected for reasons that still hold.

| | Alternative | Verdict |
|:--|:--|:--|
| **A1** | **Next-Up list** — one ranked list, with deadline, weight and effort in every row | **Shipped.** It carries R1 with no new navigation and no new data entry. |
| A2 | Workload timeline — tasks as day-by-day bars, with overloaded days flagged | Rejected: it needs a week-scale view the phone-first reading path cannot show without a new navigation level, and the same arithmetic already appears in the ranking. |
| A3 | Chat planner — a WhatsApp-style bot that takes and answers planning messages | Rejected: a channel we could not test or verify, a backend we did not have, and it would have replaced the interface under test. |
| A4 | Deadline reliability layer — how firm each date is, plus a safe start date | Rejected: no LMS exposes a confidence signal, and a wrong *firm* label is worse than no label. The intent survives as the clash warning in the review screen. |
| **A5** | **Change-first re-planner** — after a change, show only the affected tasks | **Shipped**, folded into *Review changes*. |

Everything below is a further option, grouped by the requirement it would have served, with the cost that decided it. The costs recur: scanability, accessibility, data we cannot honestly verify, and scope a single-file prototype cannot carry.

**R1 · Deadline, weight and effort together — shipped: A1, one list with all three factors per row, plus a switchable ranking rule.** Rules are *Balanced*, *Deadline*, *Grade weight* and *Effort*, because participants did not share a rule.

- *Weighted slider* — the student tunes how much each factor matters. Rejected: a continuous slider implies a precision the ranking does not have, is the weakest control for keyboard and low-vision users, and produces a different rule for every position. Four named rules say the same thing and can be tested.
- *Bubble map* — deadline on one axis, weight on the other, effort as radius. Rejected: it reads as a scatter plot, not a plan; ordering by area is hard to judge and impossible to read with a screen reader.
- *Triage swipe cards* ("do now / later / drop"). Rejected: swipe-only contradicts R5, and *drop* is a destructive judgement that needs a confirmation, not a gesture.
- *Course dashboard* — one card per course, weakest course first. The habit behind it (P05-Q8) is real, but a per-course view answers "what is hardest", not "what do I do next", and it hides collisions between courses.

**R2/R3 · Re-planning after a moved deadline — shipped: change-first review, nothing applied silently.** Affected tasks only, Before → After, a *due within three days* warning, *Accept new date* or *Keep old date*, both reversible.

- *Personal buffer deadlines* — the manual habit P01-Q9 describes. We kept the intent, not the mechanism: the review warns when a new date lands close to another task instead of quietly maintaining a second date per task the student has to remember.
- *Drag-to-preview what-if* — strongest next candidate, deferred: precise dragging is the weakest input for the participants who needed the most help, and preview-then-commit doubles the state that has to stay truthful.
- *Re-rank automatically on change* — rejected outright. It is the failure the review screen exists to prevent, and the one R3 measures trust against.

**Effort · Underestimation and its spillover — shipped: effort is one of the three factors, and a blank effort is excluded, never guessed.**

- *Estimate calibrator* — planned against actual time, reported back as a personal bias. Rejected: it needs multi-week retention and storage, and one tracked estimate is not evidence.
- *Split-before-estimate, halfway check-in, protected slack* — each adds a step to a flow whose entire win was 18 seconds. Better as a v2 mode than as the default path.

**R3/R4 · Getting work in without manual effort — shipped: capture-first (name and due date only) and one daily check.**

- *Forwarded-email inbox, browser button, calendar feed, lock-screen widget* — rejected as one group. Each needs an account, a third-party integration or a backend, and each adds a place where the plan can silently disagree with the source of truth. They are the right answer for a product; here they would have replaced the thing under test with an integration we could not verify.

**R5 · Accessibility and language — shipped: English, full RTL Urdu and Roman Urdu; three text sizes; high-contrast mode; reduced-motion support.**

- *Icon-plus-word labels* — half adopted: every factor icon accompanies a plain word, never replaces it.
- *Voice in and out* — rejected: recognition accuracy in Urdu is uneven, and a misheard due date is a silent data error that the review flow would then present as fact.
- *Focus mode* — not a separate mode: the large-text, high-contrast and reduced-motion settings already compose into it, and a fourth mode adds a state the student must understand before they can benefit.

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

**Discovery (D1–D2).**

- Ten participants by convenience from personal and class networks; recruitment was left late enough that the planned live interviews became written WhatsApp responses, so there was no probing and most quotes are a single line.
- Personas are patterns in the evidence, not confirmed profiles. Persona B states no wants at all, and Persona C leans on two participants plus one partial.
- Cluster thinness is recorded, not hidden: the re-planning *burden* claim rests on two notes (P06-#7a, P06-#7b), Cluster E has seven of its nine notes from two participants, and two notes contradicting Cluster C were never placed on the wall.
- D1 did not ask about accessibility, so R5 rests on one mixed-language participant and on evidence that planning happens under strain. No discovery participant used a screen reader or large-text settings.
- The success thresholds (90%, 2 minutes, 80%, 5 days) are the team's proposals in D2, flagged there as unratified; they are targets we measured against, not agreed criteria.

**Testing (D5).**

- Nine convenience participants from one university; eight of nine in computing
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

- The prototype uses a fixed demo date of **Wed 4 Nov 2026**, the day the D4 prototype was due, with seed tasks
- The *Demo control* button at the bottom of the task list simulates a teacher moving the Project deadline one week later
- State is stored in `localStorage` under `nextup-desktop1`; clear it to reset
- Publishing note: one contrast fix was applied when this repository was published — the *Show the score* disclosure inside the blue hero card inherited a muted colour and was unreadable

## Evaluation notes and AI use

Participants are anonymised throughout: discovery participants are P01–P10, test participants I1–I5 and H1–H4. Names, emails and student numbers appear nowhere. Recordings, raw transcripts, written responses and team notes are held privately by the team, not in this repository.

As recorded in the D5 report: AI tools helped with log and protocol templates, wording, merging the two rounds and formatting this kind of summary; they were not used as evaluators, and no participant, observation, time, score or quote was generated or altered. Every finding was produced by a team member and checked against the prototype's code or the session recordings.

## Team

**Team 14 — CS3014 Applied HCI**

- Huzaifa Mohammad
- Hassan Javaid — [github.com/Hasni08](https://github.com/Hasni08)
- Inam ul Haq

*Course prototype, autumn 2026. Kept public as a design case study.*
