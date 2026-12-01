# LA Crime Analysis

A notebook that cleans and explores Los Angeles crime records from 2020 onward. It ends with a Prophet model that forecasts daily crime counts.

## How it works

**Inspection.** The dataset has 982,638 rows and 28 columns. The columns cover report and occurrence dates, area, crime codes, victim age, sex, and descent, premises, weapon, case status, address, and coordinates.

**Cleaning.** The notebook treats values like `NA`, `n/a`, and `0` as missing and drops rows that are completely empty. It finds no duplicate rows. Report and occurrence dates become real dates, and occurrence time becomes `HH:MM`. Victim ages of zero or below are set to missing. Six numeric columns are standardized and then scaled to the 0 to 1 range.

**Exploration.** The notebook plots crime counts by year and by month. It finds the 10 most common crime types and tracks the most common one over time. It compares areas and the 10 busiest addresses. It also plots the top 5 crime types by day of the week.

`VEHICLE - STOLEN` is the most common crime type with 110,804 records, followed by `BATTERY - SIMPLE ASSAULT` with 74,688. The report names Wilshire and Central as areas with higher crime. It also finds that Friday and Saturday see more of the top crimes, and that January is the peak month.

**Forecast.** Prophet is fit on daily crime counts and asked to forecast 365 days ahead. The report notes that the forecast keeps falling and drops below zero by 2025 to 2026. Prophet's default trend is not bounded at zero, so that part of the forecast is not a real prediction.

The notebook's task list also asks about economic factors. The dataset has no economic data, so that question is left open.

## Tech

- Python, pandas, and NumPy
- scikit-learn for scaling
- Prophet for the forecast
- matplotlib and seaborn for the charts

## Data

The data file is not in this repo. The notebook reads it from `Crime_Data_from_2020_to_Present.csv` in the same folder.

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate        # on macOS or Linux use source .venv/bin/activate
pip install -r requirements.txt
```

Open `crimeDataAnalysis.ipynb` in Jupyter or VS Code and run the cells in order.

## Project structure

```
crimeDataAnalysis.ipynb   Inspection, cleaning, exploration, and the forecast
Project_Report.pdf        Final written report
requirements.txt
LICENSE                   MIT
```
