# Draft record — Greece: How Many Couples Actually Fit, and What's the Shortest Trip Worth Booking?

- Topic-map entry: "Greece: How Many Couples Actually Fit, and What's the Shortest Trip Worth
  Booking?" (added 2026-12-30, status was `not started`)
- Target audience: B2C
- Page: existing Greece page, `src/countries.py`, new entry appended to the `faq` list
- Type: new FAQ entry (group-size/trip-length matching angle, generalized across Crete, the
  Cyclades, the Peloponnese and Corfu), same pattern already shipped for Croatia on 2026-12-28

## Why this topic (from the topic map)

This generalizes the Croatia group-size/trip-length gap (2026-12-28) to Greece. Greece's FAQ
list already has one entry that partly covers this — "Is a Crete exclusive private resort worth
it for just two couples?" — but that answers only the small-group half of the question, and only
for Crete. Nothing in Greece's FAQ list addresses the Cyclades, Peloponnese or Corfu, or the
shortest-trip-length question at all.

## Draft FAQ text

**Q: How many couples does an exclusive private resort in Greece actually sleep, and is there a
shortest trip worth booking?**

A: It depends on the region — Crete's exclusive private resorts range from an intimate home for
two couples up to space for a full group, and the Cyclades, the Peloponnese and Corfu span a
similar range, so there's no single sleeps-this-many number across all four. The right length of
stay depends on how far everyone's travelling and how many of the regions' experiences you want
to fit in. Tell us your numbers and your dates, and we match you to the exclusive private resort
and stay length that actually fits, rather than you guessing at a size or a minimum night count
before you ask.

## Checker gate (context/rules.md)

- **Claims must be provable today (rule 1):** no invented bedroom count or minimum-night figure —
  the answer deliberately stays at "tell us your numbers, we match you," same approach as the
  Croatia version of this FAQ, and avoids restating the Crete FAQ's specific "two couples up to a
  full group" framing as if it applied identically to the other three regions (it generalizes the
  shape of the answer, not the exact Crete figures, to the Cyclades/Peloponnese/Corfu).
- **No villa content without consent (rule 2):** n/a — no specific villa referenced.
- **Grounded in approved research (rule 3):** traces directly to the topic-map entry below, which
  itself traces to the Croatia precedent (2026-12-28) and the same large-villa-group competitor
  pattern (James Villas, Simpson Travel, Isle Blue) cited there. Organic framing only, no paid-
  acquisition language. About the group's own trip-planning experience, not villa amenities.
- **Data handling (rule 4):** no customer PII anywhere in this file or the topic map.
- **Legal/tax (rule 5):** not applicable to this FAQ.

## Build

`npm run build` run clean before (baseline, after `npm install`) and after this edit — see the
day's report for the exact diff scope (only `src/countries.py`'s Greece `faq` list, plus the
build's own date-stamped output in `public/`).

## Status

Checker review pending — see `reports/pulse-2026-12-31.md` for the verdict.
