---
topic_map_entry: Portugal: Does the Private Chef Handle Dietary Restrictions and Allergies?
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved_and_published
---

# Portugal — private chef dietary/allergy FAQ

Added one `(question, answer)` tuple to the end of Portugal's `faq` list in `../src/countries.py`:

> **Can your private chef in Portugal handle allergies or dietary restrictions across the group?**
> Yes. Before you arrive, we gather everyone's dietary needs and allergies, and the chef plans
> every meal around them — from the cataplana to the grilled fish and seafood — so no one at the
> table is working around a dish that doesn't fit or asking for a separate plate.

## Why

Per the `research/topic-map.md` entry "Portugal: Does the Private Chef Handle Dietary
Restrictions and Allergies?" (added 2026-12-22): WebSearch on Algarve/Portugal villa
private-chef services (The Real Algarve, Take a Chef, Tripwix, and several individual chef
listings) shows the same pattern already used for Croatia's, Switzerland's, Austria's,
Germany's, France's and Spain's versions of this FAQ — menus are built around dietary needs and
allergies, gathered before arrival, treated as routine rather than exceptional. No
Portugal-specific operator states it as a guarantee across the Algarve, Comporta, the Douro
Valley or Sintra. Portugal's existing FAQ list (quinta-Douro confirmation, Algarve-outside-summer
timing, all-inclusive-vs-resort, itinerary-without-a-vote, bedroom-cost-dispute) had no
dietary-accommodation entry at all.

The answer ties the capability to Portugal's own table copy ("Grilled fish and seafood,
cataplana, local cheeses and wines from the Douro and Alentejo") to match the house voice used
in the other countries' versions (Spain ties to tapas/rice, Switzerland to fondue/raclette,
Germany to Bavarian chalets/Mosel wine weeks).

No price, no unverifiable claim, no villa-specific content, no customer PII.

## Build check

Ran `npm install && npm run build` from the repo root after the edit: passed clean — "Built 12
pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js".
