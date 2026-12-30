<a id="top"></a>

<div align="center">

# Car Price Prediction

**Estimating used Ford car prices with linear regression**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

[View notebook](model/car-price-prediction.ipynb) · [View dataset](dataset/ford.csv) · [Report a bug](https://github.com/abhiblock-96/car-price-prediction/issues)

</div>

## Overview

A regression project covering data cleaning, exploratory analysis, encoding, scaling, training and evaluation.

## Dataset

17,966 Ford car records, or 17,812 after removing 154 duplicates.

| Column | Description |
|---|---|
| `model` | Car model |
| `year` | Registration year |
| `price` | Price (target) |
| `transmission` | Transmission type |
| `mileage` | Distance driven |
| `fuelType` | Fuel type |
| `tax` | Road tax |
| `mpg` | Miles per gallon |
| `engineSize` | Engine size in litres |

## Workflow

```mermaid
flowchart LR
    A[Load data] --> B[Remove duplicates] --> C[Explore] --> D[One-hot encode] --> E[Scale] --> F[Train] --> G[Evaluate]
```

## Results

Linear regression with an 80/20 train-test split (`random_state=42`):

| Metric | Value |
|---|---|
| R² | 0.819 |
| MAE | 1,361 |
| RMSE | 2,015 |

## Getting Started

```bash
git clone https://github.com/abhiblock-96/car-price-prediction.git
cd car-price-prediction
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install numpy pandas matplotlib seaborn scikit-learn jupyter ydata-profiling
cd model
jupyter notebook car-price-prediction.ipynb
```

## Project Structure

```text
car-price-prediction/
├── dataset/ford.csv
├── model/car-price-prediction.ipynb
├── report/report.html      # data profiling report
└── requirements.txt
```

## Limitations

- Covers Ford cars only.
- The scaler is fitted before the train-test split, which leaks test data into preprocessing.

## Roadmap

- [ ] Fix the scaling data leakage
- [ ] Cross-validation
- [ ] Comparison with Ridge and Random Forest

## Author

Abhishek Maurya ([@abhiblock-96](https://github.com/abhiblock-96))
