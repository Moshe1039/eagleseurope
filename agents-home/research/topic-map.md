# Topic map

Owner: keyword-researcher agent. Refresh: monthly, or on request.

This file is the single source of truth for "is this topic worth writing about." The
content-writer only drafts pages for topics listed here, and the checker rejects any draft that
doesn't trace back to an entry below.

**Research note (2026-10-18):** eagleseurope.com was not reachable from this sandbox
(`WebFetch` returned `ENOTFOUND` — this container's network policy doesn't allow it). This pass
is grounded in `context/business-summary.md`'s product description plus WebSearch results on
real competitor pages and search behavior, not a direct look at the live site's current pages.
Re-check against the live site's actual content before the content-writer finalizes a draft, in
case a page already exists on a topic below.

Entries are ordered by priority — take the top `not started` entry next.

```
## <topic / page idea>

- Target audience: B2C | B2B
- Why this topic: <what search behavior or competitor gap justifies it>
- Suggested page type: landing page | area/experience guide
- Status: not started | drafted | published
```

---

## One Price, Six Experiences: A Multi-Couple Puglia Escape

**Correction (2026-10-18, same day):** this entry originally proposed a standalone landing page,
written before the researcher had confirmed the real site structure. Puglia already has its own
page — it's a region inside `/luxury-villas/italy/`, defined in `src/countries.py`. The
underlying research (organizer pain point, no-competitor-combines-this-angle gap) was still
real and used, just integrated correctly: as a new FAQ entry on Italy's existing page instead of
a new page. See the `[PUBLISHED TO PRODUCTION]` commit on `main` from today. The original draft
at `drafts/pages/puglia-multi-couple-escape.md` is kept for the record but superseded — don't
act on it as if it's still pending.

- Target audience: B2C
- Why this topic: Searches around "Puglia villa group" return almost exclusively per-villa
  rental listings (wanderlustchloe.com, agriturismo.net, wheretostay.com) quoting nightly rates
  and amenities, plus a thin layer of generic blog itineraries (Ostuni–Alberobello–Monopoli–
  Polignano a Mare loop). None of the ranking pages frame a single curated, all-inclusive group
  package with a fixed scope of experiences to choose from — every competitor result is selling
  a specific property or a generic sightseeing list, not a decision-simplifying package for a
  group of couples. This is the clearest whitespace of the four destinations: high query
  specificity ("group-friendly accommodations Puglia", "Puglia villa sleeps 18") shows real
  organizer intent, but the all-inclusive/pick-your-experiences angle is unaddressed.
- Suggested page type: ~~landing page~~ — corrected to: new FAQ entry on the existing Italy page
- Status: **published** — as an Italy FAQ entry, not the standalone page originally planned
  (see correction note above and `src/countries.py`'s Italy `faq` list)

## Planning a Multi-Couple Tuscany Trip Without the Group-Chat Chaos

**Correction (2026-10-19):** per `context/business-summary.md`'s real site structure, Tuscany is
a region inside Italy's existing `/luxury-villas/italy/` page, not a standalone route — so this
shipped as a new FAQ entry on Italy's page (bedroom/cost-dispute angle, distinct from the
existing Puglia FAQ right above it, which covers "chasing everyone for money" rather than
bedroom allocation), not the landing page originally suggested below. See
`drafts/pages/tuscany-group-organizing-faq.md` for the full record.

- Target audience: B2C
- Why this topic: Competing results (villasofdistinction.com's "Couples/Groups" collection
  pages) explicitly acknowledge the organizer's pain point — avoiding disputes over bedrooms,
  splitting costs — but resolve it only by listing more villas at more price points, which
  pushes the decision burden back onto the one couple organizing the trip. The repeated
  framing of "cost-splitting" and "avoiding disputes" across multiple competitor snippets is a
  recurring pain signal strong enough to anchor a page that sells the *organizing experience*
  (one fixed price per person, no line-item haggling) rather than a villa spec sheet.
- Suggested page type: ~~landing page~~ — corrected to: new FAQ entry on the existing Italy page
- Status: **published** — as an Italy FAQ entry (bedroom/cost-dispute angle), checker-approved
  2026-10-19, see `drafts/pages/tuscany-group-organizing-faq.md` and the
  `[PUBLISHED TO PRODUCTION]` commit on `main` from today.

## All-Inclusive, Without the Resort: An Algarve Villa Escape for Couples 40+

**Correction (2026-10-20):** per the real site structure in `context/business-summary.md`, the
Algarve is a region inside Portugal's existing `/luxury-villas/portugal/` page, not a standalone
route — so this shipped as a new FAQ entry on Portugal's page (same correction pattern as the
Puglia and Tuscany entries above), not the landing page originally suggested below. See
`drafts/pages/algarve-all-inclusive-not-a-resort-faq.md` for the full record.

- Target audience: B2C
- Why this topic: Search results split cleanly into two unconnected categories — adults-only
  all-inclusive *hotels* (TUI BLUE Falésia, Tivoli Alvor) and self-catering group *villas* with
  optional concierge add-ons (private chef, massage, yoga arranged on request, per
  villanovo.com and similar). One source states plainly that the Algarve historically has far
  fewer all-inclusive resorts than Spain, Turkey, or Egypt. No result combines "villa privacy
  for a group" with "all-inclusive, nothing to arrange yourself" — that gap maps directly onto
  this product's actual structure and is worth claiming before a competitor notices it.
- Suggested page type: ~~landing page~~ — corrected to: new FAQ entry on the existing Portugal
  page
- Status: **published** — as a Portugal FAQ entry, checker-approved 2026-10-20, see
  `drafts/pages/algarve-all-inclusive-not-a-resort-faq.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` (`e633f75`) from that day. **Bookkeeping correction (2026-10-21):** this
  entry was left at `drafted` after it actually published on 2026-10-20 — the `[PUBLISHED TO
  PRODUCTION]` commit and that day's report both confirm it went live same-day. Fixed here so
  the next pass doesn't mistake this for still-pending.

## Two Couples, One Villa: A Crete Retreat Where You Choose the Excursions

- Target audience: B2C
- Why this topic: The closest direct comp found is a Grecotel hotel package (Caramel, a
  two-bedroom suite "particularly well-suited to two couples or close friends") — a hotel
  operator explicitly targeting the two-couple segment, which confirms real demand for that
  exact group shape, but it's a hotel room, not a private villa experience with a choice of
  outings. That's a specific, high-intent gap: the audience segment is proven to exist and be
  targetable, but no villa-based competitor is addressing it with an all-inclusive, pick-your-
  excursions package.
- Suggested page type: ~~landing page~~ — corrected to: new FAQ entry on the existing Greece
  page (Crete is a region there, not a standalone route, per `context/business-summary.md`)
- Status: **published** — as a Greece FAQ entry, checker-approved 2026-10-21, see
  `drafts/pages/crete-two-couples-excursions-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Puglia Experience Guide: Masserie Dinners, Olive Groves, and Salento Wine Tastings

**Correction (2026-10-23):** per `context/business-summary.md`'s real site structure, there is
no "area/experience guide" page type — only `/` and `/luxury-villas/<country>/` exist — so this
shipped as an enrichment of the existing Puglia region description on Italy's page (same
correction pattern as the four prior entries above), not a standalone guide page. See
`drafts/pages/puglia-experience-guide-region-enrichment.md` for the full record.

- Target audience: B2C
- Why this topic: Search results surface specific, recurring experience phrasing — "dinner
  under the stars in a masseria," "tasting of typical wines and cheeses," "a day among the
  centuries-old olive trees of Salento" — coming from travel-blog and agency sources, not from
  any single authoritative destination guide. The phrasing is specific enough to indicate real
  interest in these exact experiences (not generic "things to do in Puglia"), but it's currently
  scattered across low-authority sources rather than consolidated into one guide a group could
  use to decide what to pick.
- Suggested page type: ~~area/experience guide~~ — corrected to: enriched Puglia region
  description on the existing Italy page
- Status: **published** — checker-approved 2026-10-23, see
  `drafts/pages/puglia-experience-guide-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Tuscany Experience Guide: Chianti Wine, Cooking Classes, or Hilltop Towns

**Correction (2026-10-24):** per `context/business-summary.md`'s real site structure, there is
no "area/experience guide" page type — only `/` and `/luxury-villas/<country>/` exist — so this
shipped as an enrichment of the existing Tuscany region description on Italy's page (same
correction pattern as the Puglia experience-guide entry above). See
`drafts/pages/tuscany-experience-guide-region-enrichment.md` for the full record.

- Target audience: B2C
- Why this topic: This maps directly onto the product's own "pick 2 of 6 attractions"
  mechanic — competitor villa listings (Chianti-region properties like Colli, hilltop farmhouse
  stays like Casa Matteucci near Lucca) each sell a single location's amenities but never frame
  the region as a menu of experiences a group selects from. An experience-guide page structured
  around "choose two of these" directly rehearses the product's own decision flow before the
  visitor ever reaches the lead form, which no competitor page does.
- Suggested page type: ~~area/experience guide~~ — corrected to: enriched Tuscany region
  description on the existing Italy page
- Status: **published** — checker-approved 2026-10-24, see
  `drafts/pages/tuscany-experience-guide-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Algarve Beyond the Beach: Cliffs, Boat Trips, and Old Town Days for Group Villa Stays

**Correction (2026-10-25):** per `context/business-summary.md`'s real site structure, there is
no "area/experience guide" page type — only `/` and `/luxury-villas/<country>/` exist — so this
shipped as an enrichment of the existing Algarve region description on Portugal's page (same
correction pattern as the Puglia and Tuscany experience-guide entries above). See
`drafts/pages/algarve-beyond-the-beach-region-enrichment.md` for the full record.

- Target audience: B2C
- Why this topic: Competitor content here is almost entirely hotel- or beach-focused (cliff-top
  resorts, adults-only beach hotels); none of the group-villa results (groupaccommodation.com,
  Marriott Homes & Villas large-group listings) go beyond "the villa has a pool and sea views"
  into a structured guide of inland/cultural options (historic Tavira, boat trips, old-town
  days). For a 40+ group that isn't purely beach-and-pool, this is an underserved angle with
  no direct competitor guide found.
- Suggested page type: ~~area/experience guide~~ — corrected to: enriched Algarve region
  description on the existing Portugal page
- Status: **published** — checker-approved 2026-10-25, see
  `drafts/pages/algarve-beyond-the-beach-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Crete Experience Guide: Knossos, Elafonissi, and the Wine Villages of Archanes

**Correction (2026-10-26):** per `context/business-summary.md`'s real site structure, there is
no "area/experience guide" page type — only `/` and `/luxury-villas/<country>/` exist — so this
shipped as an enrichment of the existing Crete region description on Greece's page (same
correction pattern as the Puglia, Tuscany, and Algarve experience-guide entries above). See
`drafts/pages/crete-experience-guide-region-enrichment.md` for the full record.

- Target audience: B2C
- Why this topic: Named, specific attractions recur across multiple independent sources
  (Knossos for Minoan history, Elafonissi and Balos for beaches, Archanes-area wineries and
  olive-oil tastings) — this specificity is a stronger signal than generic "best beaches in
  Crete" phrasing, since visitors searching named sites are further along in planning. No
  result ties these specific named attractions together into one guide framed for a group
  deciding what to prioritize, despite each being individually well-covered.
- Suggested page type: ~~area/experience guide~~ — corrected to: enriched Crete region
  description on the existing Greece page
