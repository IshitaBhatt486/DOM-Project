# Data

| Folder | Contents |
|---|---|
| `raw/` | `Tourism_Hospitality_Industry_Analysis.csv`, the original dataset, never modified |
| `external/` | `un_m49_regions.csv`, UN M49 region codes joined to countries in Phase 3 |
| `processed/` | Outputs of `analysis/phase3_data_preprocessing.py`: `tourism_cleaned.csv` (descriptive work and Tableau), `tourism_model_ready.csv` (encoded and scaled, for Phase 6) and two summary tables |

**Source:** [Tourism & Hospitality Industry Analysis Dataset (Kaggle)](https://www.kaggle.com/datasets/smithmurphy/tourism-and-hospitality-industry-analysis-dataset).
Each record is a destination-period observation, not an individual tourist. Phase 2 found the data is probably synthetic.
