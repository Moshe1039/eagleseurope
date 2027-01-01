---
topic_map_entry: "Greece: How Many Couples Actually Fit, and What's the Shortest Trip Worth Booking?"
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Greece — group-size / trip-length FAQ

## What was added

A seventh FAQ entry on Greece's existing page (`src/countries.py`), appended after the existing
dietary/allergy FAQ:

> **Beyond Crete, how many couples do exclusive private resorts in the Cyclades, the Peloponnese
> and Corfu actually sleep, and is there a shortest trip worth booking?**
> There's no single answer to either question — exclusive private resorts across Crete, the
> Cyclades, the Peloponnese and Corfu range from an intimate base for two couples, as with Crete
> above, up to space for a full group, and the right length of stay depends on how far everyone's
> travelling and how many of the experiences you want to fit in. Tell us your numbers and your
> dates, and we match you to the exclusive private resort and stay length that actually fits,
> rather than you guessing at a size or a minimum night count before you ask.

## Why this topic (from the topic map)

This generalizes the same gap identified for Croatia on 2026-12-28 (James Villas' "villas for
large groups," Simpson Travel's large-villa pages, Isle Blue's minimum-stay FAQ — group size and
minimum trip length recur constantly as organizer questions) to Greece, where the gap was only
*partly* filled: Crete already had one FAQ ("Is a Crete exclusive private resort worth it for
just two couples?") answering the small-group half for one region only, with nothing covering
the Cyclades, Peloponnese or Corfu, or the shortest-trip question at all.

## Why this framing, no invented numbers, and no duplication of the Crete FAQ

Per `context/rules.md` rule 1 (claims must be provable today) and the topic-map entry's own
instruction, this answer names no specific bedroom count or minimum-night figure — no agent has
a real number to cite. The question is phrased to explicitly point past the existing Crete FAQ
("Beyond Crete...") and the answer references it ("as with Crete above") rather than restating
it, so the new entry generalizes the pattern across the other three regions instead of
duplicating what Crete's FAQ already says. Mirrors the same range-language, no-fixed-figure,
"tell us your numbers and dates" structure already checker-approved for Croatia's version of
this FAQ.

## Build check

Ran `npm install && npm run build` from the repo root after the edit (node_modules was not
present in this fresh container; `npm install` completed first) — build succeeded: "Built 12
pages + 404, ...". See today's `reports/pulse-2027-01-01.md` for the full result.
