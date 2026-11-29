# Multi-Touch Attribution Analytics

[![CI](https://github.com/Vignesh-Hariharan/multi-touch-attribution/actions/workflows/ci.yml/badge.svg)](https://github.com/Vignesh-Hariharan/multi-touch-attribution/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB.svg)](https://www.python.org/)
[![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8.svg)](https://www.snowflake.com/)
[![dbt](https://img.shields.io/badge/dbt-FF694B.svg)](https://www.getdbt.com/)
[![Tableau Public](https://img.shields.io/badge/Tableau-Live%20Dashboard-E97627.svg)](https://public.tableau.com/views/Multi-TouchAttributionAnalysis/Multi-TouchAttributionAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Scores the same purchases under four attribution models (first-touch, last-touch,
linear, position-based) to show how much the choice of rule moves credit between
paid media and site channels. Python generates GA4-style events and programmatic
ad impressions, loads them into Snowflake, and dbt builds and tests the marts that
feed a Tableau Public dashboard.

<p align="center">
  <a href="https://public.tableau.com/views/Multi-TouchAttributionAnalysis/Multi-TouchAttributionAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link">
    <img src="images/dashboard.jpg" alt="Multi-touch attribution dashboard" width="800"/>
  </a>
</p>

[View the dashboard on Tableau Public](https://public.tableau.com/views/Multi-TouchAttributionAnalysis/Multi-TouchAttributionAnalysis?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## What the run shows

277 purchases, $38,491.99 revenue, seed 42. 162 of those purchases (58.5%) had at
least one viewable paid impression in the 30 days before checkout. How much of the
revenue paid media gets depends entirely on the model:

| Model | Paid media | Site visits | Paid share |
|-------|-----------:|------------:|-----------:|
| Last-touch | $0 | $38,492 | 0% |
| Position-based (40/40/20) | $11,600 | $26,892 | 30% |
| Linear | $13,691 | $24,801 | 36% |
| First-touch | $20,603 | $17,889 | 54% |

Last-touch gives paid media nothing in this run. Every purchase happens inside a
site session, and in the seed-42 data no impression landed between a purchase
session's start and its checkout, so the last touch before each purchase was a site
visit. The generator doesn't rule that out (retargeting runs until the first
purchase, so an impression could fall inside that session); it just didn't happen
here. It's the usual blind spot of last-touch reporting: the visit that ends in a
purchase nearly always comes after the ad.

Position-based vs last-touch by channel:

| Channel | Last-touch | Position-based | Difference |
|---------|-----------:|---------------:|-----------:|
| direct | $14,745 | $10,177 | -$4,568 |
| google_organic | $11,081 | $7,609 | -$3,472 |
| social_facebook | $5,819 | $5,035 | -$784 |
| prospecting_video | $0 | $4,118 | +$4,118 |
| prospecting_display | $0 | $3,182 | +$3,182 |
| prospecting_native | $0 | $3,107 | +$3,107 |
| referral | $4,744 | $2,697 | -$2,047 |
| email | $2,103 | $1,374 | -$728 |
| retargeting_display | $0 | $516 | +$516 |
| retargeting_video | $0 | $356 | +$356 |
| retargeting_native | $0 | $321 | +$321 |

Retargeting depends most on the model. It only serves between a user's first visit
and first purchase, so it's rarely the first touch and usually sits mid-path. It
gets $528 combined under first-touch and $1,193 under position-based, where middle
touches share 20%, but $3,187 under linear, which splits credit evenly.

### What this doesn't show

The data is synthetic, and in the generator ads have no effect on whether
someone buys: purchase probability is the same with or without exposure. All
four models still hand paid media credit, between $0 and $20.6K of it. Rule-based
attribution splits credit across whatever touches happened; it can't say whether
a channel caused the sale. That needs a holdout or geo test. The useful output
here is the range, and knowing which assumption produces which end of it.

## Pipeline

<p align="center">
  <img src="images/architecture.svg" alt="Architecture: Python generators, Snowflake load, dbt staging, intermediate and marts on Snowflake or DuckDB, CSV export, Tableau Public" width="100%"/>
</p>

- **Generators** (`src/`): 6,000 users, 11,379 sessions, 53,871 events, 19,455
  impressions. All randomness comes from one seeded NumPy generator per file, so
  the same seed and pinned versions give byte-identical CSVs.
- **Load** (`src/load_snowflake.py`): runs `sql/snowflake_ddl.sql`, checks each
  CSV header against its table, then `PUT` + `COPY INTO`. It fails if the loaded
  row count differs from the file.
- **dbt** (`dbt/attributions/`): staging casts the raw VARCHAR columns;
  `int_touchpoints` unions sessions and viewable impressions; `int_attribution_window`
  keeps touches in the 30 days before each purchase and orders them.
- **Marts**:
  - `fct_attribution`: credit per touchpoint under all four models
    (conversion x touchpoint grain)
  - `fct_conversions`: one row per purchase with its path summary; revenue KPIs
    come from here, never from `fct_attribution`, where revenue repeats per touch
  - `agg_channel_attribution`: one row per channel, all four models side by side
  - `fct_pathways`: channel sequences that converted at least twice
- **Export** (`src/export_marts.py`): Tableau Public can't connect to Snowflake,
  so the three reporting marts are written to `export/` from Snowflake and
  committed.

## Tests

`dbt build` runs 49 tests alongside the models. The ones that guard the numbers:

- each model's credit sums to the conversion's revenue (`attribution_sum_check`)
- every purchase reaches `fct_attribution` (`every_conversion_attributed`)
- channel totals under each model equal total revenue (`channel_totals_match_revenue`)
- no impression falls outside its campaign's flight (`impressions_within_campaign_flight`)
- grain checks on every model, accepted values on channels and event names

`pytest tests` covers the generators: identical output under different
`PYTHONHASHSEED` values, every session opening with `session_start`, purchases
following a cart add and checkout in the same session, one device per user,
prospecting before the first visit, and retargeting stopping at the first purchase.

CI runs the generators, `dbt build` against DuckDB, then checks that DuckDB's
marts match the committed Snowflake exports: revenue within a cent, shares and
percentages within 0.0002, counts and IDs exactly.

## Design decisions

- **Synthetic, seeded data.** No public dataset joins GA4-style site events to
  user-level ad impressions. Generating both makes every number reproducible and
  lets the limits be stated exactly (ads have no causal effect here). The cost is
  that results describe the method, not a market.
- **Raw lands as VARCHAR; typing happens in staging.** The loader only copies files
  and reconciles row counts, so a bad value surfaces in dbt instead of breaking the
  load, and raw stays a faithful copy of the source.
- **Two grains, kept apart.** `fct_attribution` is conversion x touchpoint, where
  revenue repeats on every touch. Revenue KPIs come only from `fct_conversions`,
  which is one row per purchase, so nothing downstream can double count.
- **One dbt project, two engines.** The same models run on Snowflake (`dev`) and
  DuckDB (`local`). CI builds on DuckDB without warehouse credentials and compares
  the result to the committed Snowflake exports, which catches logic and engine
  drift on every PR.
- **Committed CSV extracts.** Tableau Public can't connect to Snowflake. Versioning
  the three reporting marts keeps the dashboard reproducible and makes any change
  in the numbers show up in a diff.
- **Model parameters live in config.** The 30-day lookback and the pathway
  threshold are dbt vars, and ties at the same second are ordered by
  `touchpoint_id`, so reruns give the same credit split.

At larger volume: incremental marts on event date, impressions clustered by date
and user, and a holdout or geo test beside the rule-based models to measure
incrementality.

## Running it

Python 3.11. Everything up to the dbt build runs without a Snowflake account.

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python src/generate_ga4.py
python src/generate_campaigns.py
python src/generate_impressions.py
```

Locally, without Snowflake:

```bash
cd dbt/attributions
dbt deps
dbt build --profiles-dir . --target local
cd ../..
python src/export_marts.py --target local --check   # compares to the committed exports
```

On Snowflake (fill in `.env` from `.env.sample` first):

```bash
python src/load_snowflake.py
cd dbt/attributions
set -a && source ../../.env && set +a
dbt deps
dbt build --profiles-dir . --target dev
cd ../..
python src/export_marts.py --target dev
```

## The four models

All four are in [`fct_attribution.sql`](dbt/attributions/models/marts/fct_attribution.sql).

| First-touch | Last-touch | Linear | Position-based |
|:-:|:-:|:-:|:-:|
| <img src="images/first-touch-attribution.svg" width="180" alt="First-touch: all credit to the first touch"/> | <img src="images/last-touch-attribution.svg" width="180" alt="Last-touch: all credit to the last touch"/> | <img src="images/linear-attribution.svg" width="180" alt="Linear: equal credit to every touch"/> | <img src="images/position-based-attribution.svg" width="180" alt="Position-based: 40% first, 40% last, 20% split across the middle"/> |

- **First-touch:** all credit to the earliest touch in the window.
- **Last-touch:** all credit to the touch right before the purchase. Impressions
  count as touches, so this is last-touch rather than last-click.
- **Linear:** equal split across every touch.
- **Position-based:** 40% first, 40% last, 20% shared by the middle. One touch
  takes everything; two touches split 50/50.

## Docs

- [`ASSUMPTIONS.md`](ASSUMPTIONS.md): generator parameters and their limits
- [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md): tables and columns
- [`docs/tableau_build_spec.md`](docs/tableau_build_spec.md): how the dashboard is built from `export/`

---

Vignesh Hariharan · [LinkedIn](https://linkedin.com/in/h-vignesh) · [GitHub](https://github.com/Vignesh-Hariharan)
