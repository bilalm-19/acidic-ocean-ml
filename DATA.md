# Data

Seawater sensor readings from the IMOS acidification mooring at **Maria Island, Tasmania** (site `NRSMAI`).

| | Raw | Clean (`data/clean.csv`) |
|---|---|---|
| Rows | 70,308 | 37,845 |
| Columns | 33 | 12 |
| Dates | Apr 2011 – Apr 2026 | 23 Apr 2015 – 30 Mar 2026 |
| Sensor deployments | 30 | 21 |
| Interval | one reading every 2 hours | |

- **Source:** IMOS National Mooring Network, Acidification Moorings sub-facility, delayed-mode (quality-checked) data, from the [AODN portal](https://portal.aodn.org.au/).
- **Not in this repo.** Put the raw CSV in `data/`, then run `notebooks/01_explore_and_clean.ipynb` to create `clean.csv`.

## Columns in `clean.csv`

| Column | Role | Meaning | Unit |
|---|---|---|---|
| `pHt` | **target** | seawater pH (total scale) | pH units |
| `TEMP` | input | water temperature | °C |
| `PSAL` | input | salinity | PSU |
| `DOX1` | input | dissolved oxygen | µmol/L |
| `fCO2SW_UATM` | input | CO2 in the seawater (fugacity) | µatm |
| `lnCO2` | feature | natural log of `fCO2SW_UATM` | – |
| `season_sin`, `season_cos` | feature | time of year as a point on a circle (year ignored) | –1 to 1 |
| `OMEGA_A` | later target | aragonite saturation: how easily shell-builders make shells. **Calculated** partly from pH, so never an input for pH. | none |
| `OMEGA_A_quality_control` | flag | quality flag for `OMEGA_A` | 2/3/4 |
| `TIME` | index | time of reading, UTC | – |
| `deployment_code` | info | which sensor deployment, e.g. `NRSMAI-CO2-1709` (the number appears to be year + month deployed) | – |

**Quality flags (WOCE):** 2 = good, 3 = questionable, 4 = bad.

## Cleaning (notebook 01)

| Step | Rows left |
|---|---|
| Raw | 70,308 |
| Keep rows where pH and all 4 inputs are present **and** flagged 2 | 40,548 |
| Duplicate timestamps (2,703): same reading stored twice, identical except CO2 (max difference 0.24). CO2 averaged, one copy kept. | **37,845** |
| Check for physically impossible values | 37,845 (none found) |
| Keep needed columns, add `lnCO2`, `season_sin`, `season_cos` | 37,845 |

## Facts to know

- **CO2 is the strongest link to pH** (correlation −0.72): more CO2, lower pH. Then season (`season_cos` +0.44, `season_sin` −0.24), oxygen (+0.38) and salinity (−0.23). Temperature alone has almost none (0.03).
- **`lnCO2` ≈ raw CO2** (−0.72 vs −0.71) over this range.
- **pH has a yearly cycle:** highest around Dec–Jan, lowest around June.
- **No rows from 2011–2014 survive cleaning;** the clean data starts April 2015.
- **Coverage is uneven:** many years miss months (e.g. 2023 = mid-May to early Nov only; 2026 = Jan–Mar only), so yearly means are skewed by season and can't show a long-term trend.
- **Unusual values, kept:** the highest pH (up to 8.35), with the lowest CO2 and highest oxygen, all come from one event, 15–20 Oct 2017. This is likely a spring plankton bloom: phytoplankton remove CO2 as they photosynthesise, and dissolved CO2 is what lowers pH ([CSIRO explainer](https://www.csiro.au/en/news/all/articles/2015/june/explainer-ocean-acidification)), so removing it raises pH.
- **`OMEGA_A` is complete and flagged good** in every clean row.

## Train / test split

Split by date, never at random (readings 2 hours apart are near-copies, so a random split leaks the answer).

| | Dates | Rows |
|---|---|---|
| Train | before 1 Jan 2023 (23 Apr 2015 – 3 Oct 2022) | 27,390 |
| Test | from 1 Jan 2023 (18 May 2023 – 30 Mar 2026) | 10,455 |

There is no data from 3 Oct 2022 to 18 May 2023, so the test period starts ~7 months after the last training reading.

Read the clean file with: `pd.read_csv("data/clean.csv", parse_dates=["TIME"])`

## Citation and licence

- **Dataset:** IMOS – National Mooring Network – Acidification Moorings (AM) Sub-Facility – delayed mode data. [Catalogue record](https://catalogue-imos.aodn.org.au/geonetwork/srv/api/records/89b495cc-7382-43c0-abef-d1e66738a924).
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Acknowledgement** (required by IMOS, [full wording](https://imos.org.au/acknowledging-us)): Data were sourced from Australia's Integrated Marine Observing System (IMOS) – IMOS is enabled by the National Collaborative Research Infrastructure Strategy (NCRIS).
