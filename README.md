# Titanic – Survival Prediction

Predicting which passengers survived the Titanic disaster ([Kaggle competition](https://www.kaggle.com/competitions/titanic)).

## Approach
- Exploratory analysis of survival by sex, class and age
- Feature engineering: passenger titles, family size, cabin presence, age imputation by title
- Compared Random Forest vs Gradient Boosting with 5-fold cross-validation

## Results
| Version | Model | Kaggle score |
|---|---|---|
| v1 | Random Forest (4 basic features) | 0.77X |
| v2 | Gradient Boosting + engineered features | 0.7XX |

## Tools
Python · pandas · scikit-learn · seaborn

📓 [View the notebook on Kaggle](YOUR_KAGGLE_NOTEBOOK_LINK)
