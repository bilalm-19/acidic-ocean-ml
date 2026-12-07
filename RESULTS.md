# Results

Notebook: [02 · Linear regression](notebooks/02_linear_regression.ipynb)

## Setup

- **Split by date:** train before 1 Jan 2023 (27,390 readings), test from 2023 (10,455). See [DATA.md](DATA.md#train--test-split).
- **Model:** linear regression, fitted by minimising squared error (MSE).
- **Metrics** (on the test set):
  - **RMSE**: typical size of a miss in pH units, with big misses counting extra. The main metric.
  - **within 0.01**: share of predictions within 0.01 pH of the truth.
  - **R²**: how much of the error from guessing the test average the model removes (1 = all, 0 = none, below 0 = worse).

## Models compared

| Model | Inputs | RMSE | within 0.01 | R² |
|---|---|---|---|---|
| Baseline | none (always the training average) | 0.0230 | 25% | −0.35 |
| Season | `season_sin`, `season_cos` | 0.0194 | 29% | 0.04 |
| Season + sensors | + `TEMP`, `PSAL`, `DOX1` | 0.0189 | 28% | 0.09 |
| CO2 only | `lnCO2` | 0.0151 | 56% | 0.42 |
| **Everything** | all of the above | **0.0135** | **60%** | **0.54** |

- **The baseline's R² is below 0** because test pH averages 0.012 lower than training pH (8.078 vs 8.090).
  This is consistent with ocean acidification (~0.002 per year), though uneven seasonal coverage could also shift the averages.
- **CO2 alone does most of the work.** Season and the other sensors add a little on top.

## What the best model found

Change in predicted pH when each input rises by one standard deviation (its usual spread in the training data), with the others held fixed:

| Input | 1 std | Effect on pH |
|---|---|---|
| CO2 | about +5% | −0.013 |
| Oxygen | +16 µmol/L | +0.005 |
| Season | full yearly cycle | ±0.004 |
| Salinity | +0.18 PSU | +0.002 |
| Temperature | +2.3 °C | +0.001 |

The inputs move together in reality, so treat this as a rough ranking.

## Where it goes wrong

- **Errors grow over the test period:** RMSE 0.008 (2023), 0.011 (2024), 0.012 (2025), 0.027 (2026).
- **Worst in the latest sensor deployment** (`NRSMAI-CO2-2510`, Oct 2025 – Mar 2026): RMSE 0.021, predicting pH
  about 0.018 too low throughout. This could be a real change in the water or a difference in the new sensor;
  this data can't tell which.
- Feb–Apr look worst on average, but not every year (March 2024: 0.003, March 2026: 0.033), so it isn't the season itself.

## Limits

- A straight-line model can't capture curved relationships or interactions between inputs.
- One site only (Maria Island); results may not hold elsewhere.
- The test period is 2023–2026 with gaps; 2026 has only Jan–Mar.
