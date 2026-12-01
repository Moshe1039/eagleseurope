---
topic_map_entry: Croatia: No One Chases Anyone for the Villa Money
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved
---

# Croatia FAQ: no one couple collects the villa money

Added one FAQ tuple to Croatia's `faq` list in `src/countries.py`:

**Q: How do we organise a multi-couple trip to Croatia without one couple chasing everyone else
for the villa money?**

A: Easily: every Eagle's exclusive private resort in Croatia is one all-inclusive price per
person, not a lump sum the organising couple has to collect and split. Each couple pays its own
share directly, a deposit to confirm and the balance before arrival, so whoever books the
Dalmatian Coast, Hvar or Istria stay never has to follow up on anyone else's half.

## Why this entry

Highest-priority actionable `not started` entry in `research/topic-map.md` as of 2026-12-01.
The topic map's own single oldest `not started` entry ("Villa vs. Hotel for a Leadership
Retreat") remains blocked on a human decision — unresolved since 2026-10-28, now 34 days running
— so it was skipped again today per the established pattern in the topic map's own prior entries
(same call made on every prior day this entry was the only one pending). Croatia and Austria were
both added 2026-11-30 as fresh, unblocked entries; Croatia is listed first, so it was taken today.

Matches the organizer money/cost-dispute pain point already shipped as FAQ entries on Italy's
page (Puglia: "without chasing everyone for money"; Tuscany: bedroom negotiation) and on France's
and Spain's pages (bedroom negotiation framing). The topic map's own research cites Next Avenue's
"How to Share a Vacation Villa and Remain Friends" (advises settling the split before booking) as
generic, recurring-problem grounding, and found no Croatia-specific villa operator
(rentluxuryvillascroatia.com, Marriott Homes & Villas, Novasol) addressing it — they price per
villa by guest count only. Croatia's FAQ list previously had two generic entries. No claim here
beyond the existing payment structure (deposit + balance, each couple pays its own share) already
stated elsewhere on the site — no price, no fabricated numbers, no villa-specific content.

## Build check

Repo's `node_modules` wasn't installed in this session (first `npm run build` failed on a
missing `@fontsource` file, unrelated to this edit). Ran `npm install` once, then `npm run
build` from the repo root after the edit — clean: "Built 12 pages + 404,
/assets/site.375807097f.css, /assets/site.de78f8d8ae.js".

## Checker verdict (2026-12-01)

**Approved.** Independently re-ran `npm run build` — clean, same output. Diff to
`src/countries.py` is exactly one new FAQ tuple appended to Croatia's `faq` list, nothing else.
Checked against `context/rules.md`: no unprovable claim (payment structure only, matches what's
already stated sitewide), no villa-specific content/consent issue, traces to the
`research/topic-map.md` entry above, organic framing only, no PII/secrets, no legal/tax claim.
`public/luxury-villas/croatia/index.html`, `public/sitemap.xml`, `public/privacy.html` and
`public/terms.html` changes are build-generated (new FAQ rendered + today's date stamp), not
manual edits outside scope.
