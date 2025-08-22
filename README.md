# Crime Data Analysis

Cleaning and analysis of California crime data from 2020 to present. The project focuses on data quality, exploratory analysis, and a first-pass look at forecasting crime levels.

## Project Structure
- `crimeDataAnalysis.ipynb` – main notebook (data cleaning, EDA, basic modeling)
- `Project_Report.pdf` – concise report of findings
- `requirements.txt` – Python dependencies
- `.gitignore` – ignore rules for a clean repo
- `LICENSE` – MIT license

## Highlights
- ~980k rows, 28 columns (dates, times, victim, location fields)【9†files_uploaded_in_conversation】
- Descriptive EDA: year/month trends, top crime types (vehicle theft is highest), hotspots (Wilshire, Central), weekday/weekend differences【9†files_uploaded_in_conversation】
- Baseline forecasting attempt; future work suggests Poisson GLM or Prophet with logistic growth to avoid negative counts【9†files_uploaded_in_conversation】

## Setup
```bash
# create and activate a virtual environment (optional but recommended)
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

## Usage
Open the notebook and run cells in order:
```text
crimeDataAnalysis.ipynb
```

## Notes
- Data source details are documented in the notebook.
- Plots are generated inline; export as needed for reports.

## License
MIT — see `LICENSE` for details.

---
**Author:** Harish Padmanabhan
