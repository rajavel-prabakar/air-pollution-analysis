# Air quality and pollution analysis

[Analysis notebook](airpollution.ipynb) · [Cleaned dataset](air_pollution_data_cleaned.csv) · [Project summary](gist.pdf)

Explore how air quality varies by city and season, then compare how Random Forest and XGBoost estimate the air quality index (AQI).

![Notebook charts showing city comparisons, seasonal relationships, clusters and AQI trends](docs/patterns.png)

## Tech stack

Python 3.12, pandas, NumPy, SciPy, Matplotlib, Seaborn, scikit-learn, XGBoost and Power BI Desktop.

## Run the analysis with the included CSV

From a terminal with Python 3.12 installed, clone the repository and create an isolated environment.

```sh
git clone https://github.com/rajavel-prabakar/air-pollution-analysis.git
cd air-pollution-analysis
python -m venv .venv
```

Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS and Linux. Then run the following from the repository root.

```sh
python -m pip install jupyterlab pandas numpy scipy matplotlib seaborn scikit-learn xgboost
python -m jupyterlab airpollution.ipynb
```

Start with the cell headed **Setup & Load Cleaned Data** and run the analysis cells below it. The earlier preprocessing section expects `air_pollution_data.csv`, which is not included. The cleaned CSV is ready for the analysis section. Keep the notebook and CSV in the same directory.

## Read the results

Use the city clusters and seasonal plots to identify patterns. The prediction plots compare fitted values against observations and show how the errors are distributed.

![Sample AQI predictions and error distributions for Random Forest and XGBoost](docs/models.png)

The notebook uses a train/test split. To evaluate future forecasting, reserve a later date range for testing before fitting either model.

## Power BI reports

Open a report in Power BI Desktop on Windows. If refresh prompts for a missing local file, use **Transform data → Data source settings → Change Source** to point the CSV connection to your local cleaned dataset. Check the column names before refreshing.

| Report | Question |
| --- | --- |
| [Descriptive](DESCRIPTIVE.pbix) | How do pollution levels vary? |
| [Diagnostic](DIAGNOSTIC.pbix) | Which measurements move together? |
| [Predictive](PREDICTIVE.pbix) | How do model estimates compare? |
| [Prescriptive](PRESCRIPTIVE.pbix) | What changes under alternative scenarios? |
| [Decisive](DECISIVE.pbix) | How can AQI thresholds guide decisions? |
