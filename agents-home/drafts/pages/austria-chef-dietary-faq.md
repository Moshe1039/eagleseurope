---
topic_map_entry: Austria: Does the Private Chef Handle Dietary Restrictions and Allergies?
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved
---

# Austria: chef/dietary-accommodation FAQ

## What was added

A new FAQ tuple appended to Austria's `faq` list in `src/countries.py`:

> **Can your private chef in Austria handle allergies or dietary restrictions across the group,
> especially for a ski week?**
> Yes. The sooner you tell us — ideally when you first enquire, rather than waiting until just
> before arrival — the easier it is for the chef to plan around a serious allergy or several
> different restrictions at once, whether you're staying for a summer week on the lakes or a
> catered ski week in Tyrol. Every breakfast and dinner is then built around what the group
> actually needs, so no one is working around a shared pot or a menu that doesn't fit.

## Why

Per `research/topic-map.md`'s "Austria: Does the Private Chef Handle Dietary Restrictions and
Allergies?" entry (added 2026-12-19 by the keyword-researcher fallback pass): the
chef/dietary-accommodation FAQ pattern has only shipped for Croatia (2026-12-05) and Switzerland
(2026-12-14) so far; 7 countries still lacked it. Austria was picked first of three new entries
added today because it shares Switzerland's dual summer/winter chalet model, and WebSearch on
catered chalet dietary handling (igluski.com, skiworld.co.uk's dedicated `/dietary-requests`
page, Quarterdeck's chalet-chef-hire checklist) surfaced a detail not used in Croatia's or
Switzerland's versions: operators say a serious or multi-restriction allergy should be raised at
enquiry, before the booking is confirmed, not just gathered later — this FAQ uses that framing.
Austria's existing FAQ list (catered chalet, Salzkammergut summer, ski-week bedroom dispute,
choose-two-regions) had no dietary entry at all.

## Scope check

Only this one FAQ tuple was added, to the existing Austria entry's `faq` list in
`src/countries.py`. No other file touched, no region/intro copy changed, no new country or page
type. No price, claim, or customer data included.

## Checker verdict — Approved (2026-12-19)

- Step 0: independently re-ran `npm install && npm run build` from repo root — exits clean, no
  errors. Diffed the change: touches only the Austria `faq` list addition in `src/countries.py`,
  plus the expected regenerated build output (`public/luxury-villas/austria/index.html`,
  `public/sitemap.xml`, `public/privacy.html`, `public/terms.html` — the latter three only change
  a "last updated" date stamp and per-page `lastmod`, same pattern as every prior
  `[PUBLISHED TO PRODUCTION]` commit, e.g. `99b7718`). No other file, no new top-level key, no
  `server/`/`wrangler.toml`/`build.py` change.
- Claims: no absolute/unverifiable claim ("1,000+..." etc.). "Yes" + a process description
  (raise it at enquiry) is a service-structure statement Eagle's Europe can actually deliver, not
  a quantified claim.
- Villa consent: no villa image, price, or descriptive text used.
- Research grounding: maps directly to `research/topic-map.md`'s "Austria: Does the Private Chef
  Handle Dietary Restrictions and Allergies?" entry (2026-12-19). Organic-only framing preserved;
  this is a destination-experience/service FAQ, not villa-amenity copy.
- Data handling: no customer PII, no API key or secret.
- Legal/tax: no legal or tax claim made.

**Approved.** Commit message and the day's report both get the `[PUBLISHED TO PRODUCTION]`
prefix per `context/permissions.md`.
