---
topic_map_entry: "Italy: Does the Private Chef Handle Dietary Restrictions and Allergies?"
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Italy dietary/allergy FAQ

## What changed

Added a new `(question, answer)` tuple to the end of Italy's existing `"faq"` list in
`src/countries.py`:

> "Can your private chef in Italy handle allergies or dietary restrictions across the group?" —
> "Yes. Before you arrive, we gather everyone's dietary needs and allergies, and the chef plans
> every meal around them — from the hand-made pasta to the market vegetables and local olive oil
> — so no one at the table is working around a dish that doesn't fit or asking for a separate
> plate."

This closes the one remaining gap in the dietary/allergy FAQ rollout that has already shipped,
in the same question/answer pattern, on all eight other country pages (France, Spain, Portugal,
Greece, Croatia, Switzerland, Austria, Germany). Italy was the only country still missing it.
The answer's food references ("hand-made pasta," "market vegetables," "local olive oil") are
pulled directly from Italy's own existing `"table"` field, not copied from another country's
wording, so the new entry reads as Italy-specific rather than a templated repeat.

## Why (from `research/topic-map.md`)

A direct re-read of `../src/countries.py` (no WebSearch needed — the gap is visible in the file
itself) showed Italy's six existing FAQ entries never mention dietary needs or allergies, while
every other one of the nine countries already has this exact FAQ, checker-approved and
published. Italy is described as the most-requested destination in its own intro copy
("Tuscany... our most requested journey"), making this the single highest-value remaining gap
in an already-validated pattern, not a new, unproven angle.

## Checks against `context/rules.md`

1. **Claims** — no absolute/unverifiable numbers or superlatives. The claim made ("we gather
   dietary needs before arrival, the chef plans around them") matches the operational claim
   already approved eight times for other countries — nothing new or unverifiable is asserted
   here.
2. **Villa consent** — no villa images, prices, or descriptive text used; this is a service/
   process answer, not villa-specific content.
3. **Research grounding** — traces directly to the "Italy: Does the Private Chef Handle Dietary
   Restrictions and Allergies?" entry in `research/topic-map.md`. Sells the service experience,
   not villa amenities. No paid-acquisition framing.
4. **Data handling** — no customer PII, no secrets/keys.
5. **Legal/tax** — no legal or tax claim made (no claim of certified kosher/halal kitchen
   supervision or similar — deliberately kept to the same general "we plan around your group's
   needs" framing already used elsewhere, to avoid overclaiming a certification Eagle's Europe
   doesn't document).

## No price stated

Payment structure isn't mentioned in this edit at all — nothing to check there.

## Build check (writer)

`npm install && npm run build` from the repo root succeeded after the edit, no errors.
