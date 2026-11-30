---
topic_map_entry: Spain: One Price for the Whole Group, Not a Price Per Room
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved
---

# Spain FAQ: no room-by-room negotiation

Added one FAQ tuple to Spain's `faq` list in `src/countries.py`:

**Q: How do we organise a multi-couple trip to Spain without one couple overpaying for the
better bedroom?**

A: Simply: every Eagle's exclusive private resort in Spain is one all-inclusive price per
person, not a price list per room, so no couple pays more just because their bedroom has the
better view or the bigger bed. Each couple pays its own share directly, a deposit to confirm and
the balance before arrival, so there's no room-by-room negotiation to have in the first place.

## Why this entry

Matches the organizer bedroom/cost-dispute pain point already used to justify the Tuscany and
Puglia FAQs on Italy's page, and the FAQs already shipped on France's, Portugal's and Greece's
pages. WebSearch on villa cost-splitting (Avantstay's "assign bedrooms without drama" guide,
Houfy, Vrbo's newsroom survey) confirms this is a recurring, generic group-travel pain point —
none of the Mallorca/Ibiza/Andalusia/Costa Brava villa operators found address it with a fixed
per-person price; they all price per villa or per room. Spain's FAQ list previously had only two
generic entries. No claim here beyond the existing payment structure (deposit + balance, each
couple pays its own share) already stated elsewhere on the site — no price, no fabricated
numbers.

## Build check

Ran `npm install && npm run build` from the repo root after the edit — clean: "Built 12 pages +
404, /assets/site.375807097f.css, /assets/site.de78f8d8ae.js".

## Checker verdict (2026-11-30)

**Approved.** Independently re-ran `npm install && npm run build` — clean, same output. Diff to
`src/countries.py` is exactly one new FAQ tuple appended to Spain's `faq` list, nothing else.
Checked against `context/rules.md`: no unprovable claim (payment structure only, no number
beyond what's already stated sitewide), no villa-specific content/consent issue, traces to the
`research/topic-map.md` entry above, organic framing only, no PII/secrets, no legal/tax claim.
`public/luxury-villas/spain/index.html`, `public/sitemap.xml`, `public/privacy.html` and
`public/terms.html` changes are build-generated (new FAQ rendered + today's date stamp), not
manual edits outside scope.
