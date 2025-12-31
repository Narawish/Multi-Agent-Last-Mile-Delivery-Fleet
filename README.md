# Introduction

Standard routing engines often rely on static distance/speed calculations. In urban environments, this leads to significant errors during rush hours or adverse weather. This project uses Gradient Boosted Decision Trees (XGBoost) to model non-linear traffic patterns.

# Tech Stack

- Language: Python 3.12+
- Package manager: uv
- Modelling: XGBoost, Scikit-Learn
- Data Processing: Pandas

# Performance

Mean Absolute Error (MAE) of Estimated Time of Arrival (ETA) in seconds
|Features \ Model |XGBoost |Linear Regression|Random Forest|
|---|:---:|:---:|:---:|
|Distance-only |- |- |- |
|Distance + Temporal|259.7796 |279.2906 |- |

Root Mean Squared Error (RMSE) of Estimated Time of Arrival (ETA) in seconds
|Features \ Model |XGBoost |Linear Regression|Random Forest|
|---|:---:|:---:|:---:|
|Distance-only |- |- |- |
|Distance + Temporal| |368.2247 | |

# Quickstart

1. clone project

```bash
    git clone https://github.com/Narawish/Multi-Agent-Last-Mile-Delivery-Fleet.git
```

2. install uv

```bash
    curl -LsSf https://astral.sh/uv/install.sh | sh
```

3. sync the project

```bash
    uv sync
```
