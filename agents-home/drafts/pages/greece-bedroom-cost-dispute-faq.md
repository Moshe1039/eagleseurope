---
topic_map_entry: Greece: One All-Inclusive Price, Not a Price Per Room
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved_published
---

# Greece FAQ: bedroom/cost-dispute angle

## What was added

A new FAQ tuple appended to Greece's `faq` list in `src/countries.py`:

**Q: How do we organise a multi-couple trip to Greece without one couple paying more for the
better bedroom?**

A: Easily: every Eagle's exclusive private resort in Greece is one all-inclusive price per
person, not a price list per room, so no couple pays more just because their bedroom in Crete,
the Cyclades, the Peloponnese or Corfu has the better view. Each couple pays its own share
directly, a deposit to confirm and the balance before arrival, so there's no room-by-room
negotiation to have in the first place.

## Why

Reading `../src/countries.py` directly showed Greece still lacked the bedroom/cost-dispute
organizer-pain-point FAQ already shipped for Italy, France, Spain, Croatia, Austria and Germany.
Per the 2026-12-16 topic-map pass, three countries were still missing it — Portugal, Greece and
Switzerland — with Portugal picked first that day for having the shortest FAQ list. Greece is
next: its FAQ list (5 entries before this edit) was the second-shortest of the remaining two.

WebSearch grounding (see `research/topic-map.md`'s "Greece: One All-Inclusive Price, Not a Price
Per Room" entry, added 2026-12-16): Greek villa listings found (Villanovo's large-group Crete and
Mykonos properties, Marriott Homes & Villas' 752 large-group Greek listings) price per villa, per
night only, with no breakdown of how a group should divide that nightly figure between couples
with different-sized bedrooms. No Greece-specific source addresses the dispute itself — the same
generalized gap already closed for France, Croatia and Germany using the same underlying
reasoning rather than a destination-specific source.

## Compliance check against context/rules.md

- No unverifiable claim ("1,000+ verified villas," years-of-experience language) — none used.
- No price or number stated — only payment *structure* (deposit + balance, each couple pays its
  own share), matching the product's actual terms per `context/business-summary.md`.
- No villa image/price/text used without consent — none used; this is original copy about the
  payment structure, not any specific villa's content.
- Traces to a `research/topic-map.md` entry (see above) — added 2026-12-16, acted on today.
- Organic framing only, no paid-acquisition language.
- No customer PII, no API keys/secrets.
- No legal/tax claim made.

## Build check

Ran `npm install && npm run build` from the repo root after the edit: succeeded cleanly — "Built
12 pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js" — no errors.
(`node_modules` was missing in this container at session start — a fresh clone's dependencies had
never been installed, unrelated to this content edit — so `npm install` was run once first to
make the build runnable at all.)
