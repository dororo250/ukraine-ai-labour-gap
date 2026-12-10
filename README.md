# Can AI Fill Ukraine's Labour Gap?

**Status:** first version of the analysis; work in progress

**Question:** Ukraine's government forecasts which workers the country will need through 2036. How exposed are those jobs to AI, and can AI realistically fill the labour shortages created by the war?

![Forecast growth against AI exposure](figures/fig3_growth_vs_ai_exposure.png)

## Why it matters

The war has shrunk Ukraine's workforce through mobilisation, displacement and emigration, while reconstruction will need far more workers. AI is often presented as a way to do more with fewer people. This project asks whether AI's strengths match the jobs Ukraine will actually need, using the government's own forecast.

## Key findings

1. **Formal employment has shrunk by about a fifth.** Workers paying social insurance fell from 12.82 million in 2021 to 10.34 million in January–September 2026 (−19%). Since 2023, vacancies on the national vacancy portal have outnumbered registered jobseekers ([chart](figures/fig1_labour_market_shock.png)).
2. **The government expects demand for workers to rise 13.5% by 2036,** from 12.86 million to 14.59 million. Construction leads (+723,000, more than doubling), followed by manufacturing (+394,000) and professional, scientific and technical services (+378,000). Agriculture (−227,000) and public administration and defence (−181,000) shrink, and so does information and communication (−9%) ([chart](figures/fig2_forecast_by_sector.png)).
3. **The two fastest-growing occupation groups are among the least exposed to AI.** Craft and trades workers (+46%) and plant and machine operators (+20%) have AI-exposure scores of about 0.10–0.12, meaning large language models could substantially speed up only around a tenth of their tasks. Clerks, the most exposed group (0.52), grow 14%, close to the average.
4. **Low-exposure jobs take a bigger share of future demand than of today's jobs:** 30% of jobs in 2025, but 39% of forecast net new demand ([chart](figures/fig4_new_demand_by_exposure.png)).
5. **The forecast does not model change within occupation groups.** Every subgroup inside a major group grows at the same rate, so the forecast cannot show AI shifting demand between, for example, different kinds of professionals. The forecast annex does not mention AI or automation; its methodology is not published with it.

6. **Employers now plan for AI, but few use it yet.** In the KSE Ukraine CPO Survey of 75 large companies, the share of procurement chiefs planning to adopt AI rose from 2.6% in 2021 to 56% in 2025, and the share naming a shortage of qualified staff as a top risk rose from 13% to 46%. Only 22% have moved beyond exploring AI ([chart](figures/fig5_employers_ai_plans_vs_practice.png)).
7. **Firms plan the tool more than the skills.** AI tops their technology plans, but AI skills rank 9th of 13 priorities for their own teams. Their goals for new technology are office goals: speed (76%), better data (61%) and lower administrative costs (47%) ([chart](figures/fig6_ai_tools_vs_ai_skills.png)).

8. **In agriculture, the AI that is arriving is not the AI the exposure score measures.** All 9 documented agricultural applications (satellites, drones, sensors, computer vision, forecasting) work at the planning and monitoring layer; none uses a language model and none does field work. The low exposure score for farm workers (0.08) is right about language models but misses this kind of AI.
9. **In health, AI note-taking targets doctors' time.** In an illustrative scenario, saving about 11% of health professionals' working time would match the forecast growth in demand for them (+47,000) ([chart](figures/fig7_health_time_saving_scenario.png)). This is an assumption to test, not an estimate.

**What this suggests:** AI is unlikely to fill the largest gaps in the forecast, which are in manual and technical trades needed for reconstruction. AI's potential is concentrated in office and professional work. If AI raises productivity there, the forecast may overstate future demand for those roles, and workers could be retrained towards the trades in short supply. These are hypotheses to test, not conclusions.

## Data

