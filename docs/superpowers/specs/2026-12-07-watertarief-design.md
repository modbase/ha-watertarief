# Watertarief Vlaanderen: design

Date: 2026-12-07. Status: draft for review.

## Intent

A Home Assistant custom integration that gives Flemish households the correct water price
without looking it up themselves. Today that means finding three components (drinking water,
bovengemeentelijke and gemeentelijke saneringsbijdrage) spread over images, PDFs and interactive
maps, adding them up, adding 6% VAT, and redoing it every January. The author did exactly this
for Oudenburg (8460) and wants to spare other users the work.

The user picks their municipality during setup; the integration knows which water company serves
it and exposes the prices as sensors that the Energy panel and automations can use.

It is published (Home Assistant Marketplace, which replaced HACS), unofficial, and modelled on the author's
`ha-energiebe` integration (`modbase/ha-energiebe`): same repo layout, config/options flow,
coordinator, tests and README style.

## Goals

- Correct integral water price per m³ incl. 6% VAT for every municipality served by
  De Watergroep, for the current tariff year.
- Yearly fixed charge (vastrecht) after the per-resident discount.
- Basic/comfort threshold in m³ for the household.
- Optional (switched on under Configure): a "current price" sensor that switches from basic to
  comfort once the household's consumption in the billing year passes the threshold, so Energy
  panel costs are right for heavy users.
- Adding another Flemish water company (Farys, Pidpa, Water-link, Aquaduin, ...) later means
  adding a data file and a source definition, not redesigning.
- New tariffs reach users through a normal integration update, prepared by a scheduled GitHub
  workflow and reviewed by a person.

## Non-goals (v1)

- Water companies other than De Watergroep (the data model supports them; the data is not added).
- Brussels (Vivaqua) and Wallonia (SWDE): different tariff structure.
- Social tariff, non-household customers, connections with more than one dwelling.
- More than one household per Home Assistant install.
- Bill forecasting or invoice reconciliation.

## Anti-goals

- Shipping a price nobody checked. Published sources disagree (for 2026 CallMePower lists
  3.13 EUR/m³ incl. VAT drinking water and about 1.42 bovengemeentelijke; the verified figures
  are 2.9251 excl. VAT and 1.7019). Every price change goes through a human-reviewed PR.
