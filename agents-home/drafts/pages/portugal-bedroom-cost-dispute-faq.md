---
topic_map_entry: Portugal: One All-Inclusive Price, Not a Price Per Room
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Portugal FAQ: bedroom/cost-dispute angle

## What was added

A new FAQ tuple appended to Portugal's `faq` list in `src/countries.py`:

**Q: How do we organise a multi-couple trip to Portugal without one couple paying more for the
better bedroom?**

A: Easily: every Eagle's exclusive private resort in Portugal is one all-inclusive price per
person, not a price list per room, so no couple pays more just because their bedroom in the
Algarve, Comporta, the Douro or Sintra has the better view. Each couple pays its own share
directly, a deposit to confirm and the balance before arrival, so there's no room-by-room
negotiation to have in the first place.

## Why

Reading `../src/countries.py` directly (per `context/business-summary.md` and the
keyword-researcher's own directive) showed that the bedroom/cost-dispute organizer-pain-point FAQ
— already shipped for Italy, France, Spain, Croatia, Austria and Germany — was missing from
Portugal, Greece and Switzerland. Portugal was picked first because its FAQ list (4 entries before
this edit) was the shortest of the three.

WebSearch grounding (see `research/topic-map.md`'s "Portugal: One All-Inclusive Price, Not a Price
Per Room" entry, added 2026-12-16): no Algarve/Portugal villa operator found offers a fixed
per-person price — one Algarve listing (sun-hat-villas.com's "Casa Rebela") itemizes optional
add-ons (air-conditioning, a security deposit, a per-guest group deposit, the Portuguese tourist
tax) on top of the base rental, leaving the group to work out its own split. The same generic
cost-splitting guide already used to justify the France, Croatia and Germany versions of this FAQ
(Houfy's "How to Split the Cost of a Group Vacation Rental (Fairly)") surfaced again, confirming
the pain point generalizes across destinations rather than being specific to any one operator.

## Compliance check against context/rules.md

- No unverifiable claim ("1,000+ verified villas," years-of-experience language) — none used.
- No price or number stated — only payment *structure* (deposit + balance, each couple pays its
  own share), matching the product's actual terms per `context/business-summary.md`.
- No villa image/price/text used without consent — none used; this is original copy about the
  payment structure, not any specific villa's content.
- Traces to a `research/topic-map.md` entry (see above) — added same day.
- Organic framing only, no paid-acquisition language.
- No customer PII, no API keys/secrets.
- No legal/tax claim made.

## Build check

Ran `npm install && npm run build` from the repo root after the edit: succeeded cleanly — "Built
12 pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js" — no errors.
