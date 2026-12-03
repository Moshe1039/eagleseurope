---
topic_map_entry: Germany: One All-Inclusive Price, Whether It's a Mosel Wine Week or a Bavarian Alps Chalet
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved
---

# Germany: bedroom/cost-dispute FAQ

## What was added

A new FAQ tuple appended to Germany's `faq` list in `src/countries.py` (after the existing two
entries — Mosel Valley confirmation, Bavarian Alps chalet confirmation):

> **How do we organise a multi-couple trip to Germany without one couple paying more for the
> better room?**
> Easily: every Eagle's exclusive private resort or chalet in Germany is one all-inclusive price
> per person, whether it's a Mosel wine week or a Bavarian Alps chalet stay, not a price list per
> room or per night, so no couple pays extra for the better room or the better view. Each couple
> pays its own share directly, a deposit to confirm and the balance before arrival, so there's no
> negotiation over who covers what.

## Why this entry, why now

This is the organizer bedroom/cost-dispute FAQ pattern already shipped for Italy (Tuscany,
Puglia), Portugal (Algarve), Greece (Crete), France, Spain, Croatia and Austria — applied to
Germany, the entry the topic map flagged as next (added 2026-12-03, status `not started`).
Germany was the last of the 9 country pages without this FAQ and also had the shortest `faq`
list on the site (two entries) before this addition. Per the topic map's research: WebSearch on
Bavarian Alps and Mosel Valley group villa/chalet rentals (Airbnb, Vrbo, Expedia, Casapilot,
Houfy listings) found every operator pricing per night or per bedroom, with no fixed per-person
price found anywhere; generic cost-splitting guidance (Houfy's "How to Split the Cost of a Group
Vacation Rental Fairly") confirms groups are left to work this out themselves — the same
generalized grounding already used for the France and Croatia FAQs, since no Germany-specific
dispute story was found either, matching those two precedents.

No price figure is given — only the payment structure (per-person pricing, deposit + balance),
per `context/rules.md` and the site's own no-price-shown rule. No unverifiable claims added. No
villa-specific content, no PII, no legal/tax claim.

## Build check

`npm install && npm run build` run from the repo root after the edit — passed cleanly: "Built 12
pages + 404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js".

## Checker verdict (2026-12-03)

**Approved.** Independently re-ran `npm install && npm run build` — clean. Diff to
`src/countries.py` touches only the Germany `faq` list (one tuple appended) — nothing else.
Checked against `context/rules.md`: no unverifiable claims, no villa-specific
images/prices/text, no PII or secrets, no legal/tax claim, no price figure (payment structure
only), traces directly to the topic-map entry above. Clear to commit and push as
`[PUBLISHED TO PRODUCTION]`.
