---
topic_map_entry: Spain: Does the Private Chef Handle Dietary Restrictions and Allergies?
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Spain — private chef dietary/allergy FAQ

Added one `(question, answer)` tuple to the end of Spain's `faq` list in `../src/countries.py`:

> **Can your private chef in Spain handle allergies or dietary restrictions across the group?**
> Yes. Before you arrive, we gather everyone's dietary needs and allergies, and the chef plans
> every meal around them — from the tapas spread to the rice cooked over fire — so no one at the
> table is working around a dish that doesn't fit or asking for a separate plate.

## Why

Per the `research/topic-map.md` entry "Spain: Does the Private Chef Handle Dietary Restrictions
and Allergies?" (added 2026-12-22): WebSearch on Spanish villa private-chef services (Fantasia
Villas, Tripwix) confirms the same industry-wide norm already used for Croatia's, Switzerland's,
Austria's, Germany's and France's versions of this FAQ — chefs routinely cover vegetarian, vegan,
gluten-free, kosher, halal and allergy-sensitive menus, gathered in a pre-arrival consultation.
No Spain-specific villa operator states this as a guarantee on a destination page. Spain's
existing FAQ list had no dietary-accommodation entry despite being one of the last four country
pages (with Portugal, Greece and Italy) missing it.

The answer ties the capability to Spain's own table copy ("tapas to start, rice cooked over
fire") to match the house voice used in the other countries' versions (Austria ties to fondue/
raclette, Germany to Bavarian chalets/Mosel wine weeks).

No price, no unverifiable claim, no villa-specific content, no customer PII.

## Build check

Ran `npm install && npm run build` from the repo root after the edit: passed clean — "Built 12
pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js".