- Status: **published** — checker-approved 2026-10-26, see
  `drafts/pages/crete-experience-guide-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`60d29b6`) from that day. **Bookkeeping correction
  (2026-10-27):** this entry was left at `drafted — pending checker review` after it actually
  published on 2026-10-26 — the draft file's own `status: approved` front matter, the checker
  verdict recorded in it, and the `[PUBLISHED TO PRODUCTION]` commit all confirm it went live
  same-day. Fixed here so the next pass doesn't mistake this for still-pending (same recurring
  bookkeeping slip as the Algarve entry above on 2026-10-21).

## Private Villa Offsites in Europe for Israeli Tech Leadership Teams

**Correction (2026-10-27):** per `context/business-summary.md`'s real site structure, there is
no standalone "landing page" type — only `/` and `/luxury-villas/<country>/` exist — so this
shipped as a new FAQ entry on Switzerland's existing `/luxury-villas/switzerland/` page (same
correction pattern as every prior entry above, applied here to a B2B topic for the first time —
Switzerland was picked because its existing copy already sells the privacy/chef/host structure a
leadership-retreat buyer needs, without contradicting anything there). See
`drafts/pages/switzerland-leadership-offsite-faq.md` for the full record.

- Target audience: B2B
- Why this topic: Direct search for "Israeli tech company leadership retreat Europe villa"
  returned no matching reporting at all — the closest results were Far Out (Israeli corporate
  retreats, but domestic-only: desert, wineries, private farms inside Israel) and an unrelated
  non-Israeli company's Berlin retreat. Separately, a Hebrew-language source (ias.co.il) reports
  a documented shift of Israelis preferring private villas over hotels when staying in Europe.
  Those two signals together — real preference for villas abroad, zero existing content
  connecting that preference to corporate/leadership use — mark this as genuinely open ground
  rather than a contested keyword.
- Suggested page type: ~~landing page~~ — corrected to: new FAQ entry on the existing
  Switzerland page
- Status: **published** — checker-approved 2026-10-27, see
  `drafts/pages/switzerland-leadership-offsite-faq.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` from today.

## Villa vs. Hotel for a Leadership Retreat: Privacy, One Price, No Shared Lobby

**Rejected (2026-10-28):** the 2026-10-27 report flagged this entry explicitly as needing a
human call before acting, because it overlaps heavily in theme with the B2B FAQ already
published on Switzerland's page that same day ("Can a company book...for a leadership team
offsite") — the report said so should ship as its own entry on a *different* country, or be
marked superseded, and asked for a human decision rather than deciding unilaterally. Today's
pass initially missed that flag, drafted this as a second Switzerland FAQ, got it through a
build-clean checker pass — then, before committing, re-read yesterday's report, recognized the
drafted FAQ substantially restates the existing one (both lean on "no shared hotel lobby" and
"one all-inclusive price"), and reverted the `src/countries.py` edit rather than publish
genuinely redundant content. Nothing was committed or pushed. See
`drafts/pages/switzerland-villa-vs-hotel-faq.md` for the full record, including the rejected
draft text, and today's report for the open question this still leaves for the human.

- Target audience: B2B
- Why this topic: A generic (non-Israeli, non-tech-specific) guide to "venues for a company
  offsite abroad" exists (groupaccommodation.com) and already argues villas/country estates
  suit retreats better than hotels — confirming the comparison angle has search demand — but it
  speaks to no specific audience and doesn't address pricing structure at all. Narrowing that
  same comparison to this product's actual terms (one all-inclusive price, no published rate
  card, full-group privacy) is a straightforward differentiation play against a format
  competitors have only covered generically.
- Suggested page type: ~~landing page~~ — corrected to: new FAQ entry, but on which country is
  the open question (see rejection note above)
- Status: **not started** — human input needed on whether to use a different country's page, or
  mark this entry superseded by the existing Switzerland FAQ. Not re-attempted until that's
  answered. **Still unresolved as of 2026-12-01 (35th day running) — see today's report.** Today
  there were other unblocked `not started` entries available (Croatia, Austria, both added
  2026-11-30), so this pass acted on Croatia instead of running the keyword-researcher fallback —
  but this entry itself is still untouched and still needs the human call above.

  **Still unresolved as of 2026-10-29 (third day running) — see today's report.**
  Because this is the only `not started` entry and it's explicitly blocked pending a human call,
  today's pass treated the topic map as having no safe actionable entry and ran the
  keyword-researcher fallback (per the routine's step 2) to add fresh entries below rather than
  re-attempting this one a third time.

## Istria Beyond the Coast: Truffle Hunts in Motovun, Hilltop Grožnjan, and Malvazija Wine Tastings

- Target audience: B2C
- Why this topic: Istria truffle-hunting experiences (private hunts with trained dogs near
  Motovun and Buzet, e.g. Karlić Tartufi) and Malvazija wine tastings are sold everywhere as
  standalone day activities or tours, consistently paired with named hilltop towns (Motovun,
  Grožnjan) across travel-guide and tour-operator sources. Villa rental listings for the region
  separately note that "many guests plan trips around truffle hunts" as an add-on, but no result
  found bundles a private villa stay with these named experiences as one package — every
  competitor sells either the villa or the truffle/wine day, never both together. Croatia's
  existing page already covers the Dalmatian Coast, Hvar and Istria, but Istria's current region
  description (`src/countries.py`) is generic ("hill towns, truffles, olive oil and wine") with
  no named places — this is the same enrichment pattern already shipped for Puglia, Tuscany,
  Algarve and Crete, applied to Istria's un-enriched description.
- Suggested page type: enriched Istria region description on the existing Croatia page
- Status: **published** — checker-approved 2026-10-29, see
  `drafts/pages/istria-beyond-the-coast-region-enrichment.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` (`a487648`) from today.

## Mosel Valley: A Villa Base for Riverside Wine Villages Between Traben-Trarbach and Zell

- Target audience: B2C
- Why this topic: Search results split the same way as every prior enrichment gap — wine-tasting
  venues and guided tours (Villa Huesgen's Art Nouveau tastings, Visit Moselle's guided
  Via Mosel walks, Zell's gourmet weekend package) on one side, and general holiday-home listings
  (Villa for You, Micazu) with no tasting experience built in on the other. Nothing found
  combines a private group villa stay with a curated Mosel wine-village itinerary as one
  package. Germany's existing Mosel Valley region description (`src/countries.py`) only
  mentions "steep Riesling vineyards, half-timbered villages and river cruises" in general terms
  — the same gap the Puglia/Tuscany/Algarve/Crete enrichments closed elsewhere: named villages
  and a specific tasting experience are missing.
- Suggested page type: enriched Mosel Valley region description on the existing Germany page
- Status: **published** — checker-approved 2026-10-30, see
  `drafts/pages/mosel-valley-region-enrichment.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` (`bca66b4`) from today.

## Hvar: Lavender Fields in Velo Grablje and a Sailing Day to the Pakleni Islands

- Target audience: B2C
- Why this topic: Hvar's lavender season (Velo Grablje and Brusje, with a lavender festival at
  the end of June) and sailing day trips to the Pakleni Islands both recur as named, specific
  draws across independent sources, but villa-rental listings for Hvar (Marriott Homes & Villas,
  CV Villas, Holidu) describe the properties only — pools, bedroom counts, nightly rates — with
  no mention of these named experiences, and the lavender/sailing content lives on separate
  tour/guide sites. Croatia's existing Hvar region description (`src/countries.py`) currently
  says only "lavender fields, a lively harbour town and quiet bays" with no named places —
  enriching it with Velo Grablje, the lavender festival timing, and a named Pakleni Islands
  sailing day follows the same pattern already shipped for Puglia, Tuscany, Algarve and Crete.
- Suggested page type: enriched Hvar region description on the existing Croatia page
- Status: **published** — checker-approved 2026-10-31, see
  `drafts/pages/hvar-lavender-sailing-region-enrichment.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` from today.

## Mallorca Beyond the Beach: A Tramuntana Hike to a Santa Maria del Camí Wine Tasting

**Added (2026-11-01) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry ("Villa vs. Hotel for a Leadership Retreat") is still blocked on a human
decision (see that entry below, unresolved six days running), so this pass added fresh entries
rather than re-attempting it a sixth time.

- Target audience: B2C
- Why this topic: WebSearch on Tramuntana hiking + wine tasting surfaces a consistent split —
  multiple operators (Wilderness Travel, VBT, Audley Travel, a Valldemossa-and-wine small-group
  tour, and Mallorca Wine Tours, based in Santa Maria del Camí and explicitly set up for larger
  groups) sell a guided hike on the old Tramuntana paths above Valldemossa paired with a family
  winery tasting, as a standalone day tour. None of them is a villa operator, and Spain's
  existing Mallorca region description (`src/countries.py`) only says "fincas in the Tramuntana
  mountains, coves on the east coast and the old town of Palma" with no named village, trail, or
  winery — the same generic-description gap already closed for Puglia, Tuscany, Algarve, Crete,
  Istria, Hvar and Mosel. Nothing found combines a private group villa stay with this specific
  hike-to-tasting day as one package.
- Suggested page type: enriched Mallorca region description on the existing Spain page
- Status: **published** — checker-approved 2026-11-01, see
  `drafts/pages/mallorca-tramuntana-wine-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Austria's Wachau Valley: A Private Day Between Dürnstein and Melk Abbey

**Added (2026-11-01) by the keyword-researcher fallback pass**, same reason as the Mallorca
entry above.

- Target audience: B2C
- Why this topic: WebSearch confirms Dürnstein and Melk Abbey are consistently sold together as
  a named Danube day trip from Vienna (Vienna Sightseeing, Headout, TheTourGuy, daytrip.com),
  often with a boat ride between the two and a wine-tasting stop at a Dürnstein tavern — but
  every result is a bus/van tour departing Vienna, not a stay based in the valley itself.
  Austria's existing Wachau Valley region description (`src/countries.py`) only says "terraced
  vineyards along the Danube, apricot orchards and Grüner Veltliner tastings" with no named
  towns — the same gap already closed for Mosel Valley on Germany's page (a very similar
  river-valley/wine-village structure). A group based in the valley itself, rather than day-
  tripping in from Vienna, is the differentiated angle no competitor result addresses.
- Suggested page type: enriched Wachau Valley region description on the existing Austria page
- Status: **published** — checker-approved 2026-11-02, see
  `drafts/pages/wachau-valley-region-enrichment.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` (`9794cba`) from today.

## Peloponnese Beyond the Villa: Mystras, the Mani, and the Diros Caves

**Added (2026-11-01) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch shows villa-rental operators (Simpson Travel, Marriott Homes &
  Villas) marketing the Peloponnese on property size and pool count, while separately naming
  Mystras, the Mani and the Diros Caves only as generic "day trip" mentions — no result ties a
  specific villa stay to a structured day between these three named sites. Greece's existing
  Peloponnese region description (`src/countries.py`) only says "quiet bays, olive groves and
  ancient sites" with no named places — the same generic-description gap already closed for
  Crete on this same country page. The Byzantine ruins at Mystras, the Mani's stone tower
  villages, and the Diros Caves boat tour are each independently well-covered but never
  consolidated into one guide for a group deciding what to prioritize.
- Suggested page type: enriched Peloponnese region description on the existing Greece page
- Status: **published** — checker-approved 2026-11-03, see
  `drafts/pages/peloponnese-beyond-the-villa-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`8484af4`) from today.

## Sardinia: A Villa Base for a Boat Day to the La Maddalena Archipelago

**Added (2026-11-04) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry ("Villa vs. Hotel for a Leadership Retreat") is still blocked on a human
decision (see that entry above, unresolved eight days running), so this pass added fresh
entries rather than re-attempting it an eighth time.

- Target audience: B2C
- Why this topic: WebSearch shows a clean split — villa-rental listings for Sardinia (Villas of
  Distinction, A.M.A Selections, Posarelli, Italy-Villas, Landfolk) describe the property only
  (pool, bedrooms, sea view), while named boat-day operators (Civitatis, Musement, Freedome,
  Click&Boat) sell full-day trips from Palau/La Maddalena/Costa Smeralda out to the La Maddalena
  archipelago's Spargi, Santa Maria and Budelli islands, independently corroborated by travel
  guides (2luxury2, Voyagetips) as a top Costa Smeralda activity. No result combines a private
  villa stay with this named boat day as one package. Italy's existing Sardinia region
  description (`src/countries.py`) only says "some of Europe's clearest water, quiet coves and
  exclusive private resorts tucked into the macchia above the sea" with no named places — the
  same generic-description gap already closed for Tuscany, Puglia and others on this page.
- Suggested page type: enriched Sardinia region description on the existing Italy page
- Status: **published** — checker-approved 2026-11-04, see
  `drafts/pages/sardinia-la-maddalena-region-enrichment.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` from today.

## Dordogne: Canoeing to La Roque-Gageac and Sarlat's Market Day

**Added (2026-11-04) by the keyword-researcher fallback pass**, same reason as the Sardinia
entry above.

- Target audience: B2C
- Why this topic: WebSearch confirms two recurring named experiences sold as standalone day
  activities, never bundled with a stay — canoeing the Dordogne river between La Roque-Gageac
  and Domme/Carsac (named outfitters: Canoë Dordogne, Canoës Loisirs Dordogne, Canoë Randonnée
  Dordogne, independently listed on CheckYeti and Manawa) and Sarlat's market day plus winter
  truffle hunts (named guided tours: Ophorus's "Sarlat Market & Gourmet Food Tour", Magpie
  Travel; independently flagged by Lonely Planet and Rick Steves). Villa listings for the region
  (Clickstay, A.M.A Selections, Villaforyou, SimplyOwners) describe pool, garden and games-room
  amenities only, with no mention of either experience by name. France's existing Dordogne
  region description (`src/countries.py`) only says "châteaux above the river, quiet countryside,
  truffles and walnuts: a slower, greener France" with no named village or activity — the same
  gap already closed elsewhere on this page's sibling country pages.
- Suggested page type: enriched Dordogne region description on the existing France page
- Status: **published** — checker-approved 2026-11-05, see
  `drafts/pages/dordogne-canoeing-sarlat-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Costa Brava: A Camí de Ronda Walk Between the Medieval Villages

