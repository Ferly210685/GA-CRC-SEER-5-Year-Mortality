# GA-Based Clinical Feature Selection for 5-Year Mortality Prediction in Colorectal Cancer (SEER)

A genetic algorithm (GA) wrapper for selecting a compact set of routinely collected clinical variables to predict **all-cause death within 5 years of diagnosis** in colorectal cancer, using SEER registry data. The GA-selected subset is evaluated against all candidate features and against filter, embedded and wrapper comparators on a **temporal hold-out cohort**, covering discrimination, calibration, decision-curve analysis and SHAP explanations.

## Study design

| Item | Setting |
|---|---|
| Data source | SEER (colorectal cancer, diagnosed 2007–2023 in the export) |
| Outcome | All-cause death within 60 months of diagnosis (fixed horizon). Patients censored alive before 60 months are excluded. |
| Analytic cohort | 96,962 patients diagnosed 2007–2018 |
| Development cohort | Diagnosed 2007–2015, n = 72,933 (event rate 41.1%) |
| Temporal test cohort | Diagnosed 2016–2018, n = 24,029 (event rate 40.8%) |
| Candidate features | 15: age, sex, race/ethnicity, primary site, histology, grade, tumour size, surgery of primary site, surgery/radiation sequence, radiation, chemotherapy, time to treatment, median household income, rural–urban continuum, diagnostic confirmation |
| GA | Population 30, 30 generations, crossover 0.8, mutation 0.1, tournament size 3, elitism 2, early-stopping patience 10, size penalty α = 0.05, 20 independent runs, 3-fold CV fitness |
| Classifiers | XGBoost, Random Forest, Logistic Regression, Linear SVM, KNN |
| Comparators | All features, LASSO-L1, mutual information, XGBoost gain, RFE-XGBoost (all at the same k), 200 random subsets |
| Statistics | 10-fold CV on the development cohort, bootstrap 95% CIs, DeLong and McNemar tests, non-inferiority margin ΔAUC = −0.01, α-sensitivity analysis, Pareto front |

## Main results (temporal test cohort)

All 20 GA runs converged on the same 6-feature subset (Jaccard = 1.0, Nogueira stability = 1.0): **age, histology, grade, tumour size, surgery of primary site and time to treatment**.

| Model | ROC-AUC, all 15 features | ROC-AUC, GA 6 features | ΔAUC (95% CI) |
|---|---|---|---|
| XGBoost | 0.820 | 0.809 | −0.012 (−0.014 to −0.010) |
| Random Forest | 0.816 | 0.805 | −0.011 (−0.014 to −0.009) |
| Logistic Regression | 0.803 | 0.793 | −0.010 (−0.012 to −0.008) |
| Linear SVM | 0.803 | 0.793 | −0.010 (−0.012 to −0.008) |
| KNN | 0.802 | 0.802 | −0.000 (−0.004 to 0.003) |

The GA subset uses 60% fewer variables and loses about 0.01 AUC. Non-inferiority at the −0.01 margin was shown for KNN only. Among same-size comparators, the GA subset ranked at the 100th percentile of 200 random 6-feature subsets and matched or exceeded LASSO, mutual information, XGBoost gain and RFE. Full tables are in [`results/`](results/).

## Repository structure

```
.
├── ga_feature_selection_crc_seer.ipynb   # full pipeline (data prep → GA → models → evaluation → figures)
├── results/                              # tables (.csv), figures (.png) and run metadata (summary.json)
├── requirements.txt
├── CITATION.cff
├── LICENSE
└── README.md
```

Key outputs in `results/`:

