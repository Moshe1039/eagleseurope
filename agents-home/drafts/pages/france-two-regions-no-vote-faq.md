---
topic_map_entry: France: Picking Two of Four Regions Without a Long Group Vote
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: published
---

# France FAQ: picking two regions without a long group vote

## What was added

A new FAQ tuple appended to France's `faq` list in `../src/countries.py`:

> **Q:** With Provence, the Côte d'Azur, the Dordogne and Bordeaux all on offer, how do we pick
> which two regions to build the trip around without a long group vote?
>
> **A:** You don't need a group vote. Each booking comes with a choice of two experiences from a
> set list — Provence's market-and-ochre-village day, the Côte d'Azur's hill-village-and-coastal-
> path day, a Dordogne canoe-and-market day, or a Bordeaux château tasting — picked once by
> whoever is organising, and we build the rest of the trip around that choice. The group spends a
> few minutes deciding, not weeks weighing every option before anyone can book.

## Why this topic (from research/topic-map.md)

Same decision-fatigue pattern already shipped for Portugal on 2026-12-04, applied to France.
WebSearch on group-trip decision fatigue (Avantstay's "how to plan a group vacation without
falling apart" and "first-time group trip planner's guide," Simpson Travel's note that being the
organizer "can suck up hours in research") confirms large groups stall when faced with too many
open-ended choices, and the practical fixes these generic sources suggest (limit the shortlist,
assign a deadline, let one person decide) all describe working around a problem this product's
"pick 2 of 6" structure avoids by design.

France's four regions (Provence, Côte d'Azur, Dordogne, Bordeaux) each already carry a named,
distinct day in their region descriptions (market-and-ochre-village, hill-village-and-coastal-
path, canoe-and-market, château tasting) — a natural "choose two" set — and none of France's
existing three FAQs (chef confirmation, lavender timing, bedroom dispute) touched decision-making
at all before this edit.

## Notes on claims and grounding

- No price stated anywhere, per `context/rules.md` — only the structure (one choice, made once,
  by the organiser).
- No unverifiable absolute claims used.
- The "choice of two experiences" mechanic is grounded in `context/business-summary.md`'s product
  description ("the customer picks 2 attractions out of 6"), not invented — same grounding used
  for Portugal's equivalent FAQ. The literal number ("six") is left out of the copy itself, same
  as Portugal's FAQ, since no country page states a literal six-item list; instead the FAQ names
  the four real regional day-experiences already present on France's own page.
- No villa-specific content (images, prices, descriptive text) used — nothing requiring owner
  consent.
- Matches house voice: short, warm, specific, no generic travel-blog language, sells the
  organizing experience rather than villa amenities.

## Build check

Ran from repo root (`npm install && npm run build`) — succeeded: "Built 12 pages + 404,
/assets/site.375807097f.css, /assets/site.de78f8d8ae.js", no errors.
