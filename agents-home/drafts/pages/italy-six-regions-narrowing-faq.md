---
topic_map_entry: Italy: Narrowing Six Regions Down Before Anyone Has to Vote
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Italy: narrowing six regions down before anyone has to vote

## What was added

A new FAQ tuple appended to Italy's `faq` list in `src/countries.py` (after the existing
booking-lead-time entry):

> **With six regions to choose from — Tuscany, the Amalfi Coast, Puglia, Sicily, Lake Como and
> Sardinia — how do we narrow it down without everyone weighing in on all six?**
> Don't debate all six at once. Whoever is organising rules out three or four on gut feel alone —
> hills or coast, a first visit or a favourite returned to — which usually leaves two real
> contenders worth putting to the group. That's the decision that matters; which two experiences
> you add once the region is chosen takes a few minutes, not weeks, from a short list for that
> region alone. Shrink the list first, then decide, and the whole thing stays a conversation, not
> a vote.

## Why this entry, and why this framing

Per `research/topic-map.md`'s "Italy: Narrowing Six Regions Down Before Anyone Has to Vote" entry
(added 2026-12-14): every other country page already has a "choose two regions without a long
group vote" FAQ using a straight either/or framing (Portugal, France, Spain, Switzerland, Austria,
Germany, Greece, Croatia), but Italy's page has six regions, not three or four — a mechanical copy
of "pick between these two" doesn't fit a six-way choice. The topic map's own research (Nomadic
Matt's "paradox of choice" piece, a 2017 Emerald Publishing chapter on tourist choice-overload
naming "reducing choice-set complexity" as a distinct remedy, Atlassian's decision-fatigue
guidance on sequencing choices) points to a different fix in kind: shrink the list first, then
decide between what's left — not a straight A-or-B choice.

This FAQ deliberately does **not** restate the mechanical "choose two of X" pattern used
elsewhere. It frames the six regions as something to narrow with a quick elimination pass before
the group discusses anything, and keeps the existing "pick two experiences" product mechanic as
the smaller, secondary decision inside whichever region is chosen — distinct from Italy's existing
"which region is best" FAQ (a direct recommendation) and its Puglia/Tuscany cost-dispute FAQs
(money, not decision-making).

## Build check

Ran `npm install && npm run build` from the repo root after the edit — exited clean: "Built 12
pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js".
