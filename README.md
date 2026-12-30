# AI/ML Job Salary Prediction Model

A machine learning project predicting salaries in the AI/ML job market using 
a global dataset of job listings and compensation data.

## Overview

Built on the Global AI Job Market & Salary Trends 2025 dataset from Kaggle, 
this project predicts salaries based on features like job title, experience 
level, employment type, company size, and location. It's a practical 
regression problem directly relevant to the tech industry.

## Evaluation

The [notebook](Final.ipynb) predicts `log1p(salary_usd)`. MAE and RMSE below are in log units, not dollars. The table uses the saved test results.

| Model | Test R² | MAE | RMSE |
| --- | ---: | ---: | ---: |
| Random Forest | 0.9013 | 0.1288 | 0.1557 |
| Tuned Random Forest | 0.9090 | 0.1245 | 0.1496 |
| XGBoost | 0.9093 | 0.1249 | 0.1493 |
| Tuned XGBoost | **0.9194** | **0.1193** | **0.1408** |

![Test error comparison for four salary regressors](docs/errors.png)

Tuning XGBoost reduced test MAE by about 4.5% relative to the untuned model. These results describe this dataset and split. A new job market or different mix of roles could change the error.

## Features Used

- Job title and role category
- Experience level (Entry / Mid / Senior / Executive)
- Employment type (Full-time, Part-time, Contract, Freelance)
- Remote work ratio
- Company location and size
- Employee residence

## Tech Stack

- Python, Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-Learn

## Dataset

Kaggle — Global AI Job Market and Salary Trends 2025  
🔗 https://www.kaggle.com/datasets/bismasajjad/global-ai-job-market-and-salary-trends-2025/data

## Setup

```bash
git clone https://github.com/Prasidda14/Salary-Prediction
cd Salary-Prediction
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
jupyter notebook Final.ipynb
```

## Author

**Prasidda Khadka** · [LinkedIn](https://www.linkedin.com/in/prasidda-khadka/) · [GitHub](https://github.com/Prasidda14)