**Added (2026-11-04) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch found three named, independently-sourced experiences for Costa
  Brava, all sold only as standalone tours with no villa-stay combination found — the Camí de
  Ronda coastal path (guided day hikes, especially Palamós–Calella de Palafrugell–Cap Roig,
  covered independently by Spain.info and Timeout Girona), the Pals–Peratallada–Begur medieval-
  village circuit (fixed-itinerary tours from Musement and Lokalee), and the Cadaqués/Dalí
  triangle (Civitatis, Hellotickets, corroborated by Visit Costa Brava's own tourism site). Villa
  listings (Iberimo, Amarantelva, Oliver's Travels) describe pool, tennis court and sea-view
  proximity only, naming no village or path. Spain's existing Costa Brava region description
  (`src/countries.py`) only says "rocky coves, medieval villages and Catalan cooking, an easy
  distance from Barcelona" with no named place — the same gap already closed for Mallorca on
  this same country page. The Pals/Peratallada/Begur circuit fits the existing "medieval
  villages" phrasing most literally, so that's the recommended angle if only one is used.
- Suggested page type: enriched Costa Brava region description on the existing Spain page
- Status: **published** — checker-approved 2026-11-06, see
  `drafts/pages/costa-brava-cami-de-ronda-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today. Used the Pals/Peratallada/Begur circuit as primary
  angle per this entry's own recommendation, with the Camí de Ronda folded in as a second day;
  the Cadaqués/Dalí angle was left out to keep the addition to two sentences — it remains
  available for a future entry.

## Sicily: An Etna Wine Tasting Between Noto and Taormina

**Added (2026-11-07) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry ("Villa vs. Hotel for a Leadership Retreat") is still blocked on a human
decision (see that entry above, unresolved twelve days running), so this pass added fresh
entries rather than re-attempting it a twelfth time.

- Target audience: B2C
- Why this topic: WebSearch shows the same split found for every prior enrichment gap —
  multi-day tour operators (Exodus's "Sicily: Vino & Volcanoes" and "Sicily Grand Tour",
  OnTheGo Tours' Taormina-to-Palermo itinerary) sell a guided Etna walk paired with a wine and
  cheese tasting, plus stops in Noto and Taormina, as a bus-based multi-day tour — never a
  private villa stay. Separately, luxury villa-rental listings for exactly this area (Villanovo,
  Scent of Sicily, Villas of Distinction, Marriott Homes & Villas) describe pool, bedroom count
  and sea/Etna views only, naming no vineyard, tasting or trail. Italy's existing Sicily region
  description (`src/countries.py`) only says "Baroque towns, Etna wines and a cuisine of its
  own. Staffed exclusive private resorts near Noto, Taormina and the west coast" — it already
  name-drops "Etna wines" but gives no named vineyard, guide or tasting, the same
  generic-mention gap already closed for Sardinia and other Italian regions on this same page.
  No result combines a private group villa stay with a named Etna tasting day as one package.
- Suggested page type: enriched Sicily region description on the existing Italy page
- Status: **published** — checker-approved 2026-11-07, see
  `drafts/pages/sicily-etna-wine-tasting-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`8e6de62`) from today.

## Bordeaux: A Right Bank Day Between Saint-Émilion's Grand Cru Châteaux

**Added (2026-11-07) by the keyword-researcher fallback pass**, same reason as the Sicily entry
above.

- Target audience: B2C
- Why this topic: WebSearch confirms a clean split again — half- and full-day small-group tours
  from Bordeaux (Klook, The Tour Guy, Europe Express, Lokalee) sell a Saint-Émilion village walk
  paired with a Grand Cru Classé château tasting, departing by van from the city, never from a
  stay in the vineyards themselves. Villa-rental listings for the same area (Villanovo's
  "Villa dans les vignes" and "Villa Nalou," CV Villas) describe pool, bedroom count and
  vineyard views only, naming no château or tasting. France's existing Bordeaux wine country
  region description (`src/countries.py`) only says "Vineyard estates around Saint-Émilion and
  the Médoc, with private tastings arranged at the châteaux" — it already promises private
  tastings but names no specific château, village walk or right-bank itinerary, the same
  generic-mention gap already closed for Sicily's "Etna wines" line above and for Mosel/Wachau
  on other country pages. No result combines a private group villa stay in the vineyards with a
  named Saint-Émilion château day as one package.
- Suggested page type: enriched Bordeaux wine country region description on the existing France
  page
- Status: **published** — checker-approved 2026-11-08, see
  `drafts/pages/bordeaux-right-bank-chateaux-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Douro Valley: A Private Boat Crossing Between Two Quintas

**Added (2026-11-07) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch shows the pattern once more — small-group and private day tours from
  Porto (Winedering, Musement, My Little Adventure) sell a two-quinta wine tasting plus a one-
  hour river boat ride and a regional lunch as a single bus/van day trip from the city, never
  from a stay based in the valley. Quinta-rental listings for the valley itself (CV Villas'
  "Quinta Matilde," Tripwix, Marriott Homes & Villas) describe pool, bedroom count and terraced
  views only, naming no specific second quinta or boat crossing. Portugal's existing Douro Valley
  region description (`src/countries.py`) only says "Terraced vineyards along the river, port and
  wine quintas, and boat trips through the valley" — it already mentions quintas and boat trips
  in general terms but names no specific pair of quintas or a structured day between them, the
  same generic-mention gap already closed for Bordeaux and Sicily above. No result combines a
  private group villa stay with a named two-quinta-and-boat day as one package.
- Suggested page type: enriched Douro Valley region description on the existing Portugal page
- Status: **published** — checker-approved 2026-11-09, see
  `drafts/pages/douro-valley-two-quintas-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Lake Como: A Boat Day to Villa del Balbianello, Villa Melzi and a Bellagio Tasting

**Added (2026-11-10) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry ("Villa vs. Hotel for a Leadership Retreat") is still blocked on a human
decision (see that entry above, unresolved thirteen days running since 2026-10-28), so this pass
added fresh entries rather than re-attempting it a thirteenth time.

- Target audience: B2C
- Why this topic: WebSearch shows the same recurring split as every prior enrichment gap —
  multiple independent boat-tour operators out of Bellagio (lakecomotravel.com's "Three Villas"
  tour, byfood.com, lokalee.app's wine-tasting boat tours) sell a named itinerary: a stop at
  Villa del Balbianello, the gardens of Villa Melzi (and, on some itineraries, Villa Carlotta),
  closing with a local wine tasting at a Bellagio enoteca — always as a standalone boat
  excursion, never from a stay based on the lake. Separately, villa-rental listings for the same
  stretch of shore (Marriott Homes & Villas' Lierna villa, Engel & Völkers' Bellagio estate, Plum
  Guide's "The Dream Castle," Villas of Distinction's "Vista Lago") describe bedroom count, pool
  and lake view only, naming none of these specific villas or the tasting. Italy's existing Lake
  Como region description (`src/countries.py`) only says "Grand lakeside exclusive private
  resorts, gardens running down to the water and evenings on the terrace with the mountains
  opposite" — no named place — the same generic-description gap already closed for Tuscany,
  Puglia, Sardinia and Sicily on this same Italy page. No result combines a private group villa
  stay with this named boat-and-tasting day as one package.
- Suggested page type: enriched Lake Como region description on the existing Italy page
- Status: **published** — checker-approved 2026-11-10, see
  `drafts/pages/lake-como-balbianello-melzi-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`0ca0ea4`) from that day. **Bookkeeping correction
  (2026-11-11):** this entry was left at `drafted — pending checker review` after it actually
  published on 2026-11-10 — the `[PUBLISHED TO PRODUCTION]` commit and that day's report both
  confirm it went live same-day. Fixed here so the next pass doesn't mistake this for still-
  pending (same recurring bookkeeping slip as the Algarve and Crete entries earlier).

## Dalmatian Coast: A Speedboat Day to the Blue Cave, Hvar and the Pakleni Islands

**Added (2026-11-10) by the keyword-researcher fallback pass**, same reason as the Lake Como
entry above.

- Target audience: B2C
- Why this topic: WebSearch confirms the same pattern again — multiple independent operators out
  of Split (musement.com, manawa.com's "Blue Cave, Hvar & 6 islands" tour, clicatour.com,
  icelolly.com) sell a named full-day speedboat itinerary through the Blue Cave on Biševo, Hvar
  town and the Pakleni Islands, always as a standalone day tour from Split or Trogir, never from
  a stay based on the coast itself. Villa-rental listings for the Split area (A.M.A Selections'
  "Villa Sita," Villaway's "Villa Franjo," Oliver's Travels' "Villa Stara," Villas of
  Distinction's "Villa Primošten") describe bedroom count, pool and sea view only, naming none of
  these specific sites. Croatia's existing Dalmatian Coast region description (`src/countries.py`)
  only says "Split and Dubrovnik, stone exclusive private resorts by the water and islands a
  short boat ride away" — no named island, cave or itinerary — the same generic-description gap
  already closed for Hvar and Istria on this same Croatia page. No result combines a private
  group villa stay with this named speedboat day as one package.
- Suggested page type: enriched Dalmatian Coast region description on the existing Croatia page
- Status: **published** — checker-approved 2026-11-11, see
  `drafts/pages/dalmatian-coast-blue-cave-speedboat-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`639063a`) from that day. **Bookkeeping correction
  (2026-11-12):** this entry was left at `drafted — pending checker review` after it actually
  published on 2026-11-11 (same commit that fixed the prior day's Lake Como bookkeeping slip,
  ironically leaving this one behind) — fixed here so the next pass doesn't mistake this for
  still-pending (same recurring bookkeeping slip as Algarve, Crete and Lake Como earlier).

## Andalusia: A Day Among Ronda and the White Villages of Zahara and Grazalema

**Added (2026-11-10) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch shows the pattern once more — multiple independent guided day tours
  (magpie.travel, guruwalk.com, musement.com, corroborated by the official andalucia.org tourism
  site) sell a named itinerary through Ronda and the white villages of Zahara de la Sierra and
  Grazalema, always as a bus/van day trip departing Seville or Granada, never from a stay based
  in the countryside itself. Cortijo-rental listings for the same area (Marriott Homes & Villas'
  Ronda large-group villas, "El Cortijo," "Cortijo La Almazara") describe bedroom count, pool and
  olive-grove acreage only, naming neither Zahara nor Grazalema. Spain's existing Andalusia
  region description (`src/countries.py`) only says "Cortijos among olive trees, white villages,
  Seville and Granada within reach, and the coast near Marbella" — it already name-drops "white
  villages" in passing but names no specific village or itinerary, the same generic-mention gap
  already closed for Sicily's "Etna wines" and Bordeaux's "private tastings" lines. A group based
  in a cortijo itself, rather than day-tripping in by bus from Seville, is the differentiated
  angle no competitor result addresses.
- Suggested page type: enriched Andalusia region description on the existing Spain page
- Status: **published** — checker-approved 2026-11-12, see
  `drafts/pages/andalusia-ronda-white-villages-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`c928252`) from today.

## Sintra: A Private Day Between Pena Palace, Quinta da Regaleira and Cabo da Roca

**Added (2026-11-13) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry ("Villa vs. Hotel for a Leadership Retreat") is still blocked on a human
decision (see that entry above, unresolved sixteen days running since 2026-10-28), so this pass
added fresh entries rather than re-attempting it a sixteenth time.

- Target audience: B2C
- Why this topic: WebSearch confirms the same recurring split as every prior enrichment gap —
  numerous operators (HelloTickets, Europe Express, Headout, GuruWalk, Magpie, Lokalee) sell
  Pena Palace, Quinta da Regaleira and often Cabo da Roca as a single full-day tour, always
  departing by van from a Lisbon hotel, never from a stay based in Sintra itself. Separately,
  luxury villa-rental listings for Sintra (Marriott Homes & Villas' "Quinta da Serra," Villanovo's
  "Villa Serata" and "Villa Azulejo") describe bedroom count, pool and palace *views* only — one
  explicitly sells a view of Pena Palace and the Moorish Castle without ever naming a visit to
  either. Portugal's existing Sintra region description (`src/countries.py`) only says "Palaces
  and forested hills near Lisbon, with the Atlantic coast close by" — no named palace, garden or
  viewpoint — the same generic-description gap already closed for Algarve and Douro Valley on
  this same Portugal page. No result combines a private group villa stay in Sintra with a named
  Pena Palace/Regaleira/Cabo da Roca day as one package.
- Suggested page type: enriched Sintra region description on the existing Portugal page
- Status: **published** — checker-approved 2026-11-13, see
  `drafts/pages/sintra-pena-regaleira-region-enrichment.md`

## Corfu Beyond the Pool: Paleokastritsa's Coves and an Old Town Evening

**Added (2026-11-13) by the keyword-researcher fallback pass**, same reason as the Sintra entry
above.

- Target audience: B2C
- Why this topic: WebSearch shows the same pattern again — small-group and private tours out of
  Corfu Town (Musement, Greeking.me, Lokalee, Clicatour) sell a named day combining Paleokastritsa's
  coves and monastery with an Old Town walk (some adding Achillion Palace), always as a tour with
  hotel pickup, never from a stay based in the villa itself. Large-group villa-rental listings for
  Corfu (Marriott Homes & Villas' "Villa Gouvia Blue," "Koùkos," "Villa Aphrodite Estate," Oliver's
  Travels' "Villa Althea") describe bedroom count, pool and sea view only, naming neither
  Paleokastritsa nor the Old Town. Greece's existing Corfu region description (`src/countries.py`)
  only says "Green hills running down to the Ionian Sea, Venetian old town and calm swimming
  coves" — it already gestures at the Old Town and coves in passing but names no specific bay,
  monastery or itinerary, the same generic-mention gap already closed for Sicily's "Etna wines"
  and Andalusia's "white villages" lines. No result combines a private group villa stay with a
  named Paleokastritsa-to-Old-Town day as one package.
- Suggested page type: enriched Corfu region description on the existing Greece page
- Status: **published** — checker-approved 2026-11-14, see
  `drafts/pages/corfu-paleokastritsa-old-town-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Bavarian Alps: A Private Day Between Neuschwanstein Castle and the Eibsee

**Added (2026-11-13) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch confirms the familiar split once more — numerous operators (AAA
  TripCanvas, Headout, GoWithGuide, Marriott's own activities page) sell Neuschwanstein Castle,
  often paired with Hohenschwangau or Linderhof, as a private or small-group day tour departing
  from Munich, with no result mentioning the nearby Eibsee lake or a stay based in the valley
  itself. Separately, chalet-rental listings around Grainau/Eibsee (Airbnb, Despegar, Expedia)
  describe pool, sauna and home-cinema amenities and proximity to the Zugspitze only, naming
  neither Neuschwanstein nor a structured day combining the two. Germany's existing Bavarian Alps
  region description (`src/countries.py`) only says "Mountain chalets near Garmisch and
  Berchtesgaden, alpine lakes and walking from the door" — no named castle, lake or itinerary —
  the same generic-description gap already closed for Mosel Valley on this same Germany page. No
  result combines a private group villa/chalet stay with a named Neuschwanstein-to-Eibsee day as
  one package.
- Suggested page type: enriched Bavarian Alps region description on the existing Germany page
- Status: **published** — checker-approved 2026-11-15, see
  `drafts/pages/bavarian-alps-neuschwanstein-eibsee-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`c07fd26`) from today.

## Salzkammergut: A Day Between Fuschlsee and Hallstatt's Salt Mine

**Added (2026-11-15) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry ("Villa vs. Hotel for a Leadership Retreat") is still blocked on a human
decision (see that entry above, unresolved eighteen days running since 2026-10-28), so this pass
added fresh entries rather than re-attempting it an eighteenth time.

- Target audience: B2C
- Why this topic: WebSearch shows the pattern once more — multiple independent guided day tours
  (Panorama Tours' "Lake District Hallstatt Bad Ischl Private Full-Day Tour," and the "Hallstatt
  and Saint Wolfgang Full Day Private Tour from Salzburg" syndicated across AAA TripCanvas,
  magpie.travel and theabroadguide.com) sell a named itinerary through Fuschlsee and Schloss
  Fuschl, St. Gilgen, Wolfgangsee, the imperial summer palace at Bad Ischl, a photo stop at
  Gosausee near the Dachstein Glacier, and free time in Hallstatt's old town and salt mine.
  Villa-rental listings for the same lakes (The Hallstatt Villa on i-escape, Villa Anna and
  Villa Salzweg on salzkammergut.at, Haus Seegarten in St. Wolfgang) describe bedroom count,
  lake view, private jetty and boathouse access only, naming neither Schloss Fuschl, Bad Ischl's
  imperial palace, nor the Hallstatt salt mine — the specific sights every guided day actually
  stops at. Austria's existing Salzkammergut region description (`src/countries.py`) only says
  "A landscape of lakes and mountains around Hallstatt and Wolfgangsee, close to Salzburg" — no
  named palace, village or itinerary — the same generic-description gap already closed for the
  Wachau Valley on this same Austria page.
- Suggested page type: enriched Salzkammergut region description on the existing Austria page
- Status: **published** — checker-approved 2026-11-16, see
  `drafts/pages/salzkammergut-fuschlsee-hallstatt-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`4459107`) from today.

## Provence: A Day Between L'Isle-sur-la-Sorgue and Roussillon

**Added (2026-11-15) by the keyword-researcher fallback pass**, same reason as the Salzkammergut
entry above.

- Target audience: B2C
- Why this topic: WebSearch shows the pattern once more — multiple independent guided day tours
  (ToursByLocals' "A Day in Provence – Luberon – Full Day Tour," the "Private Day Trip to Luberon
  Villages: L'Isle sur la Sorgue, Gordes and Roussillon from Arles" on mylittleadventure.com, and
  the Avignon-departure itinerary on itineraryfrance.vercel.app) sell a named day built around
  the Sunday Provençal market in L'Isle-sur-la-Sorgue, a stop at Fontaine-de-Vaucluse, the
  clifftop viewpoint at Gordes, a walk through the ochre village of Roussillon, and free time in
  Lourmarin or Ménerbes — operators even time departure to the market day (Sunday for
  L'Isle-sur-la-Sorgue, Tuesday for Gordes, Thursday for Roussillon). Villa-rental listings for
  the same Luberon villages (Villa Luberia in Gordes on Villanovo, Bastide Vallat and Bastide des
  Chenes on Villas of Distinction) describe bedroom count, heated pool and Luberon park views
  only, naming neither the L'Isle-sur-la-Sorgue market, Fontaine-de-Vaucluse, nor Roussillon's
  ochre cliffs. France's existing Provence region description (`src/countries.py`) only says
  "Lavender fields in early summer, hilltop villages in the Luberon and market mornings in towns
  like L'Isle-sur-la-Sorgue" — it already name-drops L'Isle-sur-la-Sorgue in passing but names no
  specific market day, spring or ochre village, the same generic-mention gap already closed for
  Sicily's "Etna wines" and Bordeaux's "private tastings" lines.
- Suggested page type: enriched Provence region description on the existing France page
- Status: **published** — checker-approved 2026-11-17, see
  `drafts/pages/provence-isle-sur-la-sorgue-roussillon-region-enrichment.md` and the `[PUBLISHED
  TO PRODUCTION]` commit on `main` (`d3798f4`) from today.

## Lavaux: A Day Between St-Saphorin and Lutry

**Added (2026-11-15) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch shows the pattern once more — multiple independent guided
  experiences (Winerist's "Half-Day Wine Tasting Scenic Tour of Lavaux," Daytrip.com's private
  day trip from Montreux to the Lavaux Vineyard Terraces and Vevey, and the walking segments
  catalogued on tour-switzerland.ch and newlyswissed.com's "Hiking the Lavaux Vineyard Terraces
  in Spring") sell a named day through the UNESCO terraces, pairing a tasting at a specific
  winery with a walk along marked segments such as St-Saphorin to Chexbres and Épesses to Lutry,
  or a ride on the Lavaux Express tourist train between the lakeside villages. Villa-rental
  listings for the same shoreline (the Bourg-en-Lavaux villa on ImmoScout24 and Dreamo, the
  Grandvaux villa on RealAdvisor) describe room count, pool, parking and panoramic lake-and-Alps
  view only, naming neither a winery tasting nor the St-Saphorin–Chexbres or Épesses–Lutry
  terrace walks that guided tours sell as the region's signature day. Switzerland's existing
  Lavaux & Lake Geneva region description (`src/countries.py`) only says "Vineyard terraces that
  fall to the lake, a UNESCO landscape between Lausanne and Montreux" — no named village, winery
  or walking segment — the same generic-description gap already closed for the Wachau and Mosel
  valleys on other country pages.
- Suggested page type: enriched Lavaux & Lake Geneva region description on the existing
  Switzerland page
- Status: **published** — checker-approved 2026-11-18, see
  `drafts/pages/lavaux-st-saphorin-lutry-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Amalfi Coast: A Day on the Path of the Gods, Ending in Ravello

**Added (2026-11-19) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now
twenty-two days running, so this pass restocked fresh entries rather than re-attempting it a
twenty-second time.

- Target audience: B2C
- Why this topic: WebSearch shows the same pattern closed on other region pages — guided-tour
  and day-trip sellers (AAA TripCanvas's "Private Guided Tour to the Path of the Gods – Half
  Day," The Roman Guy's "Positano, Amalfi and Ravello Day Trip from Naples") sell a named day
  built around the Path of the Gods trail and Ravello, and villa-rental guides for the coast
  (ItalyPlanner's "Best Villas to Rent on the Amalfi Coast") specifically recommend basing in
  Ravello or a quieter town like Conca dei Marini or Praiano for easy access to that trail and
  advise booking a year ahead since rentals "fill up quicker than any other region of Italy."
  None of these name Villa Cimbrone's cliff gardens in Ravello (open 9:00–17:00, last entry
  16:30, per the Villa Cimbrone hotel's own notice) as part of that same day. Italy's existing
  Amalfi Coast region description (`src/countries.py`) only says "Lemon terraces and cliffside
  exclusive private resorts above the sea, with boat days to Capri and long dinners as the
  lights come on in Positano" — no Path of the Gods, no Ravello, no named garden — the same
  generic-description gap already closed for Lavaux, the Wachau and the Mosel valleys.
- Suggested page type: enriched Amalfi Coast region description on the existing Italy page
- Status: **published** — checker-approved 2026-11-19, see
  `drafts/pages/amalfi-coast-path-of-the-gods-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Zermatt: A Day on the Gornergrat and the Five Lakes Trail

**Added (2026-11-19) by the keyword-researcher fallback pass**, same reason as the entry above.

- Target audience: B2C
- Why this topic: WebSearch shows the pattern again — villa/chalet listings for Zermatt
  (ExceptionalVillas' Zermatt chalets guide, Villanovo's and LeoTrippi's Zermatt pages,
  describing properties like the Whymper Residence "2 minutes from the Gornergrat mountain
  railway" and chalets near the Matterhorn Glacier Paradise lift) sell proximity to the lifts by
  room count and walking distance only, naming neither the Gornergrat cogwheel railway ride
  itself nor a specific hiking return such as the Five Lakes Trail — both confirmed as named,
  bookable summer activities on Zermatt's own tourism site and Oxfordski's "Zermatt Summer
  Resort Chalet and Hotel Guide" (which also lists the Matterhorn Glacier Trail and the
  Gornergrat Riffelsee Trail as alternatives). Switzerland's existing Zermatt region description
  (`src/countries.py`) only says "Car-free village life beneath the Matterhorn, with chalets for
  summer walking and winter skiing" — no named railway, trail or glacier excursion — the same
  generic-description gap already closed for Lavaux and the Engadin's neighbouring entries.
- Suggested page type: enriched Zermatt region description on the existing Switzerland page
- Status: **published** — checker-approved 2026-11-20, see
  `drafts/pages/zermatt-gornergrat-five-lakes-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Cyclades: Island-Hopping Without Each Couple Booking Its Own Ferry

**Added (2026-11-19) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch on Cyclades island-hopping (Greeka's "Island hopping: Athens - Paros
  - Naxos," GetYourGuide's private Naxos-to-Paros boat listing, Seajets' "Day Trip from Naxos to
  Paros" blog, TourRadar's Cyclades island-hopping tour listings) all sell the connection between
  islands as something a visitor arranges themselves: a public ferry seat, a shared group tour
  seat, or a private boat booked individually — nothing addresses the actual organizer pain
  point for a multi-couple group of needing every couple on the same boat, at the same time,
  without one person chasing seven others to agree on a ferry time. This is the same
  decision-fatigue gap the existing Puglia/Tuscany "who pays for which bedroom" FAQs close for
  cost-splitting, just applied to logistics instead of money. Greece's existing Cyclades region
  description (`src/countries.py`) only says "Mykonos, Paros, Naxos and Antiparos: white
  villages, windmills and boat days between islands" — it doesn't say who arranges the "boat
  days" or that it's one booking for the whole group, not seven individual ones.
- Suggested page type: new FAQ entry on the existing Greece page (organizer-logistics angle,
  alongside the existing Crete FAQs)
- Status: **published** — checker-approved 2026-11-21, see
  `drafts/pages/cyclades-island-hopping-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on
  `main` from today.

## Lake Constance: A Boat Crossing to Mainau Island and an Afternoon in Meersburg

**Added (2026-11-22) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now
twenty-five days running since 2026-10-28, so this pass restocked fresh entries rather than
re-attempting it a twenty-fifth time.

- Target audience: B2C
- Why this topic: WebSearch shows the same pattern closed on other region pages — multiple
  independent day-trip operators (AAA TripCanvas, Trip.com, Lokalee, Magpie Travel, Experience
  Gifts, Pelago, dyvarcity) sell a named full-day itinerary pairing the gardens of Mainau Island
  with an afternoon in Meersburg, home to what one listing calls Germany's oldest inhabited
  fortress — always as a boat/bus tour departing a hotel base around the lake, never from a
  private villa stay. Villa-rental listings for the Meersburg shore itself (Villa Lake Constance
  view, Villa Bodenseeblick, Villa mit Privatem Seezugang) describe bedroom count, lake access
  and terrace/garden only, naming neither Mainau nor Meersburg Castle. Germany's existing Lake
  Constance region description (`src/countries.py`) only says "A lake shared with Austria and
  Switzerland, with islands, gardens and lakeside exclusive private resorts" — no named island,
  castle or itinerary — the same generic-description gap already closed for the Mosel Valley and
  Bavarian Alps on this same Germany page.
- Suggested page type: enriched Lake Constance region description on the existing Germany page
- Status: **published** — checker-approved 2026-11-22, see
  `drafts/pages/lake-constance-mainau-meersburg-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`7decb28`) from that day. **Bookkeeping correction
  (2026-11-23):** this entry was left at `drafted — pending checker review` after it actually
  published on 2026-11-22 — the commit and that day's report both confirm it went live same-day.
  Fixed here so this pass doesn't duplicate work on an already-published entry (same recurring
  bookkeeping slip as Algarve, Crete, Lake Como and Dalmatian Coast earlier).

## Engadin & St. Moritz: A Lake Walk to Lej da Staz and Heidi's Flower Trail

**Added (2026-11-22) by the keyword-researcher fallback pass**, same reason as the Lake
Constance entry above.

- Target audience: B2C
- Why this topic: WebSearch confirms the same split again — independent hiking sources (the
  official St. Moritz tourism site, Komoot, and Engadin.ch's "seven relaxing hikes") name
  specific, easy, bookable walking routes: a short lake walk out to Lej da Staz just outside St.
  Moritz, the flat loop around Lake St. Moritz itself, and Heidi's Flower Trail from Chantarella,
  in bloom June to October. Chalet and villa-rental listings for the same area (Villa Volt,
  Engadin Chalet Private Retreat, Chesarina Chalet, Chesa el Toula, Boutique Chalet Moritz)
  describe bedroom count, pool and spa amenities only, naming none of these named lakes or
  trails. Switzerland's existing Engadin & St. Moritz region description (`src/countries.py`)
  only says "High alpine lakes, larch forests and one of the world's original winter resorts" —
  no named lake, trail or village — the same generic-description gap already closed for Zermatt
  and Lavaux on this same Switzerland page.
- Suggested page type: enriched Engadin & St. Moritz region description on the existing
  Switzerland page
- Status: **published** — checker-approved 2026-11-23, see
  `drafts/pages/engadin-st-moritz-lej-da-staz-heidi-trail-region-enrichment.md` and the
  `[PUBLISHED TO PRODUCTION]` commit on `main` from today.

## Tyrol: Seefeld's Circular Walk to the Historic Inn at Triendlsäge

**Added (2026-11-22) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch shows the pattern once more — Seefeld's own tourism site and Komoot
  name specific, easy, bookable circular walks from the village itself: through forest to the
  historic Gasthof Triendlsäge, out to the Wildmoosalm alpine hut, and the longer Gschwandtkopf
  round tour. Chalet-rental listings for the same village (Mountains Chalets, Löwen Chalets, a
  5-bedroom Kranebitten/Sellrain property) describe bedroom count, sauna and ski-area proximity
  only, naming none of these walks or huts. Austria's existing Tyrol region description
  (`src/countries.py`) only says "Alpine valleys, mountain huts and ski resorts, with chalets for
  summer and winter" — no named village, trail or hut — the same generic-description gap already
  closed for the Salzkammergut and Wachau Valley on this same Austria page.
- Suggested page type: enriched Tyrol region description on the existing Austria page
- Status: **published** — checker-approved 2026-11-24, see
  `drafts/pages/tyrol-seefeld-triendlsaege-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`84c27e0`) from today.

## Côte d'Azur: Èze's Medieval Village and the Cap d'Antibes Coastal Path

**Added (2026-11-25) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now
twenty-eight days running since 2026-10-28, so this pass restocked fresh entries rather than
re-attempting it a twenty-eighth time. This pass also checked `../src/countries.py` directly
against every existing region across all 9 countries: Tyrol, Lake Constance, Engadin, Zermatt,
Lavaux, the Bavarian Alps, the Mosel Valley, Salzkammergut, the Wachau Valley and every region in
Italy, Greece and Croatia already carry a named-attraction enrichment sentence. Three regions
across France, Spain and Portugal are still generic. This entry addresses the first.

- Target audience: B2C
- Why this topic: WebSearch on Côte d'Azur day trips (Scott Dunn, Oliver's Travels, Rough
  Guides) repeatedly names the same pairing: the medieval hill village of Èze — reachable on foot
  via a roughly 75-minute trail that several guides say should end with a visit to the Jardin
  d'Èze — and a short coastal walking path around Cap d'Antibes, one guide calling it "one of the
  prettiest peninsulas along the French Riviera." Villa-rental listings for the Côte d'Azur
  itself (CV Villas, The Top Villas, Airbnb Saint-Tropez luxury listings) describe bedroom count,
  pool and sea view only, naming neither Èze nor Cap d'Antibes. France's existing Côte d'Azur
  region description (`src/countries.py`) only says "Exclusive private resorts above the
  Mediterranean between Saint-Tropez and Menton, with beach clubs, boat days and the old towns of
  the Riviera" — no named village, trail or garden — the same generic-description gap already
  closed for Provence, Dordogne and Bordeaux wine country on this same France page.
- Suggested page type: enriched Côte d'Azur region description on the existing France page
- Status: **published** — checker-approved 2026-11-25, see
  `drafts/pages/cote-d-azur-eze-cap-d-antibes-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Ibiza: The Moscarter Lighthouse Loop and Benirràs Sunset

**Added (2026-11-25) by the keyword-researcher fallback pass**, same reason as the entry above.

- Target audience: B2C
- Why this topic: WebSearch on Ibiza's north coast (Komoot, Kimkim, Lonely Planet) repeatedly
  names the same walk as the island's most popular hike away from the clubs: a circular route
  past Punta Moscarter — described as the island's tallest lighthouse — linking the villages of
  Portinatx and the inland town of Sant Joan, plus Benirràs beach's well-known Sunday
  sunset-drumming gathering on the same north coast. Villa-rental listings for Ibiza's north
  (searched alongside the "quieter side of the island" framing) describe bedroom count, pool and
  proximity to the airport only, naming neither the lighthouse walk nor Benirràs. Spain's
  existing Ibiza region description (`src/countries.py`) only says "The quieter, beautiful side of
  the island: exclusive private resorts in the north, sunset terraces and beach lunches" — no
  named walk, lighthouse or beach — the same generic-description gap already closed for Mallorca,
  Andalusia and the Costa Brava on this same Spain page.
- Suggested page type: enriched Ibiza region description on the existing Spain page
- Status: **published** — checker-approved 2026-11-26, see
  `drafts/pages/ibiza-moscarter-benirras-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## Comporta: A Rice-Field Bike Ride and a Sado Estuary Dolphin Crossing

**Added (2026-11-25) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch on Comporta (Rough Guides, Culture Trip, Fora Travel, Mr & Mrs Smith)
  repeatedly pairs the same two activities beyond the beach itself: renting a bike to ride through
  Comporta's rice fields, and a short boat crossing from nearby Tróia across the Sado estuary to
  spot the resident bottlenose dolphins. Villa-rental listings for Comporta (searched under its
  "Hamptons of Portugal" design-led framing) describe bedroom count, pool and architectural style
  only, naming neither the rice-field ride nor the dolphin crossing. Portugal's existing Comporta
  region description (`src/countries.py`) only says "Rice fields, dunes and endless beaches south
  of Lisbon, with a barefoot, design-led style" — the rice fields are named but no specific
  activity, boat crossing or wildlife sighting is — the same generic-description gap already
  closed for the Algarve, Douro Valley and Sintra on this same Portugal page.
- Suggested page type: enriched Comporta region description on the existing Portugal page
- Status: **published** — checker-approved 2026-11-27, see
  `drafts/pages/comporta-rice-fields-dolphin-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` from today.

## The Cyclades: A Day on Delos, the Cave of Antiparos and Naxos's Portara

**Added (2026-11-28) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now
thirty-one days running since 2026-10-28, so this pass restocked fresh entries rather than
re-attempting it a thirty-first time. This pass also re-checked `../src/countries.py` directly
against every region across all 9 countries: every single one now carries a named-attraction
enrichment sentence **except this one** — the Cyclades is the last un-enriched region on the
entire site.

- Target audience: B2C
- Why this topic: WebSearch on Cyclades island-hopping itineraries (The Thinking Traveller,
  Greeka, Kimkim, Layla) consistently names the same specific sites beyond the islands
  themselves: a day trip from Mykonos to Delos, the sacred ancient island (UNESCO-listed
  archaeological site, reached only by boat); the Cave of Antiparos up Agios Ioannis Hill, known
  for its stalactites and stalagmites; and Naxos's Portara (the giant marble doorway at the
  harbour entrance) and its Old Market quarter in Naxos Town. None of these are mentioned on
  Greece's existing Cyclades region description, which only says "Mykonos, Paros, Naxos and
  Antiparos: white villages, windmills and boat days between islands" — the same
  generic-description gap already closed for every other region on the site (Crete and
  Peloponnese on this same Greece page, plus all of Italy, France, Spain, Portugal, Croatia,
  Switzerland, Austria and Germany). The existing Cyclades FAQ ("does every couple need to book
  its own ferry?") already addresses the *logistics* pain point; this entry addresses the
  separate, still-open gap of the region description itself naming no actual attraction.
- Suggested page type: enriched Cyclades region description on the existing Greece page
- Status: **published** — checker-approved 2026-11-28, see
  `drafts/pages/cyclades-delos-antiparos-naxos-region-enrichment.md` and the `[PUBLISHED TO
  PRODUCTION]` commit on `main` (`16eb675`) from today.

## France: A Villa Where the Room You Get Isn't a Negotiation

**Added (2026-11-28) by the keyword-researcher fallback pass**, same reason as the entry above.

- Target audience: B2C
- Why this topic: WebSearch on villa cost-splitting for group trips (villapads.com's "Group
  Travel Under One Roof: Splitting a Villa Fairly") confirms the same organizer pain point
  already used to justify Italy's Tuscany and Puglia FAQs — uneven room sizes turning into a
  negotiation over who pays more, and the guide's own advice to settle the split before the trip
  rather than during it — but this generic advice guide is the *only* source addressing it; no
  France-specific villa operator (Simpson Travel, Villas of Distinction, Marriott Homes & Villas)
  offers a fixed-price structure that removes the negotiation entirely, they all price per villa
  or per room. France's existing FAQ list has only two entries (chef booking, lavender timing) —
  it's one of five country pages (with Spain, Croatia, Austria, Germany) that still lacks the
  organizer-pain-point FAQ already shipped for Italy, Portugal and Greece. France was picked
  first since Provence and the Dordogne are this product's most-requested French regions and the
  existing Italy FAQs (bedroom disputes, cost-chasing) transfer directly.
- Suggested page type: new FAQ entry on the existing France page (bedroom/cost-dispute angle,
  same pattern as Italy's Tuscany and Puglia FAQs)
- Status: **published** — checker-approved 2026-11-29, see
  `drafts/pages/france-bedroom-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Spain: One Price for the Whole Group, Not a Price Per Room

**Added (2026-11-30) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now
thirty-three days running since 2026-10-28, so this pass restocked fresh entries rather than
re-attempting it a thirty-third time. This continues the organizer-pain-point FAQ pattern
already shipped for Italy, Portugal, Greece and France.

- Target audience: B2C
- Why this topic: WebSearch on villa cost-splitting for group trips confirms the same pain point
  again — Avantstay's own guidance ("How to assign bedrooms without drama") recommends a
  percentage system where a primary suite might cover 30% of the rent against 20% for a standard
  room, and separately advises writing the room/price assignment down before anyone books; Houfy
  and Vrbo's newsroom survey both say "splitting" means different things to different groups and
  needs to be agreed per-person, per-bedroom or per-night in advance. None of these are villa
  operators, and no Mallorca/Ibiza/Andalusia/Costa Brava villa operator found (the same four
  regions already named on Spain's page) offers a fixed per-person price that removes the
  negotiation — they all price per villa or per room, exactly like the gap already closed for
  Italy, Portugal, Greece and France. Spain's existing FAQ list has only two entries (catered
  Mallorca confirmation, Ibiza suitability) — it's one of three country pages (with Croatia,
  Austria/Germany) still lacking this FAQ.
- Suggested page type: new FAQ entry on the existing Spain page (bedroom/cost-dispute angle, same
  pattern as Italy's Tuscany/Puglia FAQs and France's FAQ)
- Status: **published** — checker-approved 2026-11-30, see
  `drafts/pages/spain-bedroom-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Croatia: No One Chases Anyone for the Villa Money

**Added (2026-11-30) by the keyword-researcher fallback pass**, same reason as the entry above.

- Target audience: B2C
- Why this topic: WebSearch on Croatia-specific villa group cost-splitting found no Croatia
  villa operator (rentluxuryvillascroatia.com, Marriott Homes & Villas, Novasol) addressing
  bedroom-cost disputes at all — they price per villa by guest count only. The generic sources
  that do cover the pain point (Next Avenue's "How to Share a Vacation Villa and Remain Friends,"
  which advises settling the split before booking) confirm it's a recognized, recurring problem
  for any group villa booking, not something specific to one destination — the same generalized
  grounding already used to justify the Italy and France FAQs. Croatia's existing FAQ list has
  only two entries (general suitability, boat-day add-on) and is one of the three remaining
  country pages without this FAQ after Spain (above).
- Suggested page type: new FAQ entry on the existing Croatia page (bedroom/cost-dispute angle,
  same pattern as Italy, Portugal, Greece, France and Spain above)
- Status: **published** — checker-approved 2026-12-01, see
  `drafts/pages/croatia-bedroom-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` (`1fe9161`) from today.

## Austria: One All-Inclusive Price, Whether It's a Lakeside Chalet or a Ski Week

**Added (2026-11-30) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: The same organizer pain point again, this time with a ski-specific angle: a
  Mumsnet ski-chalet cost-sharing thread shows the dispute extends beyond summer villas into
  catered ski chalets — who pays for child-specific extras, whether a less-skiable room justifies
  a lower share — confirming the pain point applies to Austria's own dual summer/winter chalet
  model, not just a Mediterranean villa. No Austria chalet operator found addresses this with a
  fixed per-person price; they price per chalet or per bed. Austria's existing FAQ list has only
  two entries (catered chalet confirmation, Salzkammergut summer description) and, after Spain
  and Croatia above, is the last remaining country page (together with Germany) without this
  FAQ — Austria is picked ahead of Germany because its FAQ list is thinner (two entries vs.
  Germany's two, but Austria's chalet/ski framing gives a distinct angle from the five already
  shipped, rather than a sixth near-identical restatement).
- Suggested page type: new FAQ entry on the existing Austria page (bedroom/cost-dispute angle,
  same pattern as Italy, Portugal, Greece, France, Spain and Croatia above)
- Status: **published** — ski-week/room-proximity angle, checker-approved 2026-12-02, see
  `drafts/pages/austria-ski-chalet-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` (`9ff1d6f`) from today.

## Germany: One All-Inclusive Price, Whether It's a Mosel Wine Week or a Bavarian Alps Chalet

**Added (2026-12-03) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now
thirty-seven days running since 2026-10-28 (following on from the 2026-12-02 entry's own count
of thirty-six), so this pass restocked fresh entries rather than re-attempting it a
thirty-seventh time. This re-checked `../src/countries.py` directly against all
9 countries' `faq` lists: Italy, Portugal, Greece, France, Spain, Croatia and Austria all now
carry the bedroom/cost-dispute FAQ (one all-inclusive price per person, no per-room haggling).
Germany is the only remaining country page without it, and its `faq` list is also the shortest
on the site at only two entries.

- Target audience: B2C
- Why this topic: WebSearch on Bavarian Alps and Mosel Valley group villa/chalet rentals found no
  operator (Airbnb, Vrbo, Expedia, Casapilot and Houfy listings for Trarbach, Graach an der Mosel
  and the Garmisch/Grainau area) pricing a stay any way other than per night or per bedroom —
  several listings explicitly itemize a per-night rental fee plus a separate one-time cleaning/
  linen charge. Generic cost-splitting guidance (Houfy's "How to Split the Cost of a Group
  Vacation Rental Fairly") confirms groups are left to work out per-bedroom or per-head splits
  themselves, with no fixed per-person price removing the negotiation — the same generalized
  grounding already used to justify the France and Croatia FAQs, since no Germany-specific
  dispute story was found, same as those two cases.
- Suggested page type: new FAQ entry on the existing Germany page (bedroom/cost-dispute angle,
  same pattern as Italy, Portugal, Greece, France, Spain, Croatia and Austria above)
- Status: **published** — checker-approved 2026-12-03, see
  `drafts/pages/germany-bedroom-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Portugal: Picking Your Two Experiences Without the Group Vote Dragging On

**Added (2026-12-03) by the keyword-researcher fallback pass**, same reason as the Germany entry
above.

- Target audience: B2C
- Why this topic: WebSearch on group-vacation decision fatigue (Much Better Adventures' piece on
  decision fatigue in travel planning, Nomadic Matt's "paradox of choice" article, a TU Delft
  thesis finding couples get overwhelmed comparing too many options, and Avantstay's own advice
  to give the trip leader veto power over a few key items while putting everything else to a
  group vote) confirms choice overload is a real, recurring friction point in group trip
  planning — but none of this is destination- or operator-specific; it is generic travel-planning
  advice, the same kind of generalized grounding already used for the France/Croatia/Germany
  cost-dispute FAQs above, applied here to a different pain point (which experiences to pick, not
  how to split the cost). This product's own "choose 2 of 6 attractions" structure is a direct,
  built-in answer to that exact friction, and no country page currently has an FAQ explaining how
  the group actually makes that choice. Portugal is picked because its FAQ list (3 entries) has
  room and none of its existing FAQs touch decision-making, only logistics and timing.
- Suggested page type: new FAQ entry on the existing Portugal page (decision-fatigue angle,
  distinct from every bedroom/cost-dispute FAQ above)
- Status: **published** — checker-approved 2026-12-04, see
  `drafts/pages/portugal-two-experiences-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` (`93bc9d0`) from today.

## Croatia: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-05) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now 39 days
running since 2026-10-28, so this pass restocked fresh entries rather than re-attempting it a
thirty-ninth time. This re-checked `../src/countries.py` directly against all 9 countries' `faq`
lists: every other country's FAQ list mentions the private chef explicitly somewhere (a
confirmation question, or a chef reference inside another answer) — Croatia is the only one of
the nine whose three FAQs (general suitability, boat-day add-on, villa-money bedroom dispute)
never mention the chef at all, despite the private chef being named as a core feature in
Croatia's own `intro` copy.

- Target audience: B2C
- Why this topic: WebSearch on catered villas and private chefs (Inspirato, Fantasia Villas,
  Tripwix, Haute Retreats, Take a Chef, Villanovo, Elite Havens) shows every competitor in this
  exact market treats "the chef handles dietary restrictions and allergies, gathered in a
  pre-arrival form" as a standard, explicitly marketed capability — several name it outright as a
  selling point (Elite Havens: the chef "will customize any dish for allergies or picky eaters").
  Eagle's Europe already does this structurally (one chef, one group, no shared hotel kitchen to
  navigate), but no country page states it anywhere, and Croatia's page does not even confirm the
  chef exists in its FAQ list, let alone that dietary needs are handled — a direct, verifiable gap
  against what every competitor already promises in writing.
- Suggested page type: new FAQ entry on the existing Croatia page (chef/dietary-accommodation
  angle, distinct from Croatia's existing suitability, boat-day and bedroom-dispute FAQs)
- Status: **published** — checker-approved 2026-12-05, see
  `drafts/pages/croatia-chef-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on `main`
  from today.

## France: Picking Two of Four Regions Without a Long Group Vote

**Added (2026-12-05) by the keyword-researcher fallback pass**, same reason as the entry above.
Applies the same decision-fatigue pattern shipped for Portugal on 2026-12-04 to a second country.

- Target audience: B2C
- Why this topic: Further WebSearch on group-trip decision fatigue (Avantstay's "how to plan a
  group vacation without falling apart" and "first-time group trip planner's guide," Simpson
  Travel's note that being the organizer "can suck up hours in research") confirms the same
  friction already used to justify Portugal's FAQ: large groups stall when faced with too many
  open-ended choices, and the practical fixes these sources suggest (limit the shortlist, assign
  a deadline, let one person decide) all describe working around a problem this product's "pick 2
  of 6" structure avoids by design. France's four regions (Provence, Côte d'Azur, Dordogne,
  Bordeaux) each now carry a named, distinct day (market-and-ochre-village, hill-village-and-
  coastal-path, canoe-and-market, château tasting) — a natural "choose two" set, and none of
  France's existing three FAQs (chef confirmation, lavender timing, bedroom dispute) touch
  decision-making at all.
- Suggested page type: new FAQ entry on the existing France page (decision-fatigue angle, same
  pattern as Portugal's FAQ above)
- Status: **published** — checker-approved 2026-12-06, see
  `drafts/pages/france-two-regions-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Italy: How Far Ahead Should We Book, Especially for Tuscany, Amalfi or Lake Como?

**Added (2026-12-05) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch on luxury villa booking lead times finds specific, named guidance for
  exactly Italy's most in-demand regions — one Italy-focused guide recommends booking Tuscany and
  the Amalfi Coast 9-12 months ahead given how fast high-demand areas fill, and a Lake Como
  specialist advises booking "as far as a year in advance." Generic sources (Simpson Travel,
  villapads.com, Tripwix) corroborate that larger group properties in peak season are among the
  first availability to tighten, and that add-ons (chef, transfers) should be booked early too.
  No current FAQ on any country page addresses booking lead time at all, and Italy is the
  strongest fit since the named guidance is specific to its own regions (Tuscany, Amalfi, Como),
  not generic.
- Suggested page type: new FAQ entry on the existing Italy page (booking-timing angle, distinct
  from Italy's existing chef, best-region, Puglia-cost and Tuscany-bedroom FAQs)
- Status: **published** — checker-approved 2026-12-07, see
  `drafts/pages/italy-booking-lead-time-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on
  `main` from today.

## Spain: Choosing Two of Four Regions Without a Long Group Vote

**Added (2026-12-08) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now 42 days
running since 2026-10-28, so this pass restocked fresh entries rather than re-attempting it a
forty-second time. This continues the decision-fatigue FAQ pattern already shipped for Portugal
(2026-12-04) and France (2026-12-06), applied here to a third country.

- Target audience: B2C
- Why this topic: Further WebSearch on group villa planning (groupaccommodation.com's "Villa
  Holidays: Why Families Love Them," which advises appointing a decision-maker/trip-planner and
  agreeing the destination first precisely because groups otherwise stall; a "Two Weeks in
  August" villa-holiday survival guide describing shared decisions as a recurring source of
  friction once a group settles in) confirms the same generic choice-overload pain point already
  used to justify the Portugal and France FAQs — no Spain-specific source was found, same as
  those two cases. Spain's page names four regions (Mallorca, Ibiza, Andalusia, Costa Brava),
  each already carrying its own named day (Tramuntana hike-and-tasting, Moscarter lighthouse
  loop, Ronda-and-white-villages, Camí de Ronda-and-medieval-villages) — a natural "choose two"
  set, and none of Spain's existing three FAQs (Mallorca catered confirmation, Ibiza suitability,
  bedroom dispute) touch decision-making at all.
- Suggested page type: new FAQ entry on the existing Spain page (decision-fatigue angle, same
  pattern as the Portugal and France FAQs above)
- Status: **published** — checker-approved 2026-12-08, see
  `drafts/pages/spain-two-regions-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on
  `main` from today.

## Switzerland: Choosing Two of Three Regions Without a Long Group Vote

**Added (2026-12-08) by the keyword-researcher fallback pass**, same reason as the Spain entry
above.

- Target audience: B2C
- Why this topic: Same generalized decision-fatigue grounding as the Spain entry above — no
  Switzerland-specific source addresses choosing between regions for a group stay, so this relies
  on the same generic group-planning advice (appoint a decision-maker, agree the base first)
  already used for Portugal, France and Spain. Switzerland's page names three regions (Engadin &
  St. Moritz, Zermatt, Lavaux & Lake Geneva), each already carrying its own named day (a lake
  walk to Lej da Staz or Heidi's Flower Trail, the Gornergrat railway and Five Lakes Trail, the
  St-Saphorin–Chexbres or Épesses–Lutry terrace walks) — a natural "choose two" set. None of
  Switzerland's existing three FAQs (catered chalets, summer suitability, corporate offsite) touch
  decision-making, and Switzerland's FAQ list is one of the shortest on the site alongside Austria
  and Germany, all still missing this angle.
- Suggested page type: new FAQ entry on the existing Switzerland page (decision-fatigue angle,
  same pattern as Portugal, France and Spain above)
- Status: **published** — checker-approved 2026-12-09, see
  `drafts/pages/switzerland-two-regions-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]`
  commit on `main` from today.

## Austria: Choosing Two of Three Regions Without a Long Group Vote

**Added (2026-12-08) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: Same generalized decision-fatigue grounding again — WebSearch on group ski-trip
  organizing (Sno's advice to nominate a group leader early and agree the board basis before
  searching; Snowmagazine's advice to clarify upfront what a package budget covers) confirms the
  same choice-overload pattern extends into Austria's dual summer/ski model, with no
  Austria-specific source addressing a choice between regions. Austria's page names three regions
  (Tyrol, Salzkammergut, Wachau Valley), each already carrying its own named day (Seefeld's
  circular walks to Triendlsäge, the Fuschlsee-to-Hallstatt day, the Dürnstein-to-Melk Abbey
  river crossing) — a natural "choose two" set. None of Austria's existing three FAQs (catered
  chalet, Salzkammergut summer, ski-week bedroom dispute) touch decision-making. Austria is picked
  ahead of Germany (the other remaining country without this FAQ) only because it was the last of
  the three thin-FAQ countries left untouched after today's Spain and Switzerland entries;
  Germany remains available for a future pass.
- Suggested page type: new FAQ entry on the existing Austria page (decision-fatigue angle, same
  pattern as Portugal, France, Spain and Switzerland above)
- Status: **published** — checker-approved 2026-12-10, see
  `drafts/pages/austria-two-regions-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`0c934d8`) on `main` from today.

## Germany: Choosing Two of Three Regions Without a Long Group Vote

**Added (2026-12-11) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human call, now 45 days
running since 2026-10-28, so this pass restocked fresh entries rather than re-attempting it a
forty-fifth time. This pass re-checked `../src/countries.py` directly against all 9 countries'
`faq` lists for the decision-fatigue "choose two regions" pattern already shipped for Portugal
(as "two experiences"), France, Spain, Switzerland and Austria: **four countries still lack it —
Italy, Greece, Croatia and Germany** (the topic map's own prior notes undercounted this, having
said Germany was the only one left after the 2026-12-08 Austria entry; a fresh read of the file
shows otherwise). Of the four, Germany's FAQ list is the shortest on the entire site at three
entries, so it's picked first; Greece and Croatia follow as the next two entries below, and Italy
is left out of this pass — its page has six regions, not three or four, so "choose two" maps
less cleanly onto a simple either/or choice and deserves its own framing rather than a mechanical
copy of this pattern.

- Target audience: B2C
- Why this topic: WebSearch on group-trip decision fatigue (Much Better Adventures on decision
  fatigue in travel planning, Nomadic Matt's "paradox of choice" piece, Avantstay's own advice on
  picking a destination when a group can't agree) confirms the same generic choice-overload
  pattern already used to justify the Portugal, France, Spain, Switzerland and Austria entries —
  no Germany-specific source was found, same as those cases. Germany's page names three regions
  (Bavarian Alps, Mosel Valley, Lake Constance), each already carrying its own named day
  (Neuschwanstein-and-Eibsee, a family winery tasting between Traben-Trarbach and Zell, Mainau
  Island and Meersburg Castle) — a natural "choose two" set, and none of Germany's three existing
  FAQs (Mosel suitability, Bavarian chalets, bedroom dispute) touch decision-making at all.
- Suggested page type: new FAQ entry on the existing Germany page (decision-fatigue angle, same
  pattern as Portugal, France, Spain, Switzerland and Austria above)
- Status: **published** — checker-approved 2026-12-11, see
  `drafts/pages/germany-two-regions-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Greece: Choosing Two of Four Regions Without a Long Group Vote

**Added (2026-12-11) by the keyword-researcher fallback pass**, same reason as the Germany entry
above.

- Target audience: B2C
- Why this topic: Same generalized decision-fatigue grounding as the Germany entry above — no
  Greece-specific source addresses choosing between regions for a group villa stay. Greece's page
  names four regions (Crete, the Cyclades, the Peloponnese, Corfu), each already carrying its own
  named day (Knossos/Elafonissi/Archanes wine villages, a Delos-and-Antiparos-cave day, Mystras
  and the Mani's tower villages, Paleokastritsa's coves and an Old Town evening) — a natural
  "choose two" set. None of Greece's existing four FAQs (Crete chef, best island, Crete for two
  couples, Cyclades ferry logistics) touch decision-making between regions.
- Suggested page type: new FAQ entry on the existing Greece page (decision-fatigue angle, same
  pattern as Germany above and Portugal/France/Spain/Switzerland/Austria before it)
- Status: **published** — checker-approved 2026-12-12, see
  `drafts/pages/greece-two-regions-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`364eefa`) on `main` from that day. **Bookkeeping correction (2026-12-13):** this entry was
  left at `drafted — pending checker review` after it actually published on 2026-12-12 — the
  commit and that day's report both confirm it went live same-day. Fixed here so the next pass
  doesn't mistake this for still-pending (same recurring bookkeeping slip as Algarve, Crete, Lake
  Como and Dalmatian Coast earlier).

## Croatia: Choosing Two of Three Regions Without a Long Group Vote

**Added (2026-12-11) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: Same generalized decision-fatigue grounding again — no Croatia-specific source
  addresses choosing between regions for a group stay. Croatia's page names three regions
  (Dalmatian Coast, Hvar, Istria), each already carrying its own named day (a Blue Cave speedboat
  day via Hvar and the Pakleni Islands, lavender rows at Velo Grablje or a Pakleni sailing day,
  a Motovun truffle hunt or Grožnjan and a Malvazija tasting) — a natural "choose two" set. None
  of Croatia's existing four FAQs (general suitability, boat-day add-on, bedroom-money dispute,
  chef dietary handling) touch decision-making between regions.
