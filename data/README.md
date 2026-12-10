# Data sources

## Raw data (`data/raw/`)

### `cmu_906_workforce_forecast_2026-2036.pdf`
- **Publisher:** Cabinet of Ministers of Ukraine
- **Document:** Annex 1 to Resolution No. 906 of 13 July 2026, "Forecast of demand for specialists and workers on the labour market for 2026–2036, baseline scenario" (in Ukrainian)
- **Contents:** demand in thousands of people, by
  - I. economic activity (KVED sector)
  - II. occupation section within each sector
  - III. occupation subsection within each section
  - IV. new specialists and workers needed, by occupation subsection
  - V. new specialists and workers needed, by education level
- **Note:** the PDF is a scanned document converted to text. Check extracted numbers against the original.
- **Note:** the 2025 column is the model's estimated baseline (the document's footnote calls it a calculated indicator), used to anchor the 2026–2036 forecast.
- **Link:** _to add_

### `labour_market_key_indicators_2021-2026.xlsx`
- **Compiled from:** State Statistics Service of Ukraine, Pension Fund of Ukraine, State Employment Service
- **Contents:** labour force and employment (2021 only; the labour force survey has not been published since), insured persons, hires and separations, average wages, jobseekers, vacancies on the Unified Vacancy Portal
- **Note:** 2026 figures cover January–September or January–October, so they are not full-year values.

### `ses_labour_market_situation_2026-10.pdf`
- **Publisher:** State Employment Service of Ukraine
- **Document:** "Situation on the labour market", October 2026 (in Ukrainian)
- **Contents:** vacancies on the Unified Vacancy Portal, most-demanded occupations, regional ratio of vacancies to jobseekers, refugee figures, economic context

### `kse_cpo_survey_2025_aggregates.csv`
- **Source:** KSE Center of Excellence in Procurement, *Ukraine CPO Survey 2025*, with Deloitte Ukraine, Kearney, Odgers Ukraine and EBRD experts: https://cep.kse.ua/article/ukraine_CPO_survey_2025.pdf
- **Sample:** chief procurement officers of 75 companies from Ukraine's top 200 by revenue and top 50 exporters; 88% commercial, 12% public sector (pp. 6–7)
- **How it was made:** percentages transcribed by hand from the report's charts and text. The report itself is not redistributed here.
- **Columns:** `question_id`, `question` (as worded in the report), `response_type` (`single` choice adds up to 100%, `multiple` choice does not, `rating` is a 1–5 scale), `item`, `year`, `value_pct`, `page`, `note`
- **2021 rows:** only where the 2025 report quotes the 2021 figure in its text
- **Competency ratings:** the report's chart shows scores 3, 4 and 5; scores 1–2 are the remainder. Each row's `item` is written as `<competency> | score <n>`.
- **Checks:** notebook 04 tests that values are percentages, that single-choice answers add up to about 100%, and that the AI-skills ratings match the 19% quoted on p. 38.

## External data (`data/raw/external/`)

Downloaded automatically by notebook 02 from the public repository of Eloundou, Manning, Mishkin and Rock, *GPTs are GPTs: Labor market impact potential of LLMs* (Science, 2024): https://github.com/openai/GPTs-are-GPTs (MIT licence), pinned to commit `0471612f`.

- `gpts_are_gpts_occ_level.csv`: AI-exposure scores for 923 US occupations (O*NET-SOC codes). We use `human_rating_beta`.
- `bls_oews_national_may2021.csv`: US employment by occupation, May 2021 (US Bureau of Labor Statistics), used as weights.

## Mapping tables (`data/mappings/`)

Hand-made tables that add English names and link Ukrainian occupation groups to US occupation families. See [`mappings/README.md`](mappings/README.md).

## Cited but not redistributed

### Ukraine CPO Survey 2025 and 2026
- The 2025 report's figures are in `data/raw/kse_cpo_survey_2025_aggregates.csv` (see above). The report PDFs are not included in this repository.
- The 2026 edition (in Ukrainian) is to be added: https://www.cep.kse.ua/article/opytuvannya-lideriv-zakupivel-2026.pdf

## Processed data (`data/processed/`)

Created by the notebooks. Do not edit these files by hand.
