---
topic_map_entry: Austria: Choosing Two of Three Regions Without a Long Group Vote
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Austria: choosing two of three regions without a long group vote

## What was added

A new FAQ entry on Austria's existing `/luxury-villas/austria/` page, appended to its `faq` list
in `src/countries.py`:

> **With Tyrol, the Salzkammergut and the Wachau Valley all on offer, how do we pick which two
> regions to build the trip around without a long group vote?**
> You don't need a group vote. Each booking comes with a choice of two experiences from a set
> list — Tyrol's circular walk from Seefeld out to the historic inn at Triendlsäge, the
> Salzkammergut's day between Fuschlsee's lakeside Schloss Fuschl and an afternoon in Hallstatt's
> old town and salt mine, or the Wachau Valley's boat crossing between Dürnstein and Melk Abbey
> with a cellar-door Grüner Veltliner tasting to close it — picked once by whoever is organising,
> and we build the rest of the trip around that choice. The group spends a few minutes deciding,
> not weeks weighing every option before anyone can book.

## Why this topic (from research/topic-map.md)

Same generalized decision-fatigue grounding as the Portugal, France, Spain and Switzerland FAQs
already shipped: no Austria-specific source addresses choosing between regions for a group stay,
so this relies on the same generic group-planning advice (appoint a decision-maker, agree the
base first) already used for those four countries. Austria's page names three regions (Tyrol,
Salzkammergut, Wachau Valley), each already carrying its own named day (the Seefeld circular walk
to Triendlsäge, the Fuschlsee-to-Hallstatt day, the Dürnstein-to-Melk Abbey river crossing) — a
natural "choose two" set. None of Austria's existing three FAQs (catered chalet, Salzkammergut
summer, ski-week bedroom dispute) touch decision-making.

## Why this entry, not the leadership-retreat FAQ

The topic map's other `not started` entry ("Villa vs. Hotel for a Leadership Retreat: Privacy,
One Price, No Shared Lobby") is still explicitly blocked pending a human decision on which country
page to use (open since 2026-10-28, 44 days running as of today). This entry was the next
highest-priority unblocked `not started` entry, so it was actioned instead, per the established
pattern from every prior day this blocker has been open.

## Checks against the house style / rules

- Mirrors the Portugal/France/Spain/Switzerland "choose two regions" FAQ pattern exactly in
  structure (named regions, each with its already-published named day, picked once by the
  organiser, no group vote).
- No price shown or implied — payment structure isn't mentioned at all here since the question
  is about region choice, not payment.
- No unverifiable absolute claims ("1,000+ villas," years-of-experience language) — none used.
- Sells the organizing *experience* (decision fatigue resolved), not villa amenities.
- English only, matches existing Austria FAQ voice (short, warm, specific).
- Named places (Seefeld, Triendlsäge, Fuschlsee, Schloss Fuschl, Hallstatt, Dürnstein, Melk Abbey)
  are all already present in Austria's own `regions` entries in `src/countries.py` — nothing new
  invented, just reused from the already-enriched region descriptions.

## Build

`npm install && npm run build` run from repo root after the edit — see commit for result.
