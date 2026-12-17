# Machine Learning-Based Agricultural Commodity Price Prediction and Market Volatility Analysis in Bangladesh

## Course Information

- Course: EEE436(1) – Introduction to Machine Learning
- Department: Electrical and Electronic Engineering
- Instructor: FMA

## Team Members

| Name | Student ID |
|---|---|
| MD Atik Shareya Shihab | 2023-3-80-007 |
| Raiyan Rongon Arnob | 2023-3-80-040 |
| Md. Shiam Razin Khan | 2023-3-80-090 |

## Problem Statement

This project investigates agricultural commodity price volatility in Bangladesh and evaluates machine learning models for next-day retail price prediction. The objective is to understand market price behavior and determine whether machine learning models can outperform a simple persistence benchmark.

## Dataset

The dataset contains 1,507 daily agricultural commodity price records collected between August 2024 and June 2025.

The five commodities are:

- Chickpea
- Cucumber
- Garlic
- Green Chilli
- Sweet Pumpkin

Dataset source: [Insert verified dataset publisher and source URL]

Working dataset: `Bangladesh_Agricultural_Commodities_ML_Processed.xlsx`

## Machine Learning Models

- Persistence Benchmark
- Linear Regression
- Random Forest
- XGBoost
- Support Vector Regression (SVR)

## Methodology

1. Data loading and cleaning
2. Exploratory data analysis
3. Market volatility analysis
4. Feature engineering
5. Chronological train-test splitting
6. Model training and hyperparameter tuning
7. Model evaluation
8. Error analysis and feature importance

## Main Results

| Model | Test MAE (BDT/kg) |
|---|---:|
| Persistence Benchmark | 1.038 |
| Linear Regression | 2.390 |
| Random Forest | 1.056 |
| XGBoost | 1.060 |
| SVR | 1.059 |

The persistence benchmark achieved the lowest overall test MAE. Although the tuned machine learning models performed similarly, none outperformed the persistence benchmark overall.

Green Chilli was identified as the most volatile commodity.

## Setup Instructions

Install Python and the required packages:

```bash
pip install -r requirements.txt
```

Place the dataset workbook inside the `data/` directory.

## How to Run

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Agri_Price_Prediction_Bangladesh.ipynb` and run all cells sequentially.

Alternatively, upload the notebook and attach the dataset in Kaggle.

## Reproducibility

- Random seed: 42
- Modelling records: 1,500
- Training records: 1,200 (80%)
- Testing records: 300 (20%)
- Training period: 9 August 2024 – 5 April 2025
- Testing period: 6 April 2025 – 4 June 2025
- Split strategy: Chronological
- Validation: Five expanding-window cross-validation folds
- Primary evaluation metric: Mean Absolute Error (MAE)

## Repository Structure

```text
├── README.md
├── Agri_Price_Prediction_Bangladesh.ipynb
├── requirements.txt
├── data/
└── results/
    ├── results_tables.xlsx
    ├── test_predictions.csv
    └── figures/
```

## Conclusion

Historical price data alone provides limited information for predicting sudden agricultural commodity price changes. Additional factors such as weather, transportation costs, supply conditions and seasonal demand may improve future forecasting performance.

This project was developed for academic purposes.
