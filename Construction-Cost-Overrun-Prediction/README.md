create a short description for github commit for this:

Construction Project Cost Overrun Prediction Using Machine Learning

This project presents a machine learning–based approach for predicting construction project cost overruns using project characteristics, planning information, financial variables, construction-related indicators, and project risk factors.

### Dataset

Dataset : `construction_integrated_dataset_100k_v2.csv`

The dataset contains 100,000 construction project records and 24 variables. It is a synthetic dataset obtained from Zenodo and distributed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

Target Variable : `Cost_Overrun`

### Project Structure

The project is divided into five stages:

- `01_data_understanding`
- `02_data_quality_validation`
- `03_exploratory_data_analysis`
- `04_data_preprocessing`
- `05_model_building_and_evaluation`

### Data Understanding & Validation

The dataset contains 100,000 unique project records with project type, structure type, contract type, planned cost, planned duration, labour, equipment, change orders, defects, accidents, risk and other construction-related variables.

The target variable `Cost_Overrun` was independently verified using:

`(Actual_Cost - Planned_Cost) / Planned_Cost`

Business-rule validation checks identified no confirmed data errors.

### Exploratory Data Analysis

The analysis examined project characteristics, cost-overrun distributions, categorical variables, numerical variables, correlations, outliers and prediction-related relationships.

Important factors associated with cost overrun included:

- Schedule Delay
- Change Cost Ratio
- Change Order Count
- Accident Count
- Defect Count
- Risk Level

### Feature Selection & Preprocessing

Two prediction scenarios were developed:

**Pre-construction Prediction**

Uses seven initial project and planning variables:

`Project_Type`, `Area`, `Floor_Count`, `Structure_Type`, `Contract_Type`, `Planned_Cost`, `Planned_Duration`

**Mid-construction Proxy Prediction**

Uses the initial features together with construction-related indicators such as change orders, defects, accidents, labour, equipment and resource utilization.

Log transformations, one-hot encoding and reproducible preprocessing pipelines were used for numerical and categorical variables.

### Machine Learning Models

The following regression models were evaluated:

- Dummy Regressor
- Linear Regression
- Ridge Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost

Hyperparameter tuning was performed using `RandomizedSearchCV` with 5-fold cross-validation.

Final models:

**Pre-construction:** Linear Regression

**Mid-construction Proxy:** Tuned Gradient Boosting Regressor

### Model Performance

**Pre-construction — Linear Regression**

MAE : 6.72%

RMSE : 8.37%

R² : 0.310

**Mid-construction Proxy — Gradient Boosting**

MAE : 3.81%

RMSE : 4.78%

R² : 0.774

### Prediction Analysis

The mid-construction proxy model achieved substantially better predictive performance than the pre-construction model.

Actual vs Predicted correlation:

- Pre-construction: Pearson 0.5567
- Mid-construction Proxy: Pearson 0.8800

The models were additionally evaluated using residual analysis, prediction error by project type, overrun severity, correlation analysis and calibration analysis.

### Overall Framework

**Pre-construction prediction** → Project characteristics + Planning variables → Cost Overrun Prediction

**Mid-construction proxy prediction** → Initial project variables + Construction indicators → Improved Cost Overrun Prediction

The project demonstrates how machine learning can be used to support construction cost-risk assessment and early identification of projects with potential cost overruns.

### Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Jupyter Notebook and Machine Learning.

### Limitation

The dataset is synthetic and does not contain verified timestamps or project-completion milestones. Therefore, the mid-construction model is treated as an experimental proxy rather than a validated prediction specifically at 50% project completion.

### Code Structure

```text
01_data_understanding/
02_data_quality_validation/
03_exploratory_data_analysis/
04_data_preprocessing/
05_model_building_and_evaluation/
```