- Network calls at runtime. The integration works fully offline.
- Changing entity IDs or units between releases (breaks users' Energy statistics).

## Tariff rules (Flanders, as known on 2026-12-07)

All amounts below are excl. VAT; the integration adds 6% VAT.

- **Integral basic price per m³** = drinking water (per company) + bovengemeentelijke
  saneringsbijdrage (one figure for all of Flanders) + gemeentelijke saneringsbijdrage
  (per municipality).
- **Gemeentelijke** = 1.15 x bovengemeentelijke (the legal maximum) in all but 11 municipalities,
  which have their own lower figure. Source: VNR answer to parliamentary question nr. 14 (2026).
- **Comfort price** = 2 x basic price, for consumption above the threshold.
- **Threshold (basic volume)** = 30 m³ per dwelling + 30 m³ per domiciled resident, per year.
- **Vastrecht** per dwelling per year: 50 (drinking water) + 30 (gemeentelijke) + 20
  (bovengemeentelijke), minus 10 / 6 / 4 per domiciled resident.

Reference values for tests (Oudenburg 8460, 2026, 2 residents):

| Item | Excl. VAT | Incl. 6% VAT |
| --- | --- | --- |
| Drinking water | 2.9251 | |
| Bovengemeentelijke | 1.7019 | |
| Gemeentelijke | 1.9572 | |
| Basic price | 6.5842 | 6.9793 |
| Comfort price | 13.1684 | 13.9585 |
| Threshold | 90 m³ | |
| Vastrecht | 60.00 | 63.60 |

To verify during the build (do not guess; check the official De Watergroep folder
"Een nieuwe waterfactuur voor huishoudelijke klanten" and the VMM pages):

1. Whether the comfort factor 2 applies to all three components or only some.
2. Whether vastrecht floors at 0 when the resident discount exceeds it (5+ residents).
3. How the threshold is prorated when the billing period is not exactly one year, and which date
   decides the number of domiciled residents.
4. Whether any De Watergroep municipality is split between two water companies (part of the
   municipality served by another company).

## Approaches considered

**Getting the yearly tariffs to users**

1. **Table shipped with the integration (chosen).** One data file per company; every price has
   a `valid_from` date, so a December release with next year's prices switches by itself on
   1 January. No network, every price traceable to a commit and a source. Weakness: users who
   skip updates keep old prices; covered by a repair issue (below).
2. Shipped table plus a daily download of the newest data file from GitHub. Rejected: turns the
   repo into a data service with a path that can never change, adds runtime network calls for
   data that changes once a year, and a pushed typo reaches every install without a release step.
3. Scraping De Watergroep at runtime. Rejected: prices are images, PDFs and maps;
   `ha-energiebe` showed how often scraped pages break.

**Keeping the table up to date (scheduled GitHub workflow)**

- a. Watcher only: detect source changes, open an issue, update the data by hand.
- **b. Watcher plus proposal (chosen):** when a source is readable (PDF text, HTML table), parse
  it and open a PR with the updated data file and its sources; otherwise open an issue as in a.
- c. Fully automatic merge and release. Rejected: unchecked prices reach every user.

**Comfort tariff:** prices-only sensors by default (A), with the switching current-price sensor
as an opt-in option under Configure (B). Most households stay below the threshold; those above
it are the ones willing to configure a meter sensor.

## Naming

- Display name **Watertarief Vlaanderen**; repo `modbase/ha-watertarief`; domain
  `watertarief`.
- Dutch name because users search for "watertarief"; "Vlaanderen" because the rules are Flemish;
  no company name so other companies fit. README and code in English, like `ha-energiebe`.

## User-facing behaviour

### Setup (config flow)

1. **Municipality**: a searchable list of current Flemish municipalities (after the 2025
   mergers), labelled with name and postal code(s), e.g. "Oudenburg (8460)". Only municipalities
   with a supported company are listed. If a municipality is served by more than one company
   (rule 4 above), a second step asks which one.
2. **Number of domiciled residents** (integer, 0 or more).

One household per Home Assistant install: the manifest sets `single_config_entry`, so a second
setup is refused. The entry title is the municipality name. A second property (holiday home,
rental) is a non-goal; allowing it later would change entity IDs, so it stays out.

### Options (Configure)

- Number of residents (editable).
- **Track comfort tariff** (off by default). When on:
  - water meter sensor (a `total_increasing` sensor in m³ or L, e.g. HomeWizard's
    `sensor.water_meter_water` or a template total),
  - start of the billing year (day and month; default 1 January).

### Entities

One device named "Watertarief". Entities use `has_entity_name`, so with that device name they
get the IDs below. Unique IDs are built from the config entry ID and a fixed key, so later
releases never change them. Prices incl. VAT.

| Entity | Key | Unit | Default |
| --- | --- | --- | --- |
| `sensor.watertarief_basic_price` | `basic_price` | EUR/m³ | on |
| `sensor.watertarief_comfort_price` | `comfort_price` | EUR/m³ | on |
| `sensor.watertarief_basic_volume` | `basic_volume` | m³ | on |
| `sensor.watertarief_fixed_charge` | `fixed_charge` | EUR (per year) | on |
| `sensor.watertarief_current_price` | `current_price` | EUR/m³ | only with comfort tracking |
| `sensor.watertarief_remaining_basic_volume` | `remaining_basic_volume` | m³ | only with comfort tracking |

Price sensor attributes: the components excl. VAT (drinking water, bovengemeentelijke,
gemeentelijke), VAT rate, water company, municipality, tariff year in use, `valid_from`, and a
source note per component. Fixed charge attributes: the three parts and the discount applied.

The Energy panel's water source can point at `basic_price` (default setup) or `current_price`
(comfort tracking). The Energy panel prices consumption at the price valid at that moment, so a
switch to comfort mid-year is recorded correctly from then on.

### Comfort tracking

- Consumption in the billing year = sum of positive increments of the meter sensor since the
  billing year started (same way `utility_meter` handles meter resets); stored so it survives
  restarts. On the billing year start date it resets to 0.
- Current price = basic price while that consumption is below the threshold, comfort price after.
- When the meter sensor is unavailable, the current price keeps its last value.
- Proration of the threshold for a non-yearly billing period follows what rule 3 turns out to be.
- A billing year that crosses 1 January (decision made during review, revisit if rule 3 says
  otherwise): consumption carries on across 1 January and resets only on the billing year start.
  The price at any moment comes from the tariff valid at that moment; the threshold uses the
  configured residents and the 30 + 30 rule, which do not depend on the tariff year.

### Stale tariffs

When the data has no entry valid for the current calendar year, the sensors keep the newest known
prices, the `tariff year in use` attribute shows that year, and the integration raises a Home
Assistant repair issue: "Water tariffs for `<year>` are missing; update the integration."

## Data model

Data ships in `custom_components/watertarief/data/`:

- `flanders.json`: per `valid_from`, the bovengemeentelijke price and vastrecht part, the
  gemeentelijke rule (factor 1.15 and the vastrecht part), and the per-resident discounts that
  are set at Flemish level. Each value has a `source` (URL or document name) and `checked` date.
- `municipalities.json`: current Flemish municipalities with NIS code, name, postal codes and the
  serving company (or companies).
- `gemeentelijke_exceptions.json`: per `valid_from`, the municipalities (by NIS code) whose
  gemeentelijke saneringsbijdrage differs from the maximum, with their value and source.
- `companies/de_watergroep.json`: per `valid_from`, drinking-water price per m³, vastrecht part
  and per-resident discount, with source.

Adding a company = a new `companies/<id>.json`, entries in `municipalities.json`, and a source
definition for the watcher. A JSON schema validated by the test suite guards every file.

Exact file split and field names are left to the builder, as long as each price carries
`valid_from`, `source` and `checked`.

## Tariff watcher (GitHub Actions)

- Schedule: weekly all year, daily from 1 November to 31 January.
- A source list (URL, type, parser) per company and for Flemish-level data. First sources to
  confirm: De Watergroep's tariff page and PDFs, the VMM page for the bovengemeentelijke
  saneringsbijdrage, and whether VMM publishes all companies' tariffs in one place (that would be
  the best single source once more companies are added).
