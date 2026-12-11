# KIE4033 – SDG 2: Zero Hunger

University assignment on exploratory data analysis and statistical hypothesis testing of the supplied FAOSTAT food security indicators.

## Research questions
1. Has moderate or severe food insecurity changed between 2014–2016 and 2023–2025?
2. Is dietary energy supply adequacy associated with food insecurity in 2023–2025?
3. Does moderate or severe food insecurity differ between female and male adults in 2023–2025?

## Reproduce the analysis
- Open `SDG2_Food_Security_EDA.ipynb` in Google Colab or Jupyter.
- In Colab, upload `food_security_data.zip` from the `data` directory to the Files sidebar. Alternatively place it beside the notebook or inside `data/` locally. If the dataset is not shared in this repository, obtain the original five CSV files from the group and compress them into this ZIP (no nested folder), or use the original main CSV directly.
- Run all cells. Figures are written to `figures/`; test results are saved in `statistical_results.csv`.
- For local use, install dependencies with `pip install -r requirements.txt`.

## Main findings
- RQ1: 97 matched areas, paired sign test p = 0.05191; insufficient evidence of a directional imbalance.
- RQ2: 123 matched areas, Spearman rho = -0.6983; significant negative association.
- RQ3: 135 paired areas, 98 positive and 27 negative gaps (10 ties); significant directional difference.

The directional sign effects are +0.2083 (RQ1) and +0.5680 (RQ3). The results CSV also includes Spearman rho for RQ2.

All estimates are equally weighted across areas, not population-weighted global prevalence. Holm correction is used for the three tests. Results are exploratory and not causal.

## Dataset and attribution
FAO FAOSTAT, Suite of Food Security Indicators (supplied CSV export): https://www.fao.org/faostat/en/#data/FS . Verify the original source, download date and redistribution terms before publishing the data. If redistribution is not permitted, omit the ZIP and provide acquisition instructions instead.

## Group members
- [MUHAMMAD DANISH WAFIY BIN MOHAMAD NAWAWI / 22002509/2]
- [NUR FARHAN MU’IZZUDDIN BIN MOHD JAAFAR / 22002097/2]

## Open in Google Colab
[Open notebook](https://colab.research.google.com/github/22002509-lab/KIE4033-SDG2-Food-Security-EDA/blob/main/SDG2_Food_Security_EDA.ipynb)

## Repository structure
- `data/`: dataset archive (subject to redistribution terms)
- `figures/`: five EDA plots
- `SDG2_Food_Security_EDA.ipynb`: analysis notebook
- `statistical_results.csv`: raw and Holm-adjusted p-values, decisions and effect measures
- `requirements.txt`: dependencies
