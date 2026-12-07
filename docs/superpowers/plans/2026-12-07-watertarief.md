# Watertarief Vlaanderen Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A Home Assistant custom integration that exposes De Watergroep's integral water price, comfort price, basic volume and fixed charge for the user's municipality, with an opt-in comfort-tracking price, plus a GitHub workflow that proposes tariff updates.

**Architecture:** Pure-Python modules (`tariffs.py`, `data.py`, `comfort.py`, `options.py`) hold all logic and are tested without Home Assistant, the same way `ha-energiebe` does it. HA glue (`__init__.py`, `config_flow.py`, `sensor.py`) wires them to entities, options and repair issues and is tested with `pytest-homeassistant-custom-component`. Tariff data ships as JSON in the integration; a separate `tools/` watcher, run by GitHub Actions, proposes data changes as PRs or issues.

**Tech Stack:** Python 3.13 on Home Assistant 2026.3+; stdlib only inside the integration (`json`, `decimal`, `dataclasses`, `datetime`); `unittest` for the pure modules, `pytest-homeassistant-custom-component` (pinned in `requirements_test.txt`) for the HA glue; `pypdf` only in `tools/` (watcher), never in `manifest.json` `requirements`.

**Spec:** `docs/superpowers/specs/2026-12-07-watertarief-design.md`

## Global Constraints

- Domain `watertarief`; display name `Watertarief Vlaanderen`; repo `modbase/ha-watertarief`; device name `Watertarief`.
- Entity IDs (contract, never change): `sensor.watertarief_basic_price`, `sensor.watertarief_comfort_price`, `sensor.watertarief_basic_volume`, `sensor.watertarief_fixed_charge`, `sensor.watertarief_current_price`, `sensor.watertarief_remaining_basic_volume`. Unique ID = `f"{entry.entry_id}_{key}"` with the key column of the spec's entity table.
- `manifest.json`: `"single_config_entry": true`, `"config_flow": true`, `"integration_type": "service"`, `"iot_class": "calculated"`, `"requirements": []`, `"codeowners": ["@modbase"]`.
- No runtime network access.
- All money in `decimal.Decimal`; VAT `Decimal("0.06")`; prices exposed incl. VAT.
- Two test suites:
  - `tests/` (pure): `python3 -m unittest discover -s tests -v`, no pip, Python 3.11 or newer, Home Assistant not installed.
  - `tests_ha/` (HA glue): `pytest` with `pytest-homeassistant-custom-component`, Python 3.13. Locally: `uv venv -p 3.13 .venv && uv pip install -p .venv -r requirements_test.txt && .venv/bin/pytest`.
  - Nothing in `tests/` imports `homeassistant`; so `tariffs.py`, `data.py`, `comfort.py` and `options.py` must not import `homeassistant` and must not import each other's HA-dependent modules. Load them through `tests/loader.py` (copy of `ha-energiebe/tests/loader.py` with `PACKAGE = "watertarief_under_test"` and `ROOT` pointing at `custom_components/watertarief`).
- README and code in English; translations `en.json` and `nl.json`.
- No em dashes or en dashes in any text (code comments, docs, commit messages, UI strings).
- Commit messages: conventional (`feat:`, `fix:`, `docs:`, `chore:`, `test:`), no `Co-Authored-By` trailer.
- Work on branch `feat/integration` (created from `docs/design` once the plan is approved); `main` only via PR.

**Deviation from the spec (planner's call):** the spec says comfort tracking handles meter resets "the same way `utility_meter` does". `utility_meter` counts the full new value after a drop, which would add the whole meter total when the HomeWizard meter briefly reports 0 (this happened on the author's HA on 2026-12-02 and 2026-12-07). Here a reading of 0, unavailable, or lower than the last good reading is ignored and the next higher reading counts only its delta from the last good reading. Task 1 updates the spec.

## Review Focus

