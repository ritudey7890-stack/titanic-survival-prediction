# Titanic Survival Prediction

Predict whether a passenger survived the Titanic using machine learning.

## Results
- Baseline (Logistic Regression): 78.8% CV accuracy
- Improved (Random Forest + feature engineering + tuning): 83.4% CV accuracy

## What I did
1. Explored the data (missing values, survival by sex and class)
2. Built a baseline model using a scikit-learn Pipeline
3. Added new features: Title, FamilySize, IsAlone, HasCabin
4. Tuned a Random Forest with GridSearchCV
5. Saved the model with joblib and created a submission file

## Tools
Python, pandas, scikit-learn, joblib

## Notebook
See `titanic_survival.ipynb` in this repository.
