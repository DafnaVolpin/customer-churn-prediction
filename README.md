# Customer churn prediction

Customer Churn Prediction – Machine Learning Project | Bar-Ilan University

Predicts which customers of a subscription service will churn, using 100,000 customer records with demographics, usage, billing, support, and feedback data.

Project structure based on [Cookiecutter Data Science](https://drivendata.github.io/cookiecutter-data-science/).

## Project layout

```
├── .env.example       <- Template for the environment variables file (copy to `.env`, do not commit `.env`)
├── .gitignore         <- Files and directories Git should ignore
├── requirements.txt   <- Requirements file to reproduce the analysis environment
├── README.md          <- Main README for developers using this project.
|
├── data               <- Data files for the project.
|
├── models             <- Trained and serialized models, model predictions, or model summaries
|
├── notebooks          <- Jupyter notebooks. The naming convention is a number (for ordering),
│                         the creator's initials, and a short description separated by `-`, for example
│                         `01-dv-eda`.
│
|   └──src             <- Source code for use in this project.
|      │
|      ├── __init__.py <- Makes this a Python module
|      ├── config.py   <- Basic project settings
|      └── plots.py    <- Scripts for exploratory and results-oriented visualizations
|
├── references         <- Data dictionaries, manuals, and other explanatory material.
|
├── reports            <- Analyses exported as HTML, PDF, LaTeX, and similar formats.
│   └── images         <- Charts and figures generated for use in reports
```

## Notebooks

1. `notebooks/01-dv-eda.ipynb`: exploratory data analysis, statistical tests, and business visualizations.
2. `notebooks/02-dv-preprocessing-and-modeling.ipynb`: preprocessing, baseline and advanced models, tuning, and evaluation.

The data dictionary is in `references/01_data_dictionary.md`.

## Environment setup

1. Clone the repository.

    ```bash
    git clone https://github.com/DafnaVolpin/customer-churn-prediction.git
    cd customer-churn-prediction
    ```

2. Create a virtual environment and install the dependencies.

    ```bash
    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    ```

3. Open the notebooks from the `notebooks/` folder so `from src.config import ...` works. File and directory paths are set in `notebooks/src/config.py`.
