# Fuel Economy of 2024 Small SUVs

**Prince Okyere** · Python, pandas, SciPy, Matplotlib

How much does fuel economy vary across 2024 small SUVs that recommend regular gasoline, and how much does engine size explain? This project uses published city, highway, and combined MPG ratings for 158 two-wheel-drive and four-wheel-drive configurations.

## Results

| Question | Method | Finding |
| --- | --- | --- |
| How much does combined MPG vary? | Summary statistics and histogram | Median 26 MPG, with a range of 17–53 MPG |
| How different are city and highway ratings? | Paired comparison within each configuration | Highway ratings averaged 4.46 MPG higher |
| How is engine size related to combined MPG? | Simple linear regression | Each additional liter was associated with 4.55 fewer MPG. In-sample R² was 0.225. |

Engine displacement alone accounted for about 22% of observed variation in combined MPG. For a shopper, the ratings for the specific configuration and the type of driving they do are more informative than engine size alone.

![Scatter plot showing a downward relationship between displacement and combined MPG](charts/engine-displacement.png)

[Open the analysis notebook](fuel-economy.ipynb) · [View the MPG histogram](charts/combined-mpg.png)

## Data and methods

EPA and DOE Fuel Economy Guide workbook `2024 FE Guide for DOE(MazdaCX90 Addition)-4-9-2025public.xlsx`, worksheet `24`. The notebook filters for model year 2024 and the small SUV vehicle classes, then selects configurations for which regular unleaded is recommended. City and highway values are paired by configuration. [Fuel Economy data downloads](https://www.fueleconomy.gov/feg/download.shtml)

Several rows can represent related configurations, so confidence intervals and p-values may overstate precision. The regression describes an unadjusted association. Its R² is measured on the same data used to fit the model. Published ratings can differ from mileage observed in individual driving conditions.

## Reproduce

1. Download the workbook named above and save it beside the notebook as `fuel-economy-2024.xlsx`.
2. Run `python -m pip install -r requirements.txt`.
3. Open `fuel-economy.ipynb` in JupyterLab from this folder and run all cells.

Adapted from a DATA1501 final project. AI assistance was used for notebook troubleshooting, interpretation, and portfolio editing.
