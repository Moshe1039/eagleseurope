---
topic_map_entry: Austria: One All-Inclusive Price, Whether It's a Lakeside Chalet or a Ski Week
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: pending_checker_review
---

# Austria: ski-week cost-dispute FAQ

## What was added

A new FAQ tuple appended to Austria's `faq` list in `src/countries.py` (after the existing two
entries — catered-chalet confirmation and Salzkammergut-summer description):

> **How do we organise a multi-couple ski week in Austria without one couple paying more for the
> better room?**
> Easily: every Eagle's catered chalet in Austria is one all-inclusive price per person, whether
> it's a summer week by the lake or a winter ski week in Tyrol — not a price list per room or per
> bed, so no couple pays extra because their room is closer to the lift or has the better view.
> Each couple pays its own share directly, a deposit to confirm and the balance before arrival,
> so there's no negotiation over who covers what.

## Why this entry, why now

This is the organizer bedroom/cost-dispute FAQ pattern already shipped for Italy (Tuscany,
Puglia), Portugal (Algarve), Greece (Crete), France, Spain and Croatia — applied to Austria,
the entry the topic map flagged as next (added 2026-11-30, status `not started`). Per the topic
map's research: a Mumsnet ski-chalet cost-sharing thread shows the same dispute extends into
catered ski chalets (who pays more for a room closer to the slopes), and no Austria chalet
operator found prices per person rather than per chalet/per bed. Austria was picked over Germany
because it was the thinner of the two remaining country pages without this FAQ, and the
ski/chalet framing gives a distinct angle (room-to-lift proximity) rather than restating the
Mediterranean-villa framing used five times already.

No price figure is given — only the payment structure (per-person pricing, deposit + balance),
per `context/rules.md` and the site's own no-price-shown rule. No unverifiable claims added. No
villa-specific content, no PII, no legal/tax claim.

## Build check

`npm install && npm run build` run from the repo root after the edit — passed cleanly: "Built 12
pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js".
