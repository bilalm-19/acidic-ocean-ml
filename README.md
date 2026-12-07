# Ocean acidification at Maria Island, Tasmania

Can we predict seawater **pH** from routine sensor readings?

The ocean absorbs CO2 from the air, which makes seawater more acidic (lower pH).
This project looks at how well pH can be predicted by combining other
measurements taken at the same time (temperature, salinity, oxygen and CO2)
with the time of year, and which of them matter most.

## Data

- **Raw:** readings every 2 hours from the IMOS acidification mooring off Maria
  Island, April 2011 – April 2026 (70,308 readings).
- **After cleaning:** 37,845 readings, April 2015 – March 2026. Most are still
  2 hours apart, with gaps where bad readings were removed.


See **[DATA.md](DATA.md)** for columns, cleaning steps, key facts, and the
citation.

## Done so far

**[01 · Explore and clean](notebooks/01_explore_and_clean.ipynb)**
- Kept only readings where pH and all inputs are flagged good; merged 2,703 duplicate timestamps.
- Added features: `lnCO2`, and time of year as `season_sin` / `season_cos`.
- Found CO2 is the strongest single link to pH (correlation −0.72), then season.
- Saved `data/clean.csv` for modelling.

**[02 · Linear regression](notebooks/02_linear_regression.ipynb)**
- Split by date: train before 2023, test 2023 onwards (never random: readings 2 hours apart are near-copies).
- Compared a baseline (always guess the training average) with models adding inputs step by step.
- Best model (all inputs): typical error **0.0135 pH** vs 0.0230 for the baseline, R² 0.54.
- CO2 matters most by far; errors grow over the test period, worst in the latest sensor deployment.

See **[RESULTS.md](RESULTS.md)** for the full results.

## Run it

```
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Put the raw IMOS CSV in `data/`, then run the notebooks in order.

Data: Australia's Integrated Marine Observing System (IMOS)
