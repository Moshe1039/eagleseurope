---
topic_map_entry: Switzerland: One All-Inclusive Price, Whether It's a Summer Chalet or a Ski Week
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved
---

# Switzerland: chalet/ski-week cost-dispute FAQ

## What was added

A new FAQ tuple appended to Switzerland's `faq` list in `src/countries.py` (after the existing
five entries — catered chalets, summer suitability, corporate offsite, choose-two-regions, chef
dietary handling):

> **How do we organise a multi-couple stay in Switzerland without one couple paying more for the
> better room?**
> Easily: every Eagle's chalet or exclusive private resort in Switzerland is one all-inclusive
> price per person, whether it's a summer week by the lake or a winter ski week — not a price
> list per room or per bed, so no couple pays extra because their room has the lake view or sits
> closer to the lift. Each couple pays its own share directly, a deposit to confirm and the
> balance before arrival, so there's no negotiation over who covers what.

## Why this entry, why now

This is the organizer bedroom/cost-dispute FAQ pattern already shipped for Italy, Portugal,
Greece, France, Spain, Croatia, Austria and Germany — applied to Switzerland, the topic map's
only `not started` entry besides the long-blocked leadership-retreat FAQ (added 2026-12-16,
following the same-day Portugal and Greece versions of this FAQ). Per the topic map's research: a
Zermatt chalet listing (Chalet Shalimar) prices a 5-bedroom chalet at a 3-bedroom rate with two
rooms locked off, showing bedroom count drives the price, and UK ski agencies quote a single
blended per-person rate regardless of room — leaving the better-room-costs-more negotiation to
the group itself. Switzerland's own dual summer/winter chalet model (like Austria's) makes the
"summer chalet or ski week" framing the natural fit, reusing Austria's exact phrasing pattern
adapted to Switzerland's voice (chalet *or* exclusive private resort, lake view *or* proximity to
the lift, since Switzerland's page already distinguishes lakeside stays from ski chalets rather
than treating them as one thing).

No price figure is given — only the payment structure (per-person pricing, deposit + balance),
per `context/rules.md` and the site's own no-price-shown rule. No unverifiable claims added. No
villa-specific content, no PII, no legal/tax claim.

## Build check

`npm install && npm run build` run from the repo root after the edit — passed cleanly: "Built 12
pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js".
