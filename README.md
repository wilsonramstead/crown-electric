# Crown Electric — demo site

Single-page demo built by Wilson Innovations for **Crown Electric**, an electrical company in
Bartow, Florida (Polk County). Unsolicited demo — the business has no website.

- **Live:** https://wilsoninnovations.net/crown-electric/
- **Wave:** 73 (lead index 10)
- **Built:** 2026-08-22
- **Tier:** 1 — Clean Slate
- **Status:** demo (`<meta name="robots" content="noindex">` in place; remove when it goes live)

## Business facts used

Every fact on the page comes from the wave-73 manifest entry, which was sourced from the
business's Google Business Profile. Nothing was invented.

| Field | Value |
| --- | --- |
| Business | Crown Electric |
| Category | Electrician |
| Phone | (863) 533-8171 (landline; used in all display text, `tel:` links and JSON-LD) |
| Address | 2325 FL-60 E, Bartow, FL 33830 |
| Rating | 4.7 from 30 Google reviews (shown with a partial-fill star row — never five solid stars) |
| Hours | Mon–Fri 7:30 AM – 4:30 PM; Sat & Sun closed (softened: "the hours listed on Google — worth confirming on the phone") |
| Owner | Jared (stated factually once, in the crew section; no owner-personality section) |
| Website | none |

### People named on the page
All six names come out of the reviews and are presented only as far as the reviews evidence them:

- **Joel** — estimates ("Joel came out to give us an estimate")
- **Jeremy** — estimates ("Jeremy's visit to the house for the estimate", "Jeremy gave us a fair price")
- **Tim** — electrician ("electrician Tim called me later that day"; "completion of the job by Tim")
- **Tyler** — on the job ("Tyler was awesome. He was patient, polite, and very knowledgeable")
- **Cameron** and **Andy** — on the job (the 50-amp breaker / pull disconnect pool job)

An apprentice is referenced because a review does ("Tim and his apprentice"). The person who
answers the phone is referenced the same way.

### Reviews
Five Google reviews are reproduced **verbatim**, attributed first name + last initial, with no
dates. One reviewer's Google name is a joint account with no surname ("Patty and Willie") and is
left as written. The 4.7 / 30 aggregate is shown as a plain stat card, never styled as a quote.

## Positioning

Deliberately kept distinct from the other Polk County electrician demo (voltage-electrical, wave 71),
which owns the solo EV/spa-circuit lane. Crown is presented as the **established Bartow firm**:
estimators plus multiple electricians, a shop on Highway 60, a landline, and two-man crews.

Centerpieces, both taken straight from reviews:
1. Wiring repair in a **100 year old house**, with the wall damage estimated honestly up front.
2. A **50-amp breaker to a pull disconnect for a pool pump heater** — Polk County pool work.

## Design

- Fonts: **Kreon** (display) + **Inter** (body) — a new pairing for the portfolio.
- Palette: warm ivory `#FBF7EF` / crown maroon `#6E1B2E` / brass `#B58A3C`, with a minimal
  crown motif in the brand mark, section eyebrows, favicon and footer.
- Reviews grid: 2 columns on desktop, 1 column on mobile (Wilson doctrine).
- No fixed bottom mobile call bar — the header call CTA is the persistent contact affordance.
- Scroll reveals are JS-gated and the page renders correctly with JavaScript disabled.
- Self-contained single `index.html`; no build step.

## Images

Stock (Unsplash CDN, hotlinked). The business has no usable own photos. All IDs were checked
against every `websites/*/index.html`, `websites/*/README.md` and `templates/*/index.html` in the
repo immediately before download **and** again immediately before commit — zero overlap. Each was
opened and looked at to confirm it matches its alt text.

| ID | Used for |
| --- | --- |
| `photo-1779314687645-5e8c27247539` | Hero + og:image — open-plan kitchen/dining/living with pendant and recessed lighting |
| `photo-1785904276567-1ce3d9971452` | Century-old houses — old exposed wiring on timber beams and stone |
| `photo-1782380127510-c7d318649c96` | Pool circuits — backyard pool with timber deck and planting |
| `photo-1711375201123-61eddb7804d7` | Large-or-small band — worker on boards in a roof space with a flashlight |
| `photo-1780884864618-30e561429ef1` | Gallery — vaulted ceiling with beams and a hanging pendant |
| `photo-1767514536575-82aaf8b0afc4` | Gallery — outlet back-box pulled from a plastered wall |
| `photo-1625481302062-7a77e4000649` | Gallery — insulated crimp terminals and wire connectors |

## Open items for the call

- **License number — verify before the site goes live.** Florida requires the electrical
  contractor's license number in advertising. No license number was available from the GBP data,
  so **no license number and no "licensed / insured / bonded" language appears anywhere on this
  page**. Ask Jared for the EC number on the call and add it as a footer line before launch.
- Confirm the current crew roster and job titles (the names above are only what customers wrote).
- Confirm the service area — the page says Bartow and Polk County only, because that is all the
  GBP data supports.
- Confirm hours; the page presents Google's hours with a "call to confirm" note.
- Ask whether they want their own photographs used in place of the stock imagery.

## Verified

- 390 px and 1440 px: zero horizontal overflow (`scrollWidth === clientWidth` at both).
- H1 renders as exactly 2 lines at 390 px and at 1440 px.
- Full hero stack (chip → headline → sub → CTA pair → meta row) sits above the fold at
  1440×900 and 1366×768.
- No interactive target under 44 px tall.
- JavaScript disabled: all 23 reveal blocks render visible, no overflow.
