---
topic_map_entry: Portugal: Picking Your Two Experiences Without the Group Vote Dragging On
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Portugal FAQ: deciding what to do without a long group vote

## What was added

A new FAQ tuple appended to Portugal's `faq` list in `../src/countries.py`:

> **Q:** With so many ways to spend a day between the Algarve, Comporta, the Douro and Sintra,
> how do we agree on an itinerary without weeks of group chat?
>
> **A:** There's no group vote to run. Each booking comes with a choice of two experiences from
> a set list — a quinta crossing in the Douro, a Sintra palace day, time on the water from the
> Algarve or Comporta — picked once by whoever is organizing, and we build the rest of the trip
> around that choice. The group spends a few minutes deciding, not weeks weighing every option
> before anyone can book.

## Why this topic (from research/topic-map.md)

Decision fatigue in group trip planning is a real, recurring friction point, per generic
travel-planning sources (Much Better Adventures on decision fatigue, Nomadic Matt's "paradox of
choice" piece, a TU Delft thesis on couples overwhelmed by too many options, and Avantstay's own
advice to give the trip leader veto power over a few key items). None of this is destination- or
operator-specific — the same kind of generalized grounding already used for the bedroom/
cost-dispute FAQs on Italy, France, Spain, Croatia, Austria and Germany — but applied here to a
different pain point: which experiences to pick, not how to split the cost.

Eagle's Europe's own product structure (one package, pick two experiences, per
`context/business-summary.md`) is a direct, built-in answer to that exact friction. No country
page previously had an FAQ explaining how the group actually makes that choice. Portugal was
picked per the topic-map entry's own reasoning: its FAQ list (3 entries before this edit) had
room, and none of its existing FAQs touched decision-making — only logistics (Douro quintas) and
timing (Algarve off-season).

## Notes on claims and grounding

- No price stated anywhere, per `context/rules.md` and the content-writer brief — only the
  structure (one choice, made once, by the organizer).
- No unverifiable absolute claims ("1,000+ verified villas," etc.) — none used here.
- The "choice of two experiences" mechanic is grounded in `context/business-summary.md`'s
  product description ("the customer picks 2 attractions out of 6"), not invented. The specific
  number ("six") is deliberately left out of the FAQ copy itself, since no country page states a
  literal six-item list anywhere in `../src/countries.py` today — the FAQ names the real regional
  experiences already present on Portugal's own page (Douro quinta crossing, Sintra palace day,
  Algarve/Comporta water days) instead of a number that doesn't appear in the site copy
  elsewhere.
- No villa-specific content (images, prices, descriptive text) used — nothing requiring owner
  consent.
- Matches house voice: short, warm, specific, no generic travel-blog language, no amenities-first
  pitch — sells the organizing experience, consistent with the content-writer brief.

## Build check

Ran from repo root (`npm install && npm run build`) — succeeded: "Built 12 pages + 404,
/assets/site.375807097f.css, /assets/site.de78f8d8ae.js", no errors.
