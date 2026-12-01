# Medical Data Visualizer

A Python visualization script using `pandas`, `seaborn`, and `matplotlib` to explore cardiovascular disease indicators from medical examination data (`medical_examination.csv`).

## What It Generates

* **Categorical Plot (`draw_cat_plot()` -> `catplot.png`):** Compares counts across `cholesterol`, `gluc`, `smoke`, `alco`, `active`, and `overweight` split by cardiovascular disease status (`cardio`).
* **Correlation Heatmap (`draw_heat_map()` -> `heatmap.png`):** Filters invalid blood pressure readings (`ap_lo > ap_hi`) and extreme `height` / `weight` percentiles (below 2.5th or above 97.5th), then plots a lower-triangle correlation matrix.

## Files

* `medical_data_visualizer.py` — Data preprocessing, categorical plot, and heatmap functions
* `main.py` — Runs the plot functions and executes `test_module.py`
* `test_module.py` — Unit tests for the generated charts
* `medical_examination.csv` — Medical examination dataset

## Run Locally

Open a terminal in the project folder and run:

```bash
python main.py
```
