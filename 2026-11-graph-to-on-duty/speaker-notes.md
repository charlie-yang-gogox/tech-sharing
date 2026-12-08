# Speaker notes — 2026-11 · 從 Graph 到值班 / From Graph to On-Duty

**The deck is the home for every slide's script.** Each content slide carries its
own `<details class="notes">` block in `index.html` — read it there and edit it
there. This file is the index that says which slide holds what; it deliberately
keeps no second copy, because two copies drift.

Notes are hidden in slide mode (`body.mode-slide details.notes { display: none }`)
and readable in scroll mode, so they are never projected.

This deck is 17 slides + Q&A + an appendix (19 in all). Open items before presenting live in `TODO.md`.

---

## S1 – S2 · Hero and outline

S1 has no notes block; its three hooks link to S16 (205 → ~768 tickets a quarter) and S8 (24 / 24, 46 min).
S2's notes say the four parts stand alone and where to jump if time runs short.

## S3 – S4 · §1 A year in: what changed in our workflow

S4 (seven phases and the relay merged into one stepped figure: an uncoloured phase
timeline that highlights the phase being discussed, above one development flow in the
order we run it — investigate, write code, demo, review — whose stations turn AI over
5 button steps: code (March) and review (April) together, then demo (June) and
investigation (July), then on-duty makes the three gates AI (10/21) and the PR approver makes
the PR approve AI (11/11). Steps 4 and 5 carry a NEW badge beside their caption, pointing at chapters 2
and 3; merge, on the far right, stays human. There are no captions under the figure:
the per-step lines are spoken and kept in the notes, which also say what each phase
replaced and hold each layer's first-to-latest figures). S3 is a divider without notes.
The former team-workflow slide (GGC adoption, numbers not to quote) was dropped.

## S5 – S8 · §2 From HITL at every gate to ggx-on-duty

S6 (one stepped figure, 5 steps: the chain with a human approving every gate, then
G1, G2 and G3 handed to AI one at a time; only the current gate's card opens its checks,
the others show just their title and what a human used to check; the per-step lines are in
the notes, and the last step keeps one line on screen: with enough evidence, AI can take over the HITL gates designed for humans; merges the former HITL and
gates-to-AI slides and absorbs the former demo-as-evidence slide; the same chain figure is
reused through chapter 3; it ends in two boxes, PR Approve and Merge, matching S4, where the old G4 diamond used to be), S7 (rules of the shift), S8 (report card, 10/22–11/20, titled "a month of AI on duty: nearly half the tickets done on its own": one
on-duty line (dates, 17 days, one ticket at a time, investigation to review) and a donut of the 53 counted tickets —
45% AI end to end, 23% needs a human, 32% AI unsure — with real examples popping up from the red and amber arcs. Tooling
problems (21) are not on screen; the notes hold them, the 46 min / US$20 figures, the 95% interval and the weekly
split): scripts in each
slide's notes. S5 is a divider without notes.

## S9 – S14 · §3 ggx-pr-approver

S10 (stuck on approval: the red line of the S12 chart on its own — the share of PRs
still waiting for a first human approval, day by day; 47.5 h mean wait and 30% still
waiting on day 2; the former three-step chain diagram's lines are kept in the notes as
the opening lines), S11 (titled "a human approval is a checklist; the approver runs it
too": the former "what a human checks" slide folded in — one lead line, 97% of problems
already fixed by AI review so a human only confirms 7 things — above ggx-pr-approver on
the same drawn mock PR, stepped in 3; each step's caption is only a title and a real PR:
all 7 pass → approve, #1831; conflicts with base → not approved, #1854; the demo does not
show the change → a human looks, #1812; the spoken lines, the 3.7-rounds definition and
the 51-PR breakdown are in the notes), S12 (results: one chart of the share of PRs still
waiting for a first approval, day by day; on day 2, 30% of the 254 human-approved PRs
before launch vs 8% of the 24 AI-approved after; the notes hold the method, the
"and overall?" breakdown (30% -> 26%), the small-sample caveat, cost and
the day-one misjudge; no "zero reverts" claim, since tickets were reopened), S13 (approver
report card, 11/12–11/24, the FIRST verdict on each of 45 PRs: a donut — 33% all seven
pass (centre), 47% something missing, 20% AI unsure and handed to a human — with real
examples popping up from the red and amber arcs, and one line below: of the 30 that did
not pass first time, 12 (40%) passed after a fix and a re-check. Six PRs stuck on tooling
are left out. The notes hold the split, the last-verdict 60%, the caveat that 10 of the
final passes had no checkable AC, and the longer window to 12/5), S14 (the same chain
with the PR Approve box green (AI approver) and merge kept as the human's last gate on
purpose, and two one-line tiles below: to AI, checks with a checklist; kept for a human,
decisions someone answers for; the approve → merge hours and why merge is not automated
are in the notes): scripts in each slide's notes. S9 is a divider without notes. All PR
illustrations are drawn, not screenshots. Numbers as of 2026-11-24 14:00 (S11: 16:00).

## S15 – S17 · §4 A year in, and what's next

S16 (a year in numbers: four cards, each one headline with its number and one chart —
tickets done 205 → ~768 with a dashed December projection, start-to-reviewable
3.8 h → 1.3 h → under 1 h unattended (45–51 min), prompts moved into GGC's shared modules,
about $19 a ticket in Q4 with the mid-September token trim; how every number is
computed lives only in the notes), S17 (what's next: five cards — more AI
approvals, gathering evidence when confidence is low, a nudge before merge,
PM and Designer decisions that do not slip, slimming the demo stage; each card
is a title and one number, with what to do in the notes; each card links to the slide
that backs it — more → S13 approver report card, steadier and nothing missed → S8 on-duty
report card, faster → S14 merge kept for a human, leaner → S16 a year in numbers): scripts in each slide's
notes. The new-tools slide was dropped. S15 is a divider without notes. The former habits, traps and
metric-honesty slides were dropped; the September cost correction ($52 → $18.6)
went with them.

## S18 · Q & A

Divider, copied from the house pattern. No notes.

## S19 · Appendix

Dev and QA coverage per layer, monthly — a results slide kept for questions.
