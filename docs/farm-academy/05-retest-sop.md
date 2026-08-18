# 05 · Six-week retest SOP

The retest cycle is the engine of the whole program: test → program → retest →
report home. This SOP exists so that every round is procedurally identical —
the moment procedure drifts, the trend lines stop meaning anything.

## Cadence

| Round | Week | Battery | Kinetisense | Report card |
|---|---|---|---|---|
| Baseline | 0 | Full | Yes | No (welcome letter instead) |
| Retest 1 | 6 | Full | No | **#1 — first report card** |
| Retest 2 | 12 | Full | **Yes** | #2 |
| Retest 3 | 18 | Full | No | #3 |
| Retest 4 | 24 | Full | **Yes** | #4 |
| Retest 5 | 30 | Full | No | #5 |
| Retest 6 | 36 | Full | **Yes** | #6 |
| Annual | 42 | Full | No | Annual summary |

Baseline gets a welcome letter, not a report card: expectations, program
outline, and the honest framing that Week-0 numbers are a familiarisation
baseline (per `00-overview.md`, the Week 0 → Week 6 jump is partly skill
acquisition — tell parents that *before* it happens, and it reads as expertise;
after, it reads as excuse).

## Identicality checklist — pin these at baseline, never change them

- [ ] Test order (power → competency; station orders within each)
- [ ] Warm-up content and duration (10 min, scripted)
- [ ] Pull-up mode per athlete (inclined vs vertical) **and bar height in cm**
- [ ] Box heights for 1-leg squat, per group
- [ ] Squat load % per group, and how it's held (chest)
- [ ] Jump measurement rule (start line → rear heel), stick-the-landing rule
- [ ] Rep-judging standards (the fault list per test — same judge standards, ideally same judges)
- [ ] Time of day (±2 h) and surface/footwear
- [ ] Score sheet template version

If something *must* change (a box breaks, an athlete graduates from inclined
to vertical pull-ups), record it in the notes column and mark the affected
metric "new baseline" on the report card rather than showing a fake trend.

## Test-day quality control

1. Pre-fill each athlete's sheet with the previous round's raw numbers.
   Testers see the prior number — a current entry wildly off (±40%) gets an
   immediate same-day re-measure while the athlete is warm, or a note.
2. One person owns **sheet completeness**. No athlete leaves with a blank cell
   — a real value, or `DNP — <reason>`. (The USI sheet's blanks and `?` rows
   are the cautionary tale: those athletes have no trend line now.)
3. Injured athletes test everything they safely can, with `DNP` elsewhere —
   partial data preserves most of the trend. Note "Chin-Ups: NA (Injured
   Wrist)" in the USI data: correct handling, keep that habit.
4. Pain during a test → stop that test, log it, flag for parent conversation.
   Never push through for a number.

## Data entry and scoring (within 48 h)

1. Enter raw values from sheets into the round's CSV
   (`templates/test-session.csv` format — one row per athlete per round).
2. Compute scores per `02-scoring-tables.md`: six competency scores (0–5),
   Performance Index /30, five power ratios and scores, Power Index /25,
   asymmetry % for the four bilateral tests.
3. Compute deltas vs previous round *and* vs the athlete's anchor round
   (Retest 1 for anyone present at Week 0).
4. Second person spot-checks 20% of rows, including every score of 0, every
   red asymmetry flag, and every delta that changed by ≥2 score points in six
   weeks (all three are the most likely data-entry errors).
5. Archive the paper sheets (photo + folder). They are the source of truth
   when a number looks wrong in March.

## Interpretation guardrails

- **Six weeks is a short window.** One score point of movement per test is a
  normal good outcome; flat is not failure, especially in-season. The rep
  spectrum means an athlete can improve materially (14 → 17 push-ups) without
  the *score* moving (both are "3") — the report card shows raw + score
  precisely so this progress remains visible.
- **A drop of one point is noise until repeated.** Growth spurts, sleep, a
  cold. Two consecutive drops on the same test is a signal.
- **Height check first.** If an athlete grew ≥2 cm since last round, expect
  raw jump distances up and ratios possibly flat — that's the system working,
  not a contradiction. Explain it on the report card if a parent will notice
  the mismatch.
- **Never compare across the group-band boundary.** An athlete moving from
  Group B to Group C standards gets a "new baseline" flag on affected tests
  (squat load changes, pull-up mode may change).

## Recalibration (after Retest 1, once per year)

Per `02-scoring-tables.md`: with a full cohort's baseline + Retest 1 in hand,
rebuild Group A/B and Power Index bands from the program's own percentile
distribution (5 = ≥90th … 0 = <10th, within age band). Then **rescore all
historical rounds under the new bands** so every trend line is computed under
one ruler. Do this once, after Retest 1 — not every round, or the ruler never
settles. Baker's Group C tables are never recalibrated; they're the external
standard.

## Program response loop

Retest results feed the next cycle within one week:

| Finding | Response |
|---|---|
| Sub-score ≤2 on any competency test | That exercise group gets the "featured" slot in the next cycle (first station after warm-up, coach's eyes) |
| Asymmetry amber (10–15%) | Weaker-side-first + extra set on unilateral work |
| Asymmetry red (>15%) | Movement priority; cross-ref Kinetisense; re-measure mid-cycle informally |
| Group C at ≥18/30, clean technique | Eligible for cycle 6–7 pre-barbell patterning (`04-program-13-14.md`) |
| Score dropped 2+ points on one test | Check data entry first, then technique standard drift between judges, then the athlete |
| Whole group flat on one test | The program's fault, not the athletes' — audit that station's progression letters and rest times |
