# KIE4033 – SDG 2: Zero Hunger

KIE4033 Data Analytics, Assignment 1: exploratory data analysis and statistical hypothesis testing of FAOSTAT food security indicators.

## Group members
- Muhammad Danish Wafiy bin Mohamad Nawawi (22002509/2)
- Nur Farhan Mu'izzuddin bin Mohd Jaafar (22002097/2)

## Research questions
1. How has food insecurity changed between 2014–2016 and 2023–2025, and is there a significant imbalance between increases and decreases?
2. Is dietary energy supply adequacy significantly associated with food insecurity in 2023–2025?
3. Is there a significant tendency for food insecurity to be higher among one gender in 2023–2025?

## Reproduce the analysis
- **Google Colab:** click [Open notebook](https://colab.research.google.com/github/22002509-lab/KIE4033-SDG2-Food-Security-EDA/blob/main/SDG2_Food_Security_EDA.ipynb), upload `data/food_security_data.zip` and `data/area_regions.csv` using the Files sidebar, then choose *Runtime → Run all*.
- **Locally:** clone the repository, run `pip install -r requirements.txt`, open `SDG2_Food_Security_EDA.ipynb` in Jupyter and run all cells. The notebook extracts the ZIP into `data/` automatically.
- Figures are written to `figures/`. Main test results are saved in `statistical_results.csv` and the Wilcoxon / paired t-test sensitivity check in `sensitivity_results.csv`.

## Main findings
- **RQ1:** 97 matched areas; mean prevalence rose by 2.76 pp (58 increases, 38 decreases, 1 tie). Paired sign test p = 0.0519, so H₀ is not rejected. The sensitivity check is significant (Wilcoxon p = 0.016, paired t p = 0.005), but the differences are strongly right-skewed (skewness 1.71), so the evidence of an increase is borderline.
- **RQ2:** 123 matched areas; Spearman ρ = −0.698, p = 2.77 × 10⁻¹⁹; significant negative association.
- **RQ3:** 135 paired areas; 98 positive and 27 negative gaps (10 ties); sign test p = 1.18 × 10⁻¹⁰; significant under all three tests.
- **Geography:** median prevalence ranges from 7.9% in Europe to 56.7% in Africa (Kruskal–Wallis p = 1.2 × 10⁻¹⁵, with Holm-corrected pairwise Mann–Whitney post-hoc tests).

Sign-test effect sizes r(sign) = (n₊ − n₋)/(n₊ + n₋) are +0.208 (RQ1) and +0.568 (RQ3). Holm correction is applied to the three main tests. All estimates weight each area equally and are not population-weighted global prevalence. Results are exploratory and not causal.

## Dataset and attribution
Food and Agriculture Organization of the United Nations. *Suite of Food Security Indicators* [Data set]. FAOSTAT. https://www.fao.org/faostat/en/#data/FS

FAOSTAT data are provided under the [FAO Statistical Database Terms of Use](https://www.fao.org/contact-us/terms/db-terms-of-use) (CC BY 4.0). `data/food_security_data.zip` contains the five CSV files of the FAOSTAT bulk download (main data, area codes, item codes, elements and flags).

`data/area_regions.csv` assigns each country/territory to its UN M49 continental region (Africa, Americas, Asia, Europe, Oceania), using the M49 codes in the FAOSTAT area-code file.

## Repository structure
- `SDG2_Food_Security_EDA.ipynb`: analysis notebook
- `data/`: FAOSTAT dataset archive and region lookup
- `figures/`: six EDA plots
- `statistical_results.csv`: raw and Holm-adjusted p-values, decisions and effect measures
- `sensitivity_results.csv`: sign test, Wilcoxon and paired t-test p-values for RQ1 and RQ3
- `requirements.txt`: pinned dependencies