| File | Content |
|---|---|
| `table_cohort_flow.csv`, `table_cohort_characteristics.csv` | Cohort construction and baseline characteristics |
| `table_S1_label_bias_by_year.csv`, `fig_label_bias_by_year.png` | Why a fixed 5-year horizon is needed (vital-status label bias by diagnosis year) |
| `table_ga_runs.csv`, `table_ga_selection_frequency.csv`, `fig_ga_convergence_stability.png` | GA convergence and stability across 20 runs |
| `table_alpha_sensitivity.csv`, `table_alpha_temporal_test.csv`, `table_pareto_front.csv`, `fig_pareto_alpha.png` | Sensitivity to the size penalty α |
| `table_comparators.csv`, `fig_comparators_null.png` | GA versus other feature-selection methods and random subsets |
| `table_hyperparameters.csv`, `table_cv10_development.csv` | Tuned hyperparameters and 10-fold CV results |
| `table_temporal_test_performance.csv`, `table_all_vs_ga_tests.csv` | Temporal-test performance and statistical tests |
| `fig_roc_calibration_dca.png`, `fig_confusion_best.png` | ROC, calibration, decision curves and confusion matrix |
| `table_shap_ga_xgboost.csv`, `fig_shap_ga_xgboost.png` | SHAP explanations for GA-XGBoost |
| `summary.json` | Package versions, settings and summary statistics of the run |

## Data

**SEER data are not included in this repository.** Under the SEER Research Data Use Agreement they may not be redistributed.

To reproduce the analysis:

1. Request access to SEER research data at <https://seer.cancer.gov/data/> and install SEER\*Stat.
2. Create a case listing of colorectal cancer cases (diagnosed 2007 onwards) that includes these variables (exact SEER\*Stat names):
   - `Age recode with <1 year olds and 90+`, `Sex`, `Year of diagnosis`
   - `Race and origin recode (NHW, NHB, NHAIAN, NHAPI, Hispanic)`
   - `Site recode ICD-O-3/WHO 2008`, `Primary Site`, `Primary Site - labeled`, `Laterality`
   - `Histologic Type ICD-O-3`, `ICD-O-3 Hist/behav, malignant`
   - `Grade Recode (thru 2017)`, `Grade Clinical (2018+)`, `Grade Pathological (2018+)`
   - `Tumor Size Summary (2016+)`, `Tumor Size Over Time Recode (1988+)`
   - `RX Summ--Surg Prim Site (1998-2022)`, `RX Summ--Surg/Rad Seq`, `Radiation recode`, `Chemotherapy recode (yes, no/unk)`
   - `Time from diagnosis to treatment in days recode`, `Diagnostic Confirmation`
   - `Median household income inflation adj to 2024`, `Rural-Urban Continuum Code`
   - `Vital status recode (study cutoff used)`, `Survival months`
3. Export it as a **semicolon-separated** CSV with labels (not codes), for example `export3 dataset crc.csv`. The notebook checks that every column above is present.

## How to run

```bash
git clone https://github.com/Thata-ux/GA-Based-Clinical-Feature-Selection-for-5-Year-Mortality-Prediction-in-Colorectal-Cancer-SEER.git
cd GA-Based-Clinical-Feature-Selection-for-5-Year-Mortality-Prediction-in-Colorectal-Cancer-SEER
pip install -r requirements.txt

# point the notebook to your SEER export (or place a file named *crc*.csv in this folder)
export CRC_CSV="/path/to/export3 dataset crc.csv"
export OUT_DIR=./outputs
jupyter notebook ga_feature_selection_crc_seer.ipynb
```

- Set `MODE = 'full'` in the configuration cell for the settings reported in the manuscript (about 2 hours on 4 CPU cores), or `MODE = 'quick'` for a fast smoke test (about 10 minutes).
- Intermediate results are cached in `OUT_DIR/checkpoints/`. With `RESUME = True`, an interrupted run continues from the last finished step.
- On Kaggle, add the SEER CSV as a private dataset. The notebook finds it under `/kaggle/input/` and writes to `/kaggle/working`.
- The random seed is fixed in the notebook. The reported run used Python 3.13, NumPy 2.1.3, pandas 2.3.3, scikit-learn 1.6.1 and XGBoost 3.4.1 (see `results/summary.json`).

## Citation

If you use this code, please cite it using the metadata in [`CITATION.cff`](CITATION.cff). The citation will be updated with the article reference after publication.

## License

The code is released under the [MIT License](LICENSE). The license does not cover SEER data, which remain subject to the SEER Research Data Use Agreement.

## Contact

Tahta Herdian Andika: Department of Informatics Engineering, Aisyah University, Pringsewu, Lampung, Indonesia, tahta.herdian.a@aisyahuniversity.ac.id. ORCID [0000-0001-7009-6114](https://orcid.org/0000-0001-7009-6114)
