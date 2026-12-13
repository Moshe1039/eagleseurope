---
topic_map_entry: Croatia: Choosing Two of Three Regions Without a Long Group Vote
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Croatia: Choosing Two of Three Regions Without a Long Group Vote

Added a fifth FAQ entry to Croatia's `faq` list in `src/countries.py`, applying the same
decision-fatigue "choose two regions" pattern already shipped for Portugal, France, Spain,
Switzerland, Austria, Germany and Greece.

## What was added

A new `(question, answer)` tuple appended to Croatia's `faq` list:

> **With the Dalmatian Coast, Hvar and Istria all on offer, how do we pick which two regions to
> build the trip around without a long group vote?**
> You don't need a group vote. Each booking comes with a choice of two experiences from a set
> list — the Dalmatian Coast's speedboat day through the Blue Cave, Hvar town and the Pakleni
> Islands, Hvar's lavender-rows morning or Pakleni sailing day, or Istria's truffle hunt near
> Motovun, Grožnjan's hilltop lanes or a Malvazija tasting — picked once by whoever is
> organising, and we build the rest of the trip around that choice. The group spends a few
> minutes deciding, not weeks weighing every option before anyone can book.

## Why this topic (from research/topic-map.md)

Same generalized decision-fatigue grounding as the Germany/Greece entries published the two days
before: no Croatia-specific source addresses choosing between regions for a group villa stay, so
this relies on the same generic group-planning research (Much Better Adventures on decision
fatigue, Nomadic Matt's "paradox of choice," Avantstay's destination-picking advice) already used
for the six prior sibling entries. Croatia's page names three regions (Dalmatian Coast, Hvar,
Istria), each already carrying its own named day from prior enrichment passes — a natural
"choose two" set. None of Croatia's existing four FAQs (general suitability, boat-day add-on,
bedroom-money dispute, chef dietary handling) touch decision-making between regions.

## Checks against house rules

- No price stated anywhere — describes the choice mechanic only, not payment.
- No unverifiable absolute claims ("1,000+ villas" etc.) — none used.
- No villa-specific images/prices/text used — none referenced.
- Grounded in the topic-map entry "Croatia: Choosing Two of Three Regions Without a Long Group
  Vote," which is itself grounded in general (non-Croatia-specific) group-travel decision-fatigue
  research, consistent with how the Portugal/France/Spain/Switzerland/Austria/Germany/Greece
  siblings were grounded.
- Sells the organizing *experience* (a simplified decision), not villa amenities.
- No customer PII, no secrets.
- No legal/tax claim made.

## Build check

Ran `npm install && npm run build` from the repo root after the edit — passed clean: "Built 12
pages + 404, /assets/site.*.css, /assets/site.*.js" with no errors.
