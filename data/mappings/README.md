# Mapping tables

These tables were made by hand. They record research decisions, so check and challenge them.

- `kved_sectors.csv`: English names for the 19 economic sectors in section I of the forecast, in the order they appear.
- `dk003_occupation_groups.csv`: the 41 rows of section III of the forecast (9 major groups and 32 subgroups of Ukraine's occupation classifier, DK 003:2010), in the order they appear, with:
  - `isco88_approx`: the closest group in the international ISCO-88 classification, which DK 003 is based on. "DK-specific" marks groups with no direct ISCO-88 equivalent.
  - `soc_major`: the US occupation families (2-digit SOC codes) used to give each group an AI-exposure score. Several codes separated by `;` are averaged with equal weight.

- `sector_ai_use_cases.csv`: 13 documented AI applications in agriculture and health, compiled from the World Economic Forum's *Artificial Intelligence for Agriculture Innovation* (2021, with page numbers) and a Ukrainian article collected by the author (with the links it cites). Columns record research judgements:
  - `ai_type`: language model, computer vision, remote sensing / sensors, forecasting / machine learning, robotics, or machine learning on body signals
  - `task_layer`: which layer of work it touches (planning and monitoring, administration, documentation, diagnosis and treatment, post-harvest work)
  - `evidence_type`: pilot result (measured), product description, description, or proposal

**Limitation:** matching Ukrainian occupation groups to US occupation families is approximate. A better next step is an AI-exposure index built directly on the ISCO classification, such as the ILO's generative-AI exposure index.