1. Water meter briefly reports `0` or `unavailable` and then its real total: no consumption is added (tests in Task 4 and Task 6, `test_zero_reading_ignored`).
2. Water meter in litres instead of m³: consumption is converted, the threshold is still compared in m³ (tests in Task 5, `options.meter_factor`, and Task 6, `test_litre_meter`).
3. Billing year start 29 February or 31 in a 30-day month: the start date clamps to the month's last day instead of crashing (test in Task 4).
4. Residents 0 or 10: threshold 30 / 330 m³; fixed charge follows the verified floor rule and is never negative (test in Task 2).
5. A data update removes or renames the configured municipality (merger): the entry still loads, sensors go unavailable and a repair issue names the municipality (tests in Task 3, `TariffData.tariff_for` raises `LookupError`, and Task 6, `test_municipality_unknown_issue`).

---

### Task 1: Verify the tariff rules and collect the sources

Research only, no code. Everything later depends on these answers.

**Files:**
- Create: `docs/tariff-rules.md`
- Modify: `docs/superpowers/specs/2026-12-07-watertarief-design.md` (comfort-tracking reset rule, per the deviation above; the four "to verify" items get their answers and a link to `docs/tariff-rules.md`)

**Interfaces:**
- Produces: `docs/tariff-rules.md` with these sections, each answer with source URL or document name and the date checked:
  - `## Comfort factor`: which of drinking water, bovengemeentelijke and gemeentelijke are doubled above the threshold.
  - `## Fixed charge floor`: what happens when residents x discount exceeds the fixed charge.
  - `## Threshold proration`: how the threshold is scaled for a billing period that is not one year, and which date fixes the resident count.
  - `## Split municipalities`: De Watergroep municipalities (NIS code, name) partly served by another company, or "none".
  - `## Values`: 2026 and, if published, 2027 values excl. VAT for drinking water per m³, bovengemeentelijke per m³, the gemeentelijke maximum factor, the three fixed-charge parts and three per-resident discounts.
  - `## Gemeentelijke exceptions`: the 11 municipalities (NIS code, name, value per m³) for 2026, and 2027 if known.
  - `## Municipalities`: the source used for the list of De Watergroep municipalities (NIS code, name, postal codes) after the 2025 mergers.
  - `## Watch sources`: per source: id, URL, kind (`html` or `pdf`), what it contains, parseable yes/no and why.

- [ ] **Step 1:** Read De Watergroep's folder "Een nieuwe waterfactuur voor huishoudelijke klanten" (`https://www.dewatergroep.be/-/media/de-watergroep/drinkwater/tarieven-en-facturatie/folder-een-nieuwe-waterfactuur-voor-huishoudelijke-klantenpdf.pdf`), De Watergroep's tariff pages, the vlaanderen.be page "Jaarlijkse verbruiksfactuur voor water (particulieren)" and VMM's waterfactuur pages. Answer the four rules. Where sources disagree, prefer De Watergroep and VMM over third-party sites and note the disagreement.
- [ ] **Step 2:** Check the reference values: 2026 drinking water 2.9251, bovengemeentelijke 1.7019, Oudenburg gemeentelijke 1.9572 (= 1.15 x 1.7019, rounded to 4 decimals), fixed-charge parts 50/30/20, discounts 10/6/4. Record any difference prominently at the top of the file.
- [ ] **Step 3:** Find the 11 gemeentelijke exceptions (VNR answer to parliamentary question nr. 14, 2026) and the municipality list source. Find 2027 values if De Watergroep or VMM has published them.
- [ ] **Step 4:** List the watch sources and judge whether each is parseable as text.
- [ ] **Step 5:** Commit `docs: verified tariff rules and sources`. Stop and report to the human partner if any rule could not be answered from an official source: later tasks need the answers.

---

### Task 2: Scaffold and tariff maths

**Files:**
- Create: `custom_components/watertarief/__init__.py` (empty module docstring for now), `custom_components/watertarief/manifest.json`, `custom_components/watertarief/const.py`, `custom_components/watertarief/tariffs.py`, `hacs.json`, `LICENSE`, `.gitignore`, `.github/workflows/validate.yml`, `tests/loader.py`
- Test: `tests/test_tariffs.py`

