---
topic_map_entry: Croatia: How Many Couples Actually Fit, and What's the Shortest Trip Worth Booking?
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Croatia — group-size / trip-length FAQ

## What was added

A sixth FAQ entry on Croatia's existing page (`src/countries.py`), appended after the
"choose two regions without a long group vote" FAQ:

> **How many couples does an exclusive private resort in Croatia actually sleep, and is there a
> shortest trip worth booking?**
> There's no single answer to either question — Dalmatian Coast, Hvar and Istria exclusive
> private resorts range from an intimate base for a couple of couples up to space for a full
> group, and the right length of stay depends on how far everyone's travelling and how many of
> the experiences you want to fit in. Tell us your numbers and your dates, and we match you to
> the exclusive private resort and stay length that actually fits, rather than you guessing at a
> size or a minimum night count before you ask.

## Why this topic (from the topic map)

WebSearch on large-villa-group operators (James Villas' "villas for large groups," Simpson
Travel's large-villa pages, Isle Blue's minimum-stay FAQ) shows two questions recur constantly
for a multi-couple group: how many couples a property actually sleeps, and whether a short trip
is even bookable or everything has a long minimum stay. Across all nine `src/countries.py`
pages, only one existing FAQ (Greece's Crete entry) touches this at all, and only for the
small-group half of the question in one region. Croatia's existing FAQ list had nothing on
sizing or trip length.

## Why this framing, no invented numbers

Per `context/rules.md` rule 1 (claims must be provable today) and the topic-map entry's own
instruction, this answer deliberately names no specific bedroom count or minimum-night figure —
no agent has a real number to cite, and inventing one would be an unprovable claim. Instead it
mirrors the pattern already used for the Crete "worth it for two couples" FAQ (range language,
no fixed figure) and turns the open question into a call-to-action: tell us your numbers and
dates, we match the resort.

## Build check

Ran `npm install && npm run build` from the repo root after the edit — see today's
`reports/pulse-2026-12-28.md` for the result.