- Per run: download each source, normalise to text, compare with the stored snapshot.
  - Changed and parseable: open a PR on branch `tariff-update/<source>` with the updated data
    file(s), the new snapshot and a summary table (old vs new, links). PRs opened with the
    default `GITHUB_TOKEN` do not trigger other workflows, so the watcher job runs the test
    suite itself before opening the PR and puts the result in the PR body; no extra token or
    secret is needed (decision made during review). Closing and reopening the PR runs the
    normal CI if wanted.
  - Changed but not parseable (image, map, layout change): open an issue with the links and a
    text diff.
  - At most one open PR or issue per source; later runs update it.
- On 1 November each year the workflow also opens a checklist issue for the things it cannot
  watch reliably (the 11 gemeentelijke exceptions, municipality mergers).
- Merging does not release. A release is a manual step (version bump in `manifest.json`, tag,
  GitHub release), ideally in December so the new prices are in place on 1 January.

## Constraints

- Home Assistant custom integration, installable as a custom repository the same way as
  `ha-energiebe` (Marketplace badge, `hacs.json`, GitHub releases), same Python and HA version
  floor. Getting listed in the Marketplace by default (beyond adding it as a custom repository) is out of scope for v1 (decision made during review).
- No runtime network access, no external Python dependencies in the integration.
- Unofficial; README carries the same disclaimer style as `ha-energiebe` (not affiliated with
  De Watergroep, VMM or VNR; check your invoice).
- Work happens on feature branches; `main` only via PRs.

## Testing

- Unit tests for the tariff maths with the Oudenburg 2026 reference values above.
- Data tests: schema validation, every De Watergroep municipality resolves to a price for the
  current year, `valid_from` ordering, no gaps.
- Tariff maths, data, comfort logic and options logic live in modules that do not import Home
  Assistant and are tested with plain `unittest`, as in `ha-energiebe` (fast, no install).
- The Home Assistant side (setup and options flows, the contract entity IDs, comfort tracking
  with restore and the meter listener, the midnight and 1 January recompute, repair issues) is
  tested with `pytest-homeassistant-custom-component` (decision made after review; `ha-energiebe`
  has no such tests, but this integration has more Home Assistant code). CI runs both; the tariff
  watcher runs only the fast tests, since its PRs only change data.
- Comfort tracking: meter increments, meter reset, restart restore, billing year rollover.
- Watcher parsers tested against saved copies of the source documents.

## Left to the builder

- File and module layout inside the integration, field names, schema tooling.
- Parser libraries for the watcher (PDF/HTML), snapshot storage, PR/issue actions used.
- Display precision of the sensors and translations (English and Dutch).
- The answers to the four "to verify" rules above, documented with their source.