**Interfaces:**
- Produces in `tariffs.py`:
  - `VAT: Decimal = Decimal("0.06")`, `BASE_VOLUME_PER_DWELLING = 30`, `BASE_VOLUME_PER_RESIDENT = 30`
  - `@dataclass(frozen=True) class Components: drinking_water: Decimal; bovengemeentelijke: Decimal; gemeentelijke: Decimal` (per m³, excl. VAT)
  - `@dataclass(frozen=True) class FixedParts: drinking_water: Decimal; gemeentelijke: Decimal; bovengemeentelijke: Decimal; discount_drinking_water: Decimal; discount_gemeentelijke: Decimal; discount_bovengemeentelijke: Decimal` (per year, excl. VAT)
  - `def with_vat(amount: Decimal) -> Decimal`
  - `def basic_price(c: Components) -> Decimal` (incl. VAT, not rounded)
  - `def comfort_price(c: Components) -> Decimal` (incl. VAT; doubles exactly the components Task 1 says are doubled)
  - `def basic_volume(residents: int) -> int` (one dwelling)
  - `def fixed_charge(parts: FixedParts, residents: int) -> Decimal` (incl. VAT; floor per Task 1 `## Fixed charge floor`)
  - `def fixed_charge_breakdown(parts: FixedParts, residents: int) -> dict[str, Decimal]` with keys `drinking_water`, `gemeentelijke`, `bovengemeentelijke`, `discount` (excl. VAT, for attributes)
- Produces in `const.py`: `DOMAIN = "watertarief"`, `NAME = "Watertarief Vlaanderen"`, `DEVICE_NAME = "Watertarief"`, option keys `CONF_MUNICIPALITY = "municipality"`, `CONF_COMPANY = "company"`, `CONF_RESIDENTS = "residents"`, `CONF_TRACK_COMFORT = "track_comfort"`, `CONF_METER_ENTITY = "meter_entity"`, `CONF_BILLING_MONTH = "billing_month"`, `CONF_BILLING_DAY = "billing_day"`. `const.py` imports nothing from `homeassistant`.

- [ ] **Step 1: Write the failing tests** in `tests/test_tariffs.py` (Oudenburg 2026, 2 residents; adjust only if Task 1 recorded different official values):

```python
C = tariffs.Components(Decimal("2.9251"), Decimal("1.7019"), Decimal("1.9572"))
P = tariffs.FixedParts(Decimal(50), Decimal(30), Decimal(20), Decimal(10), Decimal(6), Decimal(4))

def test_basic_price_incl_vat(self):
    self.assertEqual(round(tariffs.basic_price(C), 4), Decimal("6.9793"))
def test_comfort_price_is_double(self):  # per Task 1 comfort factor
    self.assertEqual(round(tariffs.comfort_price(C), 4), Decimal("13.9585"))
def test_basic_volume(self):
    self.assertEqual(tariffs.basic_volume(2), 90)
    self.assertEqual(tariffs.basic_volume(0), 30)
    self.assertEqual(tariffs.basic_volume(10), 330)
def test_fixed_charge_two_residents(self):
    self.assertEqual(tariffs.fixed_charge(P, 2), Decimal("63.60"))
def test_fixed_charge_never_negative(self):
    self.assertGreaterEqual(tariffs.fixed_charge(P, 10), Decimal(0))  # plus the exact value Task 1's floor rule gives
def test_breakdown(self):
    self.assertEqual(tariffs.fixed_charge_breakdown(P, 2)["discount"], Decimal(40))
```

- [ ] **Step 2:** Run `python3 -m unittest discover -s tests -v`. Expected: FAIL (module missing).
- [ ] **Step 3:** Create the scaffold files and implement `tariffs.py` and `const.py`. `manifest.json` per Global Constraints plus `"name": "Watertarief Vlaanderen"`, `"documentation"`/`"issue_tracker"` on `https://github.com/modbase/ha-watertarief`, `"version": "0.1.0"`. `hacs.json`: `{"name": "Watertarief Vlaanderen", "country": "BE", "homeassistant": "2026.3.0"}`. `LICENSE`: MIT, `Copyright (c) 2026 modbase`. `.gitignore`: copy `ha-energiebe/.gitignore`. `validate.yml`: copy `ha-energiebe/.github/workflows/validate.yml` and add a `tests` job (`actions/setup-python@v5` with `python-version: "3.13"`, then `python3 -m unittest discover -s tests -v`).
- [ ] **Step 4:** Run the tests. Expected: all PASS.
- [ ] **Step 5:** Commit `feat: tariff maths and project scaffold`.