- Suggested page type: new FAQ entry on the existing Croatia page (decision-fatigue angle, same
  pattern as Germany and Greece above)
- Status: **published** — checker-approved 2026-12-13, see
  `drafts/pages/croatia-two-regions-no-vote-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Switzerland: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-14) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human decision, now 47
days running since 2026-10-28, so this pass restocked fresh entries rather than re-attempting it
a forty-seventh time. This re-checked `../src/countries.py` directly against all 9 countries'
`faq` lists: Croatia is the only one that explicitly confirms the chef handles dietary
restrictions/allergies (added 2026-12-05) — every other country, including Switzerland, mentions
the chef only as a general amenity, never dietary handling specifically.

- Target audience: B2C
- Why this topic: WebSearch on private villa/chalet chefs and dietary accommodation finds this is
  an industry-wide norm, not specific to any one destination — Emma Villas (an Italy-focused
  operator) requires allergies in writing at menu-confirmation time; GroupAccommodation.com's
  guide to hiring a private chef for a group stay advises putting dietary restrictions and the
  final guest count in writing before the chef arrives, specifically for group bookings; Isleblue
  and Take a Chef both list a dietary/allergy/cuisine-preference intake as a standard pre-arrival
  step for villa chef bookings. None of these are Switzerland-specific, but neither was the
  research used to justify Croatia's version of this FAQ (Inspirato, Fantasia Villas, Tripwix,
  Elite Havens, etc.) — the pattern generalizes across the whole catered-chef market, which is
  exactly the grounding Croatia's entry used. Switzerland is picked next because its chalet model
  leans on rich, fixed-format meals (fondue, raclette) named in its own `table` copy, where a
  dietary question is a natural, concrete thing an organizer would actually ask before booking,
  and because it already serves a second audience (the corporate-offsite FAQ) that broadens who
  might ask it.
- Suggested page type: new FAQ entry on the existing Switzerland page (chef/dietary-accommodation
  angle, same pattern as Croatia's chef-dietary FAQ above)
- Status: **published** — checker-approved 2026-12-14, see
  `drafts/pages/switzerland-chef-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on
  `main` from today.

