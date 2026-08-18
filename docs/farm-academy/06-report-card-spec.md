# 06 · Parent report card — spec

One page, sent home every six weeks after each retest. The design goal:
a parent with zero S&C background understands their child's progress in
60 seconds, and the document looks like it came from a professional program.
Modeled on the Treigning Lab performance-index presentation: one headline
index, named sub-scores, deltas, and a coach's note.

## Content, top to bottom

1. **Header** — Farm Academy S&C branding, athlete name, age, group
   (Foundations / Development / Performance), round ("Assessment 3 of 7"),
   date, coach name.
2. **Performance Index hero** — the /30 number, its band word (Advanced /
   Competent / Building / Foundation), delta vs last round, and a 7-slot
   progress dot-track showing the season arc.
3. **Six sub-scores** — Upper push, Upper pull, Lower, Split leg, Torso hold,
   Torso flex. Each shows: 0–5 score as a filled bar, the **raw number**
   ("16 push-ups"), and the delta arrow vs last round. Raw numbers matter:
   within the rep spectrum an athlete can add 3 clean reps without the score
   band moving, and the raw number is where that progress shows.
4. **Power Index strip** — /25 with delta, plus the five jump ratios as small
   tiles (raw distance + height-normalised score). One-line explainer: "scores
   are adjusted for your child's height, so growing taller doesn't inflate
   them."
5. **Balance check (asymmetry)** — largest L/R difference, test named, as a
   green/amber/red chip with one plain sentence of what we're doing about it
   (amber/red only).
6. **Movement focus** — the (max one, occasionally two) Kinetisense-derived
   priority in plain language: pattern → what we're doing → when we re-check.
   Scan rounds only; other rounds this block shows "next movement scan: week N".
7. **Coach's note** — 2–3 sentences, personal, specific, names one genuine win
   and one focus. This is the most-read block on the page; never template it.
8. **Footer** — next test date, program contact, and the small-print framing
   line (below).

## Tone rules (non-negotiable)

- **Self-referenced only.** No comparison to other children, no cohort
  percentiles, no rankings. The only comparisons on the page are to the
  athlete's own previous rounds and to the program's standard bands.
- **Deficits are "focus areas," findings are "priorities."** Never
  "dysfunction," "weakness," "failed," "below normal," or any clinical word.
  See `03-kinetisense-screen.md` boundaries.
- **Every card names a genuine win.** There is always one; find it. A kid who
  went 0→2 pull-ups made the biggest relative jump on the roster.
- **Honest about noise.** Round 1's card carries the familiarisation-baseline
  sentence. A flat round is "consolidating," which is true — and the raw
  numbers usually show movement the score bands hide.
- **Framing small print:** "Scores reflect [name]'s performance against our
  program standards for their age group and their own previous results. They
  are a training tool, not a talent measure — at these ages, rate of
  development varies enormously and says little about long-term potential."

## Production

- Template: `report-card/report-card.html` — a self-contained HTML file.
  Open in a browser → fill via the data block → Print → Save as PDF
  (Letter, portrait, default margins; it is print-styled).
- All athlete data lives in one `ATHLETE` JSON object at the top of the file's
  script block; the page renders itself from it. Fill, print, done — no build
  step, works offline.
- Print one per athlete; email the PDF to parents and send a paper copy home
  with the athlete (paper is the engagement play — it goes on the fridge).
- File the PDF with the round's data per `05-retest-sop.md`.
