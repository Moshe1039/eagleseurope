---
topic_map_entry: Greece: Choosing Two of Four Regions Without a Long Group Vote
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Greece: Choosing Two of Four Regions Without a Long Group Vote

Added a fourth FAQ entry to Greece's `faq` list in `src/countries.py`, applying the same
decision-fatigue "choose two regions" pattern already shipped for Portugal (as "two
experiences"), France, Spain, Switzerland, Austria and Germany.

## What was added

A new `(question, answer)` tuple appended to Greece's `faq` list:

> **With Crete, the Cyclades, the Peloponnese and Corfu all on offer, how do we pick which two
> regions to build the trip around without a long group vote?**
> You don't need a group vote. Each booking comes with a choice of two experiences from a set
> list — Crete's day between Knossos, Elafonissi and Archanes' wine villages, the Cyclades'
> crossing to Delos and the Cave of Antiparos, the Peloponnese's day between Mystras and the
> Mani's tower villages, or Corfu's morning at Paleokastritsa followed by an Old Town evening —
> picked once by whoever is organising, and we build the rest of the trip around that choice.
> The group spends a few minutes deciding, not weeks weighing every option before anyone can
> book.

## Why this topic (from research/topic-map.md)

Same generalized decision-fatigue grounding as the Germany entry published the day before: no
Greece-specific source addresses choosing between regions for a group villa stay, so this
relies on the same generic group-planning research (Much Better Adventures on decision
fatigue, Nomadic Matt's "paradox of choice," Avantstay's destination-picking advice) already
used for Portugal, France, Spain, Switzerland, Austria and Germany. Greece's page names four
regions (Crete, the Cyclades, the Peloponnese, Corfu), each already carrying its own named day
from prior enrichment passes — a natural "choose two" set. None of Greece's existing four FAQs
(Crete chef confirmation, best island, Crete for two couples, Cyclades ferry logistics) touch
decision-making between regions.

## Checks against house rules

- No price stated anywhere — describes the choice mechanic only, not payment.
- No unverifiable absolute claims ("1,000+ villas" etc.) — none used.
- No villa-specific images/prices/text used — none referenced.
- Grounded in the topic-map entry "Greece: Choosing Two of Four Regions Without a Long Group
  Vote," which is itself grounded in general (non-Greece-specific) group-travel decision-fatigue
  research, consistent with how the Portugal/France/Spain/Switzerland/Austria/Germany siblings
  were grounded.
- Sells the organizing *experience* (a simplified decision), not villa amenities.
- No customer PII, no secrets.
- No legal/tax claim made.

## Build check

Ran `npm install && npm run build` from the repo root after the edit — passed clean: "Built 12
pages + 404, /assets/site.*.css, /assets/site.*.js" with no errors.