## Italy: Narrowing Six Regions Down Before Anyone Has to Vote

**Added (2026-12-14) by the keyword-researcher fallback pass**, same reason as the entry above.
Every other country's page now has a "choose two regions without a long group vote" FAQ (Portugal,
France, Spain, Switzerland, Austria, Germany, Greece, Croatia), but Italy was deliberately left out
of that mechanical rollout on 2026-12-11's pass: its page has six regions (Tuscany, Amalfi Coast,
Puglia, Sicily, Lake Como, Sardinia), not three or four, so a straight "choose between these two"
framing doesn't fit the same way — it needs its own angle.

- Target audience: B2C
- Why this topic: WebSearch on choice overload with a large option set (rather than a simple
  either/or) confirms the relevant fix is different in kind, not just degree — Nomadic Matt's
  "Too Many Places: Overcoming the Paradox of Choice" explicitly recommends starting from a long
  list and refining it against a few criteria until it narrows down, rather than deciding among
  everything at once; a 2017 Emerald Publishing chapter on tourist choice-overload research names
  "reducing choice-set complexity" — shrinking the set before deciding — as a distinct remedy from
  simply picking between two known options; Atlassian's own decision-fatigue guidance recommends
  prioritizing and sequencing choices because fatigue compounds with each additional option
  compared. No source addresses a six-region group vote specifically, so this should be framed
  around the general "shrink the list first, then pick" pattern rather than a group-travel-specific
  statistic. Italy's existing FAQ list (chef confirmation, best-region recommendation, Puglia
  cost-dispute, Tuscany bedroom-dispute, booking lead time) already has a "which region is best"
  entry that gestures at this but doesn't address the mechanics of narrowing six down with a group.