| Source | What it contains | Period | File |
|---|---|---|---|
| Cabinet of Ministers of Ukraine, Resolution No. 906 (13 July 2026), Annex 1 | Official forecast of demand for workers by economic sector and occupation group (baseline scenario) | 2025–2036 | `data/raw/cmu_906_workforce_forecast_2026-2036.pdf` |
| State Statistics Service, Pension Fund of Ukraine, State Employment Service (compiled) | Insured workers, hires and separations, wages, jobseekers, vacancies | 2021–2026 | `data/raw/labour_market_key_indicators_2021-2026.xlsx` |
| State Employment Service, "Situation on the labour market" | Vacancies, most-demanded occupations, regional imbalance, migration | October 2026 | `data/raw/ses_labour_market_situation_2026-10.pdf` |
| Hand-compiled from World Economic Forum (2021), [*Artificial Intelligence for Agriculture Innovation*](https://www3.weforum.org/docs/WEF_Artificial_Intelligence_for_Agriculture_Innovation_2021.pdf), and a Ukrainian article on AI in agriculture and medicine | 13 AI applications in agriculture and health: type of AI, layer of work, strength of evidence | 2021–2026 | `data/mappings/sector_ai_use_cases.csv` |
| Eloundou, Manning, Mishkin and Rock (2024), *GPTs are GPTs*, Science ([data](https://github.com/openai/GPTs-are-GPTs), MIT licence) | AI-exposure scores for 923 US occupations | 2023 | `data/raw/external/` |
| US Bureau of Labor Statistics, Occupational Employment and Wage Statistics (via the same repository) | US employment by occupation, used as weights | May 2021 | `data/raw/external/` |
| KSE Center of Excellence in Procurement, [Ukraine CPO Survey 2025](https://cep.kse.ua/article/ukraine_CPO_survey_2025.pdf) | Large firms' AI plans, AI adoption stage, skill priorities and staff-shortage risk; percentages transcribed by hand with page numbers | 2025 (with 2021 comparisons) | `data/raw/kse_cpo_survey_2025_aggregates.csv` |

Details of every source are in [`data/README.md`](data/README.md). Hand-made mapping tables, which record research decisions, are in [`data/mappings/`](data/mappings/).

## Method

1. **Extract** ([notebook 01](notebooks/01_extract_forecast.ipynb)): parse the forecast tables from the PDF with `pdfplumber`, and check that every row is found and that group totals equal the sum of their subgroups.
2. **Combine** ([notebook 02](notebooks/02_clean_and_combine.ipynb)): average US AI-exposure scores to 22 occupation families, weighted by US employment, then match each Ukrainian occupation group to the closest families.
3. **Analyse** ([notebook 03](notebooks/03_analysis.ipynb)): compare forecast growth with AI exposure across the 9 major occupation groups.
4. **Employer view** ([notebook 04](notebooks/04_employer_view_cpo_survey.ipynb)): check the hand-transcribed survey figures for consistency, then compare firms' AI plans with their AI practice and skill priorities.
5. **Sector case studies** ([notebook 05](notebooks/05_sector_case_studies.ipynb)): classify documented AI applications in agriculture and health by type of AI and layer of work, and run an illustrative time-saving scenario for health professionals.

AI exposure is the β measure rated by human annotators: the share of an occupation's tasks that large language models, alone or with tools built on them, could do at least 50% faster at the same quality. Human and GPT-4 ratings rank the occupation families almost identically (rank correlation 0.95).

## How to reproduce

```
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in order, 01 to 05. Notebook 02 downloads the exposure data on first run and saves a copy in `data/raw/external/`.

## Limitations

- **AI-exposure scores come from US occupations.** Matching them to Ukrainian occupation groups is approximate, and the same job can involve different tasks in different countries.
- **Exposure is not job loss.** A high score means AI could speed up many tasks; it can make workers more productive rather than replace them.
- **The forecast is one scenario from a government model.** The 2025 values are the model's estimated baseline, not measured data.
- **Insured workers exclude informal work**, which covered about 3 million people in 2021. Registered jobseekers understate unemployment, since many unemployed people do not register.
- **2026 figures are partial-year.**
- **The use-case table is a small hand-compiled sample,** not a survey of all AI in agriculture and health. Its two measured results come from pilots in India, not Ukraine. The health scenario assumes saved time is fully reused for patient care.
- **The CPO Survey covers 75 large firms and the procurement function only.** It shows employers' plans, not AI use across the economy. The report publishes rounded percentages, not microdata, and the 2021 comparisons are as quoted in the 2025 report.

## Ethics

The project uses aggregate, publicly available data only. It contains no personal data.

## Next steps

- Replace the US-based exposure scores with an index built on the international ISCO classification, such as the ILO's generative-AI exposure index.
- Add the [Ukraine CPO Survey 2026](https://www.cep.kse.ua/article/opytuvannya-lideriv-zakupivel-2026.pdf) to see whether firms' 2025 AI plans turned into practice.
- Add what workers say about AI: the [Anthropic Interviewer](https://www.anthropic.com/research/anthropic-interviewer) transcripts (1,250 interviews with the general workforce, creatives and scientists), compared by occupation group with the exposure scores.
- Add a second AI measure based on actual use: the Anthropic Economic Index, which records how people use Claude across occupational tasks.
- Use the regional vacancy data to ask whether AI could ease shortages differently across oblasts.

## Author

Daria Samarska

_Development note: the code and first-draft analysis were written with Claude (Anthropic) as a guided learning project. Data sourcing, research direction and review: Daria Samarska._
