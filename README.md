# Advertising Sales Prediction

A machine learning project that predicts sales from advertising budgets for TV, radio, and newspaper. The project compares regression models in a Jupyter notebook and uses the selected model in a Gradio interface.

## Project Overview

The dataset contains advertising budgets and sales figures for different markets. The model uses three input features:

- TV budget
- Radio budget
- Newspaper budget

The notebook selects the best model using five-fold cross-validation on the training data. In the recorded results, **Polynomial Regression (degree 2)** was selected.

## Model Results

| Model | Mean CV R² | Test R² | Test MAE | Test RMSE |
|---|---:|---:|---:|---:|
| Polynomial Regression (degree 2) | 0.9778 | 0.9869 | 0.5262 | 0.6426 |
| Ridge Regression | 0.8704 | 0.8991 | 1.4625 | 1.7844 |
| SGD Regression | 0.8703 | 0.8995 | 1.4618 | 1.7812 |
| Linear Regression | 0.8703 | 0.8994 | 1.4608 | 1.7816 |
| Lasso Regression | 0.8565 | 0.8760 | 1.5711 | 1.9784 |
| ElasticNet Regression | 0.8426 | 0.8549 | 1.6864 | 2.1401 |

The scores above are from the notebook run and its train/test split. Your results may differ if the data or model settings change.

## How the Model Works

The selected model is a scikit-learn Pipeline containing:

1. `StandardScaler` to scale the three input features.
2. `PolynomialFeatures(degree=2)` to create degree-two feature combinations.
3. `LinearRegression` to predict sales.

Because preprocessing is part of the pipeline, the Gradio app can pass the entered budgets directly to `best_model.predict()`.

## Project Files

```text
.
├── Advertising.csv
└── Linear Regression - corrected.ipynb
```

The notebook expects `Advertising.csv` in the same folder. It should include the columns `TV`, `radio`, `newspaper`, and `sales`. An extra `Unnamed: 0` index column is handled by the notebook.

## Installation

Create and activate a virtual environment, then install the packages:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install pandas numpy scikit-learn seaborn matplotlib statsmodels gradio
```

## Run the Notebook and Gradio App

Start Jupyter from the project folder:

```bash
jupyter notebook
```

Open `Linear Regression - corrected.ipynb` and run the notebook cells in order. Run the model comparison and best-model selection cells before running the Gradio cell. The Gradio cell uses the fitted `best_model` already in the notebook’s memory.

The app will print a local URL, usually:

```text
http://127.0.0.1:7860
```

Open that URL in your browser. Enter the TV, radio, and newspaper budgets in **thousands of dollars**. The prediction is shown in **thousands of units**.

## Notes

- Run the model-selection cells before the Gradio cell. If the notebook kernel is restarted, run the earlier cells again so `best_model` is defined.
- The model reports associations in this dataset; it does not establish that advertising caused sales to change.