- Suggested page type: new FAQ entry on the existing Italy page (six-region narrowing angle,
  distinct from the mechanical "choose two of three/four" FAQs shipped elsewhere — frame it as
  narrowing to a shortlist first, not a straight either/or)
- Status: **published** — checker-approved 2026-12-15, see
  `drafts/pages/italy-six-regions-narrowing-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`1d33370`) on `main` from today.

## Portugal: One All-Inclusive Price, Not a Price Per Room

**Added (2026-12-16) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human decision, now 49
days running since 2026-10-28, so this pass restocked fresh entries rather than re-attempting it
a forty-ninth time. This pass re-checked `../src/countries.py` directly against all 9 countries'
`faq` lists for the bedroom/cost-dispute FAQ pattern already shipped for Italy, France, Spain,
Croatia, Austria and Germany: **three countries still lack it — Portugal, Greece and
Switzerland.** Portugal's FAQ list is the shortest of the three (4 entries, versus 5 each for
Greece and Switzerland), so it's picked first; Greece and Switzerland follow as the next two
entries below.

- Target audience: B2C
- Why this topic: WebSearch on group villa cost-splitting for the Algarve/Portugal specifically
  found no villa operator offering a fixed per-person price — one Algarve listing search
  (sun-hat-villas.com's "Casa Rebela") prices the whole house with add-on fees (optional
  air-conditioning, a refundable security deposit, a per-guest group deposit, plus Portugal's
  own per-person-per-night tourist tax), leaving a group to work out the split themselves. The
  same generalized cost-splitting guide already used to justify the France, Croatia and Germany
  FAQs (Houfy's "How to Split the Cost of a Group Vacation Rental (Fairly)") turned up again here,
  confirming the pain point is generic across destinations, not something any Portugal-specific
  operator has solved — the guide itself recommends agreeing a room plan and split method in
  writing before anyone pays, exactly the negotiation this product's fixed per-person pricing
  removes entirely. Portugal's existing FAQ list (quinta-Douro confirmation, Algarve-outside-summer
  timing, all-inclusive-vs-resort, itinerary-without-a-vote) has no bedroom/cost-dispute entry at
  all, unlike Italy, France, Spain, Croatia, Austria and Germany.
- Suggested page type: new FAQ entry on the existing Portugal page (bedroom/cost-dispute angle,
  same pattern as Italy, France, Spain, Croatia, Austria and Germany above)
- Status: **published** — checker-approved 2026-12-16, see
  `drafts/pages/portugal-bedroom-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  on `main` from today.