---

### Task 3: Tariff data files and loader

**Files:**
- Create: `custom_components/watertarief/data.py`, `custom_components/watertarief/data/flanders.json`, `custom_components/watertarief/data/municipalities.json`, `custom_components/watertarief/data/gemeentelijke_exceptions.json`, `custom_components/watertarief/data/companies/de_watergroep.json`
- Test: `tests/test_data.py`, `tests/fixtures/data_minimal/` (a tiny hand-made data set with the same file layout: three municipalities, one with a gemeentelijke exception, one served by two companies `de_watergroep` and `test_company`; entries for 2026 and 2027; Task 6's HA tests reuse it)

**Interfaces:**
- Consumes: `tariffs.Components`, `tariffs.FixedParts`.
- Produces in `data.py`:
  - `@dataclass(frozen=True) class Municipality: nis: str; name: str; postal_codes: tuple[str, ...]; companies: tuple[str, ...]` with `label` property `f"{name} ({', '.join(postal_codes)})"`
  - `@dataclass(frozen=True) class Tariff: components: Components; fixed: FixedParts; valid_from: dict[str, date]; sources: dict[str, str]` (keys `drinking_water`, `bovengemeentelijke`, `gemeentelijke`) with `year` property = `min(valid_from.values()).year`
  - `class TariffData` with `municipalities() -> list[Municipality]` (sorted by name), `municipality(nis: str) -> Municipality` (raises `LookupError`), `tariff_for(nis: str, company: str, on: date) -> Tariff` (per component the newest entry with `valid_from <= on`; raises `LookupError` for an unknown municipality, a company not serving it, or no entry valid on that date), `newest_year() -> int`
  - `def validate(root: Path) -> list[str]` (human-readable problems; empty list = valid)
  - `def load_data(root: Path) -> TariffData` (raises `ValueError` with the joined problems when `validate` finds any; synchronous file I/O, the glue calls it in an executor)
  - `DATA_ROOT: Path` = the `data/` folder next to `data.py`
- File format: every dated entry has `valid_from` (ISO date), `source` and `checked` (ISO date). `gemeentelijke` for a municipality = its value in `gemeentelijke_exceptions.json` for that date, else `round(factor x bovengemeentelijke, 4)` with the factor from `flanders.json`. Rounding mode `ROUND_HALF_UP`. Field names beyond that are the implementer's choice.
- Stale rule: tariffs are stale on date `on` when `tariff_for(...).year < on.year`.

- [ ] **Step 1: Write the failing tests** against `tests/fixtures/data_minimal/` (two municipalities, one of them an exception, entries for 2026 and 2027):
  - `test_tariff_for_uses_newest_valid_entry`: on 2026-12-31 the 2026 values, on 2027-01-01 the 2027 values.
  - `test_gemeentelijke_defaults_to_factor`: the non-exception municipality gets `round(1.15 x bovengemeentelijke, 4)`.
  - `test_exception_overrides_factor`.
  - `test_unknown_municipality_raises_lookup_error` and `test_company_not_serving_raises_lookup_error`.
  - `test_before_first_entry_raises_lookup_error`.
  - `test_year_and_newest_year`: `tariff_for(..., date(2028, 1, 5)).year == 2027` and `newest_year() == 2027`.
  - `test_validate_reports_missing_source`, `test_validate_reports_unsorted_valid_from`, `test_load_data_raises_on_invalid`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `data.py` and the fixture data.
- [ ] **Step 4:** Fill the real data files from `docs/tariff-rules.md` (all De Watergroep municipalities, the 11 exceptions, 2026 and 2027 if known). Add to `tests/test_data.py`:
  - `test_real_data_is_valid`: `validate(DATA_ROOT) == []`.
  - `test_every_municipality_resolves_this_year`: every municipality served by `de_watergroep` resolves for `date(2026, 12, 7)`.
  - `test_oudenburg_2026`: Oudenburg (NIS `35029`, confirm in Task 1) on 2026-06-01 gives components 2.9251 / 1.7019 / 1.9572.
- [ ] **Step 5:** Run the tests. Expected: all PASS.
- [ ] **Step 6:** Commit `feat: tariff data for De Watergroep and data loader`.

---

### Task 4: Comfort tracking logic

**Files:**
- Create: `custom_components/watertarief/comfort.py`
- Test: `tests/test_comfort.py`

**Interfaces:**
- Produces in `comfort.py`:
  - `def billing_year_start(on: date, month: int, day: int) -> date`: the most recent start date `<= on`; `day` clamps to the month's last day.
  - `@dataclass class ComfortState: billing_start: date; consumed_m3: Decimal; last_reading_m3: Decimal | None`
  - `def new_state(on: date, month: int, day: int) -> ComfortState`
  - `def update(state: ComfortState, reading_m3: Decimal | None, on: date, month: int, day: int) -> ComfortState`: first rolls over (consumption to 0, last reading kept) when `billing_year_start(on, ...)` is after `state.billing_start`; then ignores `None`, `<= 0` and readings lower than `last_reading_m3`; otherwise adds `reading - last_reading_m3` (or nothing for the first reading) and stores the reading.
  - `def threshold_m3(residents: int, state: ComfortState) -> Decimal`: `basic_volume(residents)` adjusted per Task 1 `## Threshold proration` (if no proration applies within a billing year, it is just `basic_volume`).
  - `def current_price(consumed_m3: Decimal, threshold: Decimal, basic: Decimal, comfort: Decimal) -> Decimal`: `basic` while `consumed_m3 < threshold`, else `comfort`.
  - `def remaining_m3(consumed_m3: Decimal, threshold: Decimal) -> Decimal`: never below 0.
  - `def to_dict(state) -> dict[str, str | None]` and `def from_dict(data: dict) -> ComfortState` (dates ISO, decimals as strings).

- [ ] **Step 1: Write the failing tests:**
  - `test_billing_year_start_default_jan_1`: `billing_year_start(date(2026, 12, 7), 1, 1) == date(2026, 1, 1)`.
  - `test_billing_year_start_previous_year`: `billing_year_start(date(2026, 3, 1), 7, 1) == date(2025, 7, 1)`.
  - `test_billing_day_clamps`: `billing_year_start(date(2027, 3, 1), 2, 29) == date(2027, 2, 28)`; `(date(2026, 5, 1), 4, 31) == date(2026, 4, 30)`.
  - `test_increments_add_up`: readings 100, 100.5, 101.25 add 1.25.
  - `test_zero_and_none_are_ignored`: readings 100, 0, None, 100.3 add 0.3 (Review Focus 1).
  - `test_lower_reading_is_ignored`: readings 100, 99, 100.2 add 0.2.
  - `test_rollover_resets_consumption`: consumption 50 on 2026-12-31, reading on 2027-01-01 with start 1/1 leaves `consumed_m3 == 0` plus that day's delta.
  - `test_rollover_while_off`: state from 2025 updated on 2026-03-01 rolls over once.
  - `test_current_price_switches_at_threshold`: 89.9 of 90 gives basic, 90 gives comfort.
  - `test_remaining_never_negative`.
  - `test_round_trip_dict`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `comfort.py` (`tariffs.basic_volume` imported relatively).
- [ ] **Step 4:** Run the tests. Expected: all PASS.
- [ ] **Step 5:** Commit `feat: comfort tracking logic`.

---

### Task 5: Options logic

**Files:**
- Create: `custom_components/watertarief/options.py`
- Test: `tests/test_options.py`

**Interfaces:**
- Consumes: the `CONF_*` keys from `const.py`.
- Produces in `options.py`:
  - `DEFAULTS = {CONF_RESIDENTS: 1, CONF_TRACK_COMFORT: False, CONF_METER_ENTITY: None, CONF_BILLING_MONTH: 1, CONF_BILLING_DAY: 1}`
  - `def merge_options(stored: dict, submitted: dict) -> dict`: submitted wins, keys absent from the form keep their stored value, missing keys get `DEFAULTS` (same contract as `ha-energiebe` `options.merge_options`).
  - `def validate_options(opts: dict) -> dict[str, str]`: field to translation error key; `residents` must be 0 to 30 (`"invalid_residents"`); with `track_comfort` on, `meter_entity` is required (`"meter_required"`), month 1 to 12 and day 1 to 31 (`"invalid_billing_date"`).
  - `def meter_factor(unit: str | None) -> Decimal | None`: `"m³"` gives 1, `"L"` gives 0.001, anything else `None` (unsupported).

- [ ] **Step 1: Write the failing tests:** `test_submitted_values_win`, `test_absent_field_keeps_stored_value`, `test_defaults_fill_gaps`, `test_residents_out_of_range`, `test_meter_required_when_tracking`, `test_meter_not_required_when_not_tracking`, `test_invalid_billing_date`, `test_meter_factor_litres` (`meter_factor("L") == Decimal("0.001")`, Review Focus 2), `test_meter_factor_unknown_unit_is_none`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement `options.py`.
- [ ] **Step 4:** Run the tests. Expected: all PASS.
- [ ] **Step 5:** Commit `feat: options merging and validation`.

---

### Task 6: Home Assistant glue

**Files:**
- Modify: `custom_components/watertarief/__init__.py`
- Create: `custom_components/watertarief/config_flow.py`, `custom_components/watertarief/sensor.py`, `custom_components/watertarief/strings.json`, `custom_components/watertarief/translations/en.json`, `custom_components/watertarief/translations/nl.json`, `requirements_test.txt` (exact pin of the newest `pytest-homeassistant-custom-component` whose Home Assistant is 2026.3 or newer), `pyproject.toml` (`[tool.pytest.ini_options]` with `testpaths = ["tests_ha"]`, `asyncio_mode = "auto"`)
- Modify: `.github/workflows/validate.yml` (add job `tests-ha`: Python 3.13, `pip install -r requirements_test.txt`, `pytest`)
- Test: `tests_ha/conftest.py` (`pytest_plugins = "pytest_homeassistant_custom_component"`, autouse fixture using `enable_custom_integrations`, a fixture that patches `custom_components.watertarief.DATA_ROOT` to `tests/fixtures/data_minimal`), `tests_ha/test_config_flow.py`, `tests_ha/test_sensor.py`, `tests_ha/test_comfort_sensor.py`, `tests_ha/test_repairs.py`

**Interfaces:**
- Consumes: `data.load_data`, `data.DATA_ROOT`, `TariffData.municipalities/municipality/tariff_for/newest_year`, `tariffs.*`, `comfort.*`, `options.*`, `const.*`.
- Produces:
  - `__init__.py`: imports `DATA_ROOT` by name (tests patch it there); `async_setup_entry` loads `TariffData` once per HA run (`hass.async_add_executor_job(load_data, DATA_ROOT)`), stores it in `entry.runtime_data`, forwards to `sensor`, reloads on options update; `async_unload_entry`.
  - Config flow `user` step: `SelectSelector` of municipalities served by a supported company (value NIS, label `Municipality.label`, searchable dropdown) and `NumberSelector` residents 0 to 30 (box mode). If the municipality has more than one company, a `company` step asks which. Entry `data = {municipality, company}`, `options = {residents}`, title = municipality name. Abort `single_instance_allowed` comes from the manifest flag.
  - Options flow `init` step: residents, `track_comfort` boolean, `meter_entity` (`EntitySelector`, domain `sensor`, device class `water`), billing month and day (`NumberSelector`). Uses `merge_options` and `validate_options`; errors shown per field.
  - `sensor.py`: one `DeviceInfo(identifiers={(DOMAIN, entry.entry_id)}, name=DEVICE_NAME, entry_type=DeviceEntryType.SERVICE)`; `_attr_has_entity_name = True`; translation keys equal the entity keys so the names produce the contract entity IDs. Price sensors: unit `EUR/m³`, `suggested_display_precision = 4`, state class `measurement`. Basic volume: `m³`. Fixed charge: `EUR`, precision 2. Attributes per the spec (components excl. VAT, `vat_rate`, `company`, `municipality`, `tariff_year`, `valid_from`, sources; fixed charge breakdown).
  - Values recompute at setup and daily at 00:00:05 local time (`async_track_time_change`), so a 1 January switch needs no restart.
  - Comfort sensors exist only when `track_comfort` is on. `current_price` is a `RestoreSensor` that keeps `ComfortState` in its extra restore data (`to_dict`/`from_dict`), listens to the meter with `async_track_state_change_event`, converts with `meter_factor` of the meter's `unit_of_measurement`, and calls `comfort.update`. `remaining_basic_volume` reads the same state. When the meter's unit is unsupported, the comfort sensors are unavailable and a repair issue `unsupported_meter_unit` is raised.
  - Repair issues (`homeassistant.helpers.issue_registry.async_create_issue`, not fixable, severity warning): `tariffs_missing` with placeholder `year` when `tariff.year < today.year`; `municipality_unknown` with placeholder `municipality` when `tariff_for` raises `LookupError` (all sensors unavailable). Each is deleted again when the condition clears.
  - `strings.json` and `en.json` identical; `nl.json` Dutch. UI copy, for example the `tariffs_missing` title: "Water tariffs for {year} are missing" / "Watertarieven voor {year} ontbreken", description telling the user to update the integration.

- [ ] **Step 1: Write the failing tests** (use `freezer` for time, `async_fire_time_changed` for the midnight job, `mock_restore_cache_with_extra_data` for restore, `hass.states.async_set` for the meter; municipality NIS codes from the `data_minimal` fixture):
  - `test_config_flow.py`: `test_user_step_creates_entry` (title = municipality name, `data` has municipality and company, `options` has residents); `test_split_municipality_asks_company`; `test_second_setup_aborts` (`single_instance_allowed`); `test_options_meter_required_error` (error on `meter_entity` field); `test_options_saved_and_reloaded`.
  - `test_sensor.py`: `test_contract_entity_ids` (exactly the six IDs from Global Constraints exist with tracking on, and only the first four with it off); `test_values_two_residents` (with the fixture's 2026 values equal to Oudenburg 2026: basic 6.9793, comfort 13.9585, volume 90, fixed charge 63.6, using `pytest.approx` on the float state); `test_attributes` (components, `vat_rate`, `tariff_year` 2026); `test_new_year_switches_without_restart` (freeze 2026-12-31 23:59, then 2027-01-01 00:00:06 and fire time changed: state equals the 2027 fixture price).
  - `test_comfort_sensor.py`: `test_meter_increments_lower_remaining` (meter 100 then 100.5: remaining 89.5); `test_zero_reading_ignored` (100, 0, 100.3: remaining 89.7); `test_litre_meter` (unit `L`, 100000 then 100500: remaining 89.5); `test_switch_to_comfort` (consumption passes 90: current price equals comfort price); `test_state_restored_after_restart`; `test_unsupported_unit_issue` (unit `gal`: comfort sensors unavailable, issue `unsupported_meter_unit`).
  - `test_repairs.py`: `test_tariffs_missing_issue_raised_and_cleared` (freeze 2028-01-02: issue `tariffs_missing` with `year` 2028; freeze back to 2027: issue gone after the midnight job); `test_municipality_unknown_issue` (entry with an unknown NIS: entry loads, sensors unavailable, issue `municipality_unknown`).
- [ ] **Step 2:** Run `.venv/bin/pytest -v`. Expected: FAIL (integration does not set up).
- [ ] **Step 3:** Implement the files above.
- [ ] **Step 4:** Run `.venv/bin/pytest -v` and `python3 -m unittest discover -s tests -v`. Expected: all PASS.
- [ ] **Step 5:** Commit `feat: config flow, options and sensors`; push the branch and check that the `Validate` workflow's hassfest, HACS and tests jobs pass (`gh run list --branch feat/integration --limit 3`). Fix and re-push until green.

---

### Task 7: Tariff watcher

**Files:**
- Create: `tools/watch_tariffs.py`, `tools/sources.json`, `tools/parsers.py`, `tools/snapshots/.gitkeep`, `tools/requirements.txt` (`pypdf==5.*`), `.github/workflows/tariff-watch.yml`
- Test: `tests/test_watch.py`, `tests/fixtures/watch/` (saved copies of each parseable source as normalised text)

**Interfaces:**
- Consumes: `docs/tariff-rules.md` `## Watch sources`; `data.validate`.
- Produces:
  - `tools/sources.json`: list of `{"id", "url", "kind": "html" | "pdf", "parser": "<name>" | null, "target": "<data file it updates>"}`.
  - `tools/parsers.py`: `PARSERS: dict[str, Callable[[str], dict[str, Decimal]]]`, one per parseable source; each takes normalised text and returns the values it found, raising `ValueError` when the layout is not recognised.
  - `tools/watch_tariffs.py`: `def normalise(kind: str, body: bytes) -> str` (HTML: strip tags/scripts, collapse whitespace; PDF: `pypdf` text, imported inside the function); `def has_changed(source_id: str, text: str, snapshot_dir: Path) -> bool`; `def propose(source: dict, text: str, data_root: Path) -> dict[str, Any] | None` (updated JSON content for the target file, or `None` when there is no parser or it raises); `def issue_title(source_id: str) -> str` and `def branch_name(source_id: str) -> str` (`tariff-update/<id>`); `main()` that for each changed source writes the snapshot, then either writes the proposal, runs `python3 -m unittest discover -s tests`, and opens or updates the PR on `branch_name` with an old/new table, links and the test result (only the pure `tests/` suite: the PR changes data only, and installing Home Assistant in the watcher job is not worth it), or opens or updates an issue titled `issue_title`. GitHub operations via the `gh` CLI with `GH_TOKEN: ${{ github.token }}`.
  - `tariff-watch.yml`: `on.schedule` crons `"17 6 * * 1"` (weekly), `"17 6 * 11,12,1 *"` (daily November to January), `"7 7 1 11 *"` (yearly checklist); `workflow_dispatch`. Permissions `contents: write`, `pull-requests: write`, `issues: write`. The yearly cron opens the checklist issue "Yearly check: gemeentelijke exceptions and municipality mergers for `<next year>`" instead of watching.

- [ ] **Step 1: Write the failing tests** (stdlib only; `pypdf` is not needed because fixtures are already text): `test_normalise_html_strips_tags`, `test_has_changed_first_run_true`, `test_has_changed_same_text_false`, `test_has_changed_new_text_true`, one `test_parser_<id>` per parser asserting the 2026 values from `docs/tariff-rules.md` on its fixture, `test_parser_rejects_unknown_layout` (`ValueError`), `test_propose_returns_none_without_parser`, `test_branch_and_issue_names_are_stable`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement the tools, sources and workflow.
- [ ] **Step 4:** Run the tests. Expected: all PASS.
- [ ] **Step 5:** Commit `feat: scheduled tariff watcher`; push, run the workflow once with `gh workflow run tariff-watch.yml --ref feat/integration` and check the run log: the first run records snapshots for every source (first run counts as changed) and opens no PR whose values equal the current data. Report what it opened.

---

### Task 8: README, brand and end-to-end check

**Files:**
- Create: `README.md`, `custom_components/watertarief/brand/icon.png` (256x256), `custom_components/watertarief/brand/icon@2x.png` (512x512)

**Interfaces:**
- Consumes: everything above.

- [ ] **Step 1:** Write `README.md` in the style of `ha-energiebe/README.md`: unofficial-integration disclaimer (not affiliated with De Watergroep, VMM or VNR; check your invoice), install through the Home Assistant Marketplace as a custom repository, setup, the entity table, how to use `basic_price` or `current_price` in the Energy panel, comfort tracking, what happens when tariffs are missing, how tariffs are updated, and how to add a water company (data file, municipality entries, source).
- [ ] **Step 2:** Create the icon: a simple water drop, generated with a short Pillow script kept in the scratchpad (only the PNGs are committed).
- [ ] **Step 3:** Final smoke test (the HA tests in Task 6 are the real proof). Ask the human partner before touching their Home Assistant. With approval, copy `custom_components/watertarief` to HA `192.168.50.13` `/config/custom_components/`, restart, set up Oudenburg with 2 residents, and check: `sensor.watertarief_basic_price` = 6.9793 (shown 6.9793), comfort 13.9585, basic volume 90, fixed charge 63.60; then turn on comfort tracking with `sensor.water_meter_water` and check `current_price` and `remaining_basic_volume` appear. Document the change in the vault (Homelab Changelog and `Home Assistant.md`) per the homelab rule.
- [ ] **Step 4:** Commit `docs: readme and brand`; push; open a PR `feat/integration` to `main` only when the human partner asks for it.
