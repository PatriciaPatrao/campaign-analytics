# Campaign Analytics

A data analytics project focused on campaign performance, participant engagement, data quality and financial performance analysis.

This project uses synthetic datasets to explore campaign-related data, perform data cleaning, validate data consistency and analyse financial performance.

## Project Objectives

- Explore campaign, participant and performance datasets.
- Identify and handle duplicate records and missing values.
- Validate data integrity and consistency.
- Analyse campaign performance metrics.
- Explore financial performance using simulated financial data.
- Build a reproducible Python-based data analysis workflow.

## Project Structure

```text
campaign-analytics/
├── data/
│   ├── raw/
│   │   ├── campaigns.csv
│   │   ├── participants.csv
│   │   └── performance.csv
│   ├── processed/
│   │   ├── campaigns_clean.csv
│   │   ├── participants_clean.csv
│   │   └── performance_clean.csv
│   └── simulated/
│       └── financial_metrics.csv
├── notebooks/
│   └── 01_exploratory_data_analysis.ipynb
├── reports/
├── src/
├── tests/
├── .gitignore
├── README.md
└── requirements.txt
```

## Technologies

- Python 3.12
- Pandas
- NumPy
- Matplotlib
- Seaborn
- JupyterLab
- Pytest

## Datasets

All datasets used in this project are synthetic and were created for analytical and educational purposes.

| Dataset | Initial Records | Processed Records |
|---|---:|---:|
| Campaigns | 1,200 | 1,200 |
| Participants | 12,313 | 12,295 |
| Performance | 14,463 | 14,451 |
| Financial Metrics | 1,200 | 1,200 |

The financial metrics dataset contains simulated financial information and should not be interpreted as actual business results.

## Data Cleaning and Validation

The initial data preparation included:

- Removal of duplicate records.
- Identification of missing values.
- Validation of campaign references.
- Validation of date ranges.
- Validation of performance metrics.
- Checks for infinite numerical values.

### Data Quality Results

| Dataset | Duplicates Removed | Missing Values |
|---|---:|---:|
| Campaigns | 0 | 0 |
| Participants | 18 | 35 (`status`) |
| Performance | 12 | 20 (`clicks`) |

Additional validation checks identified:

- 0 invalid campaign IDs.
- 0 invalid date ranges.
- 0 invalid performance metrics.
- 0 infinite numerical values.

Missing values were identified and documented during the data quality assessment.

## Financial Performance Analysis

A simulated financial dataset was created to explore campaign profitability.

Initial analysis results:

- **Total campaigns analysed:** 1,200
- **Profitable campaigns:** 468 (39%)
- **Loss-making campaigns:** 732 (61%)

These results are based exclusively on simulated financial data.

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/PatriciaPatrao/campaign-analytics.git
cd campaign-analytics
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
source .venv/Scripts/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

Open the notebook:

`notebooks/01_exploratory_data_analysis.ipynb`

## Project Status

The project is under development. Data preparation and initial exploratory analysis have been completed. Further analysis, reporting and automated testing may be added as the project evolves.

## Data Disclaimer

All datasets included in this repository are synthetic. They do not represent real participants, customers, campaigns or financial transactions.