## Greece: One All-Inclusive Price, Not a Price Per Room

**Added (2026-12-16) by the keyword-researcher fallback pass**, same reason as the Portugal entry
above.

- Target audience: B2C
- Why this topic: WebSearch on group villa cost-splitting for Greece specifically found only
  per-villa, per-night pricing with no per-room breakdown (Villanovo's large-group Greek villas,
  e.g. a 4-bedroom Crete villa at €600-900/night and an 8-bedroom Mykonos villa at
  €1,000-3,700/night; Marriott Homes & Villas lists per-night rates starting at $30 across its
  752 large-group Greek listings) — none of these address how a group actually divides that
  nightly figure between couples with different-sized bedrooms. No Greece-specific source
  addresses the dispute itself, the same generalized gap already closed for France, Croatia and
  Germany using generic cost-splitting guidance rather than a destination-specific source. Greece's
  existing FAQ list (Crete chef, best island, Crete for two couples, Cyclades ferry logistics,
  choose-two-regions) has no bedroom/cost-dispute entry at all, unlike Italy, France, Spain,
  Croatia, Austria and Germany.
- Suggested page type: new FAQ entry on the existing Greece page (bedroom/cost-dispute angle, same
  pattern as Italy, France, Spain, Croatia, Austria and Germany above)
- Status: **published** — checker-approved 2026-12-17, see
  `drafts/pages/greece-bedroom-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`f472791`) on `main` from today.

## Switzerland: One All-Inclusive Price, Whether It's a Summer Chalet or a Ski Week

**Added (2026-12-16) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch on group chalet cost-splitting in Switzerland found a Zermatt listing
  (Chalet Shalimar on isleblue.co) that prices a 5-bedroom chalet at a 3-bedroom rate with two
  rooms locked off — direct evidence that bedroom count drives the price, with no guidance on how
  a group splits that price fairly between couples. UK ski agencies (Alpine Answers, mentioning
  "very good group discounts") price chalets per-person but at a single blended rate regardless of
  room, leaving the better-room-costs-more negotiation to the group itself — the same gap already
  closed for Austria's ski-week FAQ using the same framing. Switzerland's existing FAQ list
  (catered chalets, summer suitability, corporate offsite, choose-two-regions, chef dietary) has no
  bedroom/cost-dispute entry at all, despite Austria and Germany (its closest dual summer/ski
  comparables) both having one already.
- Suggested page type: new FAQ entry on the existing Switzerland page (bedroom/cost-dispute angle,
  summer-chalet-or-ski-week framing like Austria's version, same underlying pattern as Italy,
  France, Spain, Croatia, Austria and Germany above)
- Status: **published** — checker-approved 2026-12-18, see
  `drafts/pages/switzerland-chalet-ski-cost-dispute-faq.md` and the `[PUBLISHED TO PRODUCTION]`
  commit (`99b7718`) on `main` from today.

## Austria: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-19) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human decision, now 52
days running since 2026-10-28, so this pass restocked fresh entries rather than re-attempting it
a fifty-second time. This re-checked `../src/countries.py` directly against all 9 countries'
`faq` lists for the chef/dietary-accommodation FAQ pattern first shipped for Croatia (2026-12-05)
and Switzerland (2026-12-14): **7 countries still lack it — Italy, France, Spain, Portugal,
Greece, Austria and Germany.** Austria is picked first of the three entries added today because
it shares Switzerland's dual summer/winter chalet model, and fresh WebSearch surfaced a sharper,
ski-chalet-specific framing than the general one used for Croatia/Switzerland (see below) that
fits Austria's own winter stays particularly well. Germany and France follow as the next two
entries below; Spain, Portugal, Greece and Italy remain available for a future pass.

- Target audience: B2C
- Why this topic: WebSearch on catered villa/chalet dietary handling (igluski.com's "5 common
  dietary requirements questions on chalet holidays," skiworld.co.uk's dedicated
  `/dietary-requests` page, Quarterdeck's chalet-chef-hire checklist) confirms catered-chalet
  operators treat this as routine, but with a detail not surfaced in the research used for
  Croatia/Switzerland: several explicitly say a serious or multi-restriction allergy should be
  raised at the enquiry stage, before the booking is confirmed, not simply gathered later —
  because flexibility depends on the property's kitchen setup and local ingredient availability.
  No Austria-specific villa/chalet operator (Take a Chef's own "Private Chef in Austrian Alps"
  page included) states this plainly as a selling point. Austria's existing FAQ list (catered
  chalet confirmation, Salzkammergut summer, ski-week bedroom dispute, choose-two-regions) has no
  dietary-accommodation entry at all, unlike Croatia and Switzerland.
- Suggested page type: new FAQ entry on the existing Austria page (chef/dietary-accommodation
  angle, same underlying pattern as Croatia and Switzerland above, framed around raising needs
  early rather than just "before arrival")
- Status: **published** — checker-approved 2026-12-19, see
  `drafts/pages/austria-chef-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on `main`
  from today.

## Germany: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-19) by the keyword-researcher fallback pass**, same reason as the Austria entry
above.

- Target audience: B2C
- Why this topic: Same research as the Austria entry above — the catered-chalet dietary-intake
  pattern (igluski.com, skiworld.co.uk, Quarterdeck) applies equally to Germany's own Bavarian
  Alps chalet model, and the chef-booking platform ChefMaison (Germany-based) asks for dietary
  preferences and allergies as a standard part of its own booking form, confirming the practice is
  already normal for German chalet/villa chefs generally — but no catered-villa or chalet listing
  found for the Bavarian Alps, Mosel Valley or Lake Constance states it as a guarantee. Germany's
  existing FAQ list (Mosel suitability, Bavarian chalets, bedroom-cost-dispute, choose-two-regions)
  has no dietary-accommodation entry at all, and its FAQ list is tied for shortest on the site
  (4 entries, same as Austria, France and Spain).
- Suggested page type: new FAQ entry on the existing Germany page (chef/dietary-accommodation
  angle, same pattern as Croatia, Switzerland and the Austria entry above)
- Status: **published** — checker-approved 2026-12-20, see
  `drafts/pages/germany-chef-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on `main`
  from today.

## France: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-19) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch on villa chef dietary handling in France and Spain found a villa-chef
  network stating its chefs cater to vegetarian, vegan, gluten-free, kosher, halal and various
  food allergies, gathered during a pre-arrival consultation, and a Provence villa concierge that
  asks about group composition and dietary needs up front as standard practice — the same
  industry-wide norm already used to justify Croatia's and Switzerland's versions of this FAQ, not
  a France-specific finding, the same generalized grounding pattern used repeatedly elsewhere on
  this topic map (e.g. the France/Croatia/Germany bedroom-cost-dispute FAQs). No villa operator in
  the search results names kosher or halal handling specifically, which is a detail worth
  surfacing given the product's B2C Israeli-leaning audience. France's existing FAQ list (chef
  confirmation, lavender timing, bedroom-cost-dispute, choose-two-regions) has no dedicated
  dietary-accommodation entry, despite its first FAQ already confirming a private chef generally.
- Suggested page type: new FAQ entry on the existing France page (chef/dietary-accommodation
  angle, same pattern as Croatia, Switzerland, Austria and Germany above — consider naming kosher
  and halal explicitly, a detail not yet used in Croatia's or Switzerland's versions)
- Status: **published** — checker-approved 2026-12-21, see
  `drafts/pages/france-chef-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`de05f7a`) on `main` from today. Named kosher and halal explicitly per this entry's own
  suggestion, phrased as "kosher-style or halal-style requests" to avoid implying certification.

## Spain: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-22) by the keyword-researcher fallback pass** — the topic map's only
`not started` entry (the leadership-retreat FAQ) is still blocked on a human decision, now 55
days running since 2026-10-28, so this pass restocked fresh entries rather than re-attempting it
a fifty-fifth time. This re-checked `../src/countries.py` directly against all 9 countries' `faq`
lists for the chef/dietary-accommodation FAQ pattern shipped so far for Croatia, Switzerland,
Austria, Germany and France: **4 countries still lack it — Italy, Spain, Portugal and Greece**
(confirmed by grepping "dietary" and "allerg" across the file — only those five existing FAQ
entries match). Spain is picked first of the three entries added today because its `faq` list is
the shortest of the four remaining (4 entries, versus 5 for Portugal, 6 for Greece and 6 for
Italy) — the same shortest-list tie-break used repeatedly throughout this file. Portugal and
Greece follow as the next two entries below; Italy remains available for a future pass since its
six-region page already has its own distinct FAQ pattern (the narrowing-six-regions entry) and
deserves the same individual attention when it's picked up.

- Target audience: B2C
- Why this topic: WebSearch on Spanish villa private-chef services (Fantasia Villas, Tripwix)
  confirms the same industry-wide norm already used to justify Croatia's, Switzerland's,
  Austria's, Germany's and France's versions of this FAQ — chefs cover vegetarian, vegan,
  gluten-free, kosher and halal diets and various food allergies, gathered in a pre-arrival
  consultation before the stay, not something any single Spain operator treats as unique. No
  Spain-specific villa operator (searched alongside Mallorca, Ibiza, Andalusia and Costa Brava
  listings) states a guarantee on this in writing on a destination page. Spain's existing FAQ list
  (catered Mallorca confirmation, Ibiza suitability, bedroom-cost-dispute, choose-two-regions) has
  no dietary-accommodation entry at all, unlike Croatia, Switzerland, Austria, Germany and France.
