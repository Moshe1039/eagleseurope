---
topic_map_entry: Greece: Does the Private Chef Handle Dietary Restrictions and Allergies?
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved_and_published
---

# Greece — new FAQ entry: private chef dietary/allergy handling

## What was added

A new `(question, answer)` tuple appended to Greece's `"faq"` list in `../src/countries.py`:

> **Can your private chef in Greece handle allergies or dietary restrictions across the group?**
> Yes. Before you arrive, we gather everyone's dietary needs and allergies, and the chef plans
> every meal around them — from the grilled fish and slow-cooked lamb to the island salads — so
> no one at the table is working around a dish that doesn't fit or asking for a separate plate.

## Why this topic (from `research/topic-map.md`)

WebSearch on Greek villa private-chef services (Fantasia Villas, Grecotel, Emma Villas, several
Crete-based chef listings) confirms the same industry-wide pattern already used to justify the
Croatia, Switzerland, Austria, Germany, France, Spain and Portugal versions of this FAQ: guests
are asked to flag allergies or preferences before booking, and chefs explicitly list vegan,
gluten-free, kosher-friendly and allergy-sensitive cooking as standard. No Greece-specific
operator (searched across Crete, the Cyclades, the Peloponnese and Corfu) states this as a
guarantee on a destination page. Greece's existing FAQ list (Crete chef, best island, Crete for
two couples, Cyclades ferry logistics, choose-two-regions, bedroom-cost-dispute) had no
dietary-accommodation entry at all — the last of the nine country pages to get this FAQ.

## Voice/format matching

Followed the exact phrasing pattern used for Croatia/Switzerland/Germany/Spain/Portugal's
versions of this FAQ ("Before you arrive, we gather everyone's dietary needs and allergies, and
the chef plans every meal around them..."), substituting Greece's own table copy ("grilled fish,
slow-cooked lamb, local cheeses, olive oil" from the `"table"` field) in place of each country's
own signature dishes, matching how the France/Spain/Portugal/Croatia versions each reference
their own cuisine (tapas, cataplana, fondue/raclette) rather than reusing generic language.

## Scope

Only `src/countries.py`'s Greece `faq` list was touched — no new region, no new country, no
change to `regions`/`intro`/`table`/`season`, nothing outside this one file.
