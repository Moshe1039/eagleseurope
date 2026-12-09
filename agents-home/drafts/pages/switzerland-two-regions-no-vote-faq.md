---
topic_map_entry: Switzerland: Choosing Two of Three Regions Without a Long Group Vote
target_audience: B2C
edit_type: faq_entry
file_edited: ../src/countries.py
status: approved
---

## Checker verdict (2026-12-09)

**Approved.** Checked: (1) independent clean `npm install && npm run build` re-run from a fresh
`node_modules`, passed with no errors; (2) `git diff` on `src/countries.py` touches only a single
new tuple appended to Switzerland's existing `faq` list — no new top-level key, no other file
touched besides the expected regenerated `public/luxury-villas/switzerland/index.html`; discarded
unrelated same-day date-churn in `public/privacy.html`, `public/terms.html` and
`public/sitemap.xml` (today's build date stamp, unrelated to this content edit, same as prior
days' publish commits only ever included the one edited country's page); (3) against
`context/rules.md`: no unprovable claim, no villa-specific content/images/pricing requiring
consent, maps directly to its topic-map entry and stays organic/experience-focused, no customer
PII or secrets, no legal/tax claim made.

# Switzerland: Choosing Two of Three Regions Without a Long Group Vote

## What was added

A new FAQ entry on Switzerland's existing `/luxury-villas/switzerland/` page (appended to the
`faq` list, after the existing corporate-offsite entry):

> **With Engadin & St. Moritz, Zermatt and Lavaux & Lake Geneva all on offer, how do we pick
> which two regions to build the trip around without a long group vote?**
> You don't need a group vote. Each booking comes with a choice of two experiences from a set
> list — Engadin & St. Moritz's lake walk to Lej da Staz or Heidi's Flower Trail, Zermatt's
> Gornergrat railway ride and Five Lakes Trail, or Lavaux & Lake Geneva's vineyard terrace walk
> between St-Saphorin and Chexbres with a winery tasting to close it — picked once by whoever is
> organising, and we build the rest of the trip around that choice. The group spends a few
> minutes deciding, not weeks weighing every option before anyone can book.

## Why

Per the topic-map entry (added 2026-12-08 by the keyword-researcher fallback pass): this is the
same decision-fatigue angle already shipped as FAQs for Portugal (2026-12-04), France
(2026-12-06) and Spain (2026-12-08). No Switzerland-specific source addresses choosing between
regions for a group stay, so this relies on the same generic group-planning advice (appoint a
decision-maker, agree the base first) used for those three prior entries. Switzerland's three
regions (Engadin & St. Moritz, Zermatt, Lavaux & Lake Geneva) each already carry their own named
day in the `regions` copy, giving a natural "choose two" set that mirrors the product's actual
"pick 2 of 6 attractions" mechanic. None of Switzerland's existing three FAQs (catered chalets,
summer suitability, corporate offsite) touched decision-making before this addition.

No price stated, no unverifiable claims, no villa-specific content, no customer PII, no
legal/tax claim — matches the pattern of the three prior decision-fatigue FAQs exactly, just
applied to Switzerland's three regions instead of four.