- Suggested page type: new FAQ entry on the existing Spain page (chef/dietary-accommodation angle,
  same pattern as Croatia, Switzerland, Austria, Germany and France above)
- Status: **published** — checker-approved 2026-12-22, see
  `drafts/pages/spain-chef-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit (`ebccfe2`)
  on `main` from today.

## Portugal: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-22) by the keyword-researcher fallback pass**, same reason as the Spain entry
above.

- Target audience: B2C
- Why this topic: WebSearch on Algarve/Portugal villa private-chef services (The Real Algarve,
  Take a Chef, Tripwix, and several individual chef listings) shows the same pattern again — menus
  are built around dietary needs and allergies, gathered before arrival, treated as routine rather
  than exceptional. No Portugal-specific operator states it as a guarantee across the Algarve,
  Comporta, the Douro Valley or Sintra. Portugal's existing FAQ list (quinta-Douro confirmation,
  Algarve-outside-summer timing, all-inclusive-vs-resort, itinerary-without-a-vote,
  bedroom-cost-dispute) has no dietary-accommodation entry at all, the same gap already closed for
  Croatia, Switzerland, Austria, Germany and France.
- Suggested page type: new FAQ entry on the existing Portugal page (chef/dietary-accommodation
  angle, same pattern as Croatia, Switzerland, Austria, Germany, France and the Spain entry above)
- Status: **published** — checker-approved 2026-12-23, see
  `drafts/pages/portugal-chef-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`69028e2`) on `main` from today.

## Greece: Does the Private Chef Handle Dietary Restrictions and Allergies?

**Added (2026-12-22) by the keyword-researcher fallback pass**, same reason as the two entries
above.

- Target audience: B2C
- Why this topic: WebSearch on Greek villa private-chef services (Fantasia Villas, Grecotel,
  Emma Villas, several Crete-based chef listings) confirms the same pattern a fourth time — guests
  are asked to flag allergies or preferences before booking, and chefs explicitly list vegan,
  gluten-free, kosher-friendly and allergy-sensitive cooking as standard. No Greece-specific
  operator (searched across Crete, the Cyclades, the Peloponnese and Corfu) states this as a
  guarantee on a destination page. Greece's existing FAQ list (Crete chef, best island, Crete for
  two couples, Cyclades ferry logistics, choose-two-regions, bedroom-cost-dispute) has no
  dietary-accommodation entry at all, despite its very first FAQ already confirming a private chef
  generally — the same gap already closed for Croatia, Switzerland, Austria, Germany and France.
- Suggested page type: new FAQ entry on the existing Greece page (chef/dietary-accommodation
  angle, same pattern as Croatia, Switzerland, Austria, Germany, France and the Spain and Portugal
  entries above)
- Status: **published** — checker-approved 2026-12-24, see `drafts/pages/greece-chef-dietary-faq.md`
  and the `[PUBLISHED TO PRODUCTION]` commit (`e6f14a7`) on `main` from today. Greece was the last
  of the nine country pages still missing this FAQ.

---

**Added (2026-12-25) by the keyword-researcher fallback pass.** With the chef/dietary gap now
closed on all nine country pages (Italy through Germany), today's pass read `../src/countries.py`
in full again to find the next real gap rather than repeat an exhausted pattern, then ran
WebSearch against current competitor and corporate-retreat sources. The one "not started" entry
already on this file (the villa-vs-hotel B2B entry below) stays blocked on a human call about
which country it belongs on, so it wasn't re-attempted; these three new entries don't overlap it.

## Germany: Can a Leadership Offsite Trust the WiFi for Calls Back to the Office?

- Target audience: B2B
- Why this topic: WebSearch on 2026 corporate-retreat-villa guides (Avantstay's corporate retreat
  booking guide, The Thinking Traveller's "luxury corporate retreats" collection, teamout.com's
  "Best Corporate Retreat Venues in Europe for 2026") converges on one practical worry above all
  others for a villa-based offsite: whether the property's internet can actually carry a full day
  of video calls, screen-sharing and cloud tools for the whole group, not just browsing. None of
  these are Eagle's-Europe-specific, and none address it as a pre-booking confirmation step rather
  than a property spec sheet claim. Germany's page already has a business-adjacent framing in its
  own intro ("Germany surprises groups who expect only cities") but, unlike Switzerland (which has
  the "can a company book..." FAQ, published 2026-10-27), has no B2B FAQ at all yet — and
  Switzerland's existing entry answers a different question (can a company book at all) than this
  one (can the group actually work from there). This is a connectivity/working-logistics angle,
  not a duplicate.
- Suggested page type: new FAQ entry on the existing Germany page (B2B leadership-offsite angle,
  framed the same provable way as the existing dietary-accommodation FAQs — what Eagle's Europe
  confirms before booking, not an unverified claim about any specific villa's WiFi speed)
- Status: **published** — checker-approved 2026-12-25, see
  `drafts/pages/germany-corporate-wifi-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`fa54be7`) on `main` from that day. **Bookkeeping correction (2026-12-27):** this entry was
  left at `drafted — pending checker review` after it actually published on 2026-12-25 — the
  commit and that day's report both confirm it went live same-day, and the FAQ is live in
  `src/countries.py`'s Germany `faq` list today. Fixed here so this pass doesn't duplicate work
  on an already-published entry (same recurring bookkeeping slip as Algarve, Crete, Lake Como,
  Dalmatian Coast and Greece earlier).

## Austria: Winter Offsite — Can a Leadership Team Ski and Still Get a Full Work Day In?

- Target audience: B2B
- Why this topic: The same corporate-retreat research (teamout.com, bizbash's "How to Plan a
  Better Corporate Retreat" piece) repeatedly pairs winter offsites with working-ski-week formats
  — a team splits days between slope time and a working block, which only works logistically in a
  catered chalet with its own kitchen and quiet rooms, not a hotel. Austria's Tyrol region already
  has strong ski-week B2C copy (the existing dietary FAQ even calls out "a catered ski week in
  Tyrol" specifically) but, like Germany before this pass, has zero B2B presence despite being
  exactly the kind of catered-chalet-in-ski-season setup this search pattern describes. This
  mirrors the Germany entry above in audience and connectivity angle but is grounded in the
  winter/ski-week framing specific to Austria, not a copy-paste of the Germany entry.
- Suggested page type: new FAQ entry on the existing Austria page (B2B winter-offsite angle)
- Status: **published** — checker-approved 2026-12-27, see
  `drafts/pages/austria-winter-offsite-ski-work-faq.md` and the `[PUBLISHED TO PRODUCTION]`
  commit (`8e353f5`) on `main` from today.

## Croatia: How Many Couples Actually Fit, and What's the Shortest Trip Worth Booking?

- Target audience: B2C
- Why this topic: WebSearch on large-villa-group operators (James Villas' "villas for large
  groups," Simpson Travel's large-villa pages, Isle Blue's minimum-stay FAQ) shows two questions
  recur constantly for a multi-couple group: how many couples a property actually sleeps, and
  whether a short trip is even bookable or everything has a long minimum stay. Across all nine
  `../src/countries.py` pages, only one FAQ (Greece's Crete entry, "Is a Crete exclusive private
  resort worth it for just two couples?") touches this at all, and it answers only the small-group
  half of the question for one region. Croatia's existing FAQ list (general suitability, boat day,
  group-payment, dietary, pick-two-regions-without-a-vote) has nothing on sizing or trip length,
  and Croatia's own regions (Dalmatian Coast, Hvar, Istria) already describe properties ranging
  from an intimate stay to a large group, making it a natural fit to generalize this answer beyond
  Crete.
- Suggested page type: new FAQ entry on the existing Croatia page (group-size/trip-length
  matching angle — framed as "tell us your numbers and dates, we match the exclusive private
  resort," not a specific invented bedroom count or minimum-night number, since no agent has a
  real figure to cite)
- Status: **published** — checker-approved 2026-12-28, see
  `drafts/pages/croatia-group-size-trip-length-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit
  (`d4f94c6`) on `main` from today.

## Italy: Does the Private Chef Handle Dietary Restrictions and Allergies?

- Target audience: B2C
- Why this topic: a direct re-read of `../src/countries.py` (not WebSearch this time — the gap
  is visible in the file itself) shows the "Can your private chef handle allergies or dietary
  restrictions" FAQ has now been published for all eight other countries — France, Spain,
  Portugal, Greece, Croatia, Switzerland, Austria and Germany — but **not Italy**, which still
  has only six FAQ entries (chef/Tuscany, best region, Puglia group-payment, Tuscany bedroom
  organizing, booking lead time, narrowing six regions) and none of them mention dietary needs or
  allergies at all. Italy is the single most-requested destination per its own intro copy
  ("Tuscany... our most requested journey"), so this is the highest-value remaining gap in the
  whole dietary-FAQ rollout, not a new angle — it is finishing a pattern already checker-approved
  eight times elsewhere.
- Suggested page type: new FAQ entry on the existing Italy page, matching the exact
  question/answer pattern already live on the other eight country pages (gather dietary needs
  before arrival, chef plans every meal around them, name an Italy-specific dish or two the chef
  would be working around — e.g. the fresh pasta/market-vegetable language already in Italy's own
  `"table"` field — rather than reusing another country's wording verbatim)
- Status: **published** — checker-approved 2026-12-29, see
  `drafts/pages/italy-dietary-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit (`66e95f8`) on
  `main` from today. **Correction (2026-12-31):** commit `66e95f8` never actually reached
  `origin/main` — it landed on the `claude/inspiring-wozniak-mfm6dh` branch only (confirmed by
  comparing `git log origin/main` against this branch on 2026-12-31: `origin/main`'s tip is still
  `3e254fe`, the 2026-12-28 run). The FAQ text is correct and checker-approved, but it has not
  been live on eagleseurope.com since this date as the commit message claimed. See the
  2026-12-31 report for the root cause (session branch scoping) and what's needed to actually
  publish it.

## Italy: Can a Leadership Team Book a Tuscany or Amalfi Exclusive Private Resort for a Corporate Offsite?

- Target audience: B2B
- Why this topic: WebSearch on corporate-retreat villa providers turned up multiple operators
  already marketing Italy specifically for this: TuscanyNowAndMore's "Top 5 Villas in Italy for
  Team Building Retreats, Company Reunions & Corporate Conferences," Italy Prestige's dedicated
  "Company Events & Retreats in Italy" page, and The Thinking Traveller's "luxury corporate
  retreats" collection built around villas in Italy, Greece and Corsica — confirming real demand
  for exactly this framing in Italy. Despite that, Italy's own FAQ list in `../src/countries.py`
  has zero B2B content, while three other countries already have one each: Switzerland ("Can a
  company book one of your exclusive private resorts for a leadership team offsite"), Austria
  ("Can a leadership team split a winter offsite... between skiing and an actual work day"), and
  Germany ("...reliable WiFi for calls back to the office"). Italy — the single most-requested
  B2C destination, per its own intro — is a natural, high-visibility country to extend this
  established pattern to next, using the same "privacy, no shared hotel lobby, one all-inclusive
  price" structure already approved for the other three, not a copy-paste of any one of them.
- Suggested page type: new FAQ entry on the existing Italy page (B2B angle, echoing the
  all-inclusive-price/no-shared-lobby structure already live for Switzerland/Austria/Germany, but
  grounded in Italy's own regions rather than reused wording)
- Status: **published** — checker-approved 2026-12-30, see
  `drafts/pages/italy-leadership-offsite-faq.md` and the `[PUBLISHED TO PRODUCTION]` commit on
  `main` from today. **Correction (2026-12-31):** that commit (`952945a`) never actually reached
  `origin/main` either — same issue as the 2026-12-29 Italy dietary FAQ above: it landed only on
  `claude/inspiring-wozniak-mfm6dh`. See the 2026-12-31 report for the root cause and what's
  needed to actually publish both.

## Greece: How Many Couples Actually Fit, and What's the Shortest Trip Worth Booking?

- Target audience: B2C
- Why this topic: this generalizes the same gap identified for Croatia on 2026-12-28 (James
  Villas' "villas for large groups," Simpson Travel's large-villa pages, Isle Blue's minimum-stay
  FAQ — group size and minimum trip length recur constantly as organizer questions) to Greece,
  where the gap is only *partly* filled: Crete has one FAQ ("Is a Crete exclusive private resort
  worth it for just two couples?") that answers the small-group half for one region only, and
  nothing in Greece's FAQ list addresses the Cyclades, Peloponnese or Corfu, or the shortest-trip
  question at all. Greece's own regions already span the same range as Croatia's — Crete alone
  runs from "an intimate home for two couples up to space for a full group" per the existing
  Crete FAQ — making a general, Croatia-style "tell us your numbers and dates, we match the
  resort" FAQ a natural fit across all four Greek regions, not a duplicate of the Crete-specific
  entry already there.
- Suggested page type: new FAQ entry on the existing Greece page (group-size/trip-length matching
  angle, generalized across Crete, the Cyclades, the Peloponnese and Corfu — framed as "tell us
  your numbers and dates," no invented bedroom count or minimum-night figure)
- Status: **drafted — checker-approved, blocked from publishing to `main`** (2026-12-31). The
  edit to `src/countries.py`'s Greece `faq` list is written, `npm run build` passed clean (both
  as writer and independently as checker), and the checker approved it against all five
  `context/rules.md` sections — see `drafts/pages/greece-group-size-trip-length-faq.md`. It is
  **not** committed with a `[PUBLISHED TO PRODUCTION]` message and has **not** gone live: this
  run's session is scoped to push only to `claude/inspiring-wozniak-mfm6dh`, not `main` (per
  `get_session`'s `outcomes.git_repository.git_info.branches`), so a direct push to `main` isn't
  possible from here without a human either merging that branch or re-scoping the session. See
  today's report (`reports/pulse-2026-12-31.md`) for the full explanation — this also means the
  2026-12-29 and 2026-12-30 entries below never actually reached `main` either; see the
  correction notes added to each.
