# Can AI Fill Ukraine's Labour Gap?

**Status:** work in progress

**Question:** Ukraine's government forecasts which workers the country will need through 2036. How exposed are those jobs to AI, and can AI realistically fill the labour shortages created by the war?

## Why it matters

_To write: 2–3 sentences on why this question matters for Ukraine's recovery and for AI policy._

## Data

| Source | What it contains | Period | File |
|---|---|---|---|
| Cabinet of Ministers of Ukraine, Resolution No. 906 (13 July 2026), Annex 1 | Official forecast of demand for workers by economic sector, occupation group and education level (baseline scenario) | 2025–2036 | `data/raw/cmu_906_workforce_forecast_2026-2036.pdf` |
| State Statistics Service, Pension Fund of Ukraine, State Employment Service (compiled) | Key labour-market indicators: insured workers, hires and separations, wages, jobseekers, vacancies | 2021–2026 | `data/raw/labour_market_key_indicators_2021-2026.xlsx` |
| State Employment Service, "Situation on the labour market" | Vacancies, most-demanded occupations, regional imbalance, migration | October 2026 | `data/raw/ses_labour_market_situation_2026-10.pdf` |
| KSE Center of Excellence in Procurement, Ukraine CPO Survey 2025 and 2026 | Firms' AI adoption plans and staff shortages (figures cited, report not redistributed) | 2021, 2025, 2026 | see `data/README.md` |
| AI exposure by occupation | _To add: source and link_ | | |

Full details of each source are in [`data/README.md`](data/README.md).

## Method

_To write: how the data was extracted, cleaned, linked to AI-exposure scores and analysed._

1. `notebooks/01_extract_forecast.ipynb`: extract the forecast tables from the PDF
2. `notebooks/02_clean_and_combine.ipynb`: clean the data and link occupations to AI exposure
3. `notebooks/03_analysis.ipynb`: charts and results

## Key findings

_To write once the analysis is done._

## How to reproduce

```
pip install -r requirements.txt
jupyter notebook
```

Then run the notebooks in order, 01 to 03.

## Limitations and ethics

_To write: what the data can and cannot show. This project uses aggregate, publicly available data only and contains no personal data._

## Author

Daria Samarska
