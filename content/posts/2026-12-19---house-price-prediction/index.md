---
title: "House Price Prediction with Regularised Regression"
date: "2026-12-19T10:00:00.000Z"
template: "post"
draft: false
slug: "/posts/house-price-prediction"
category: "Machine Learning"
buttonLabel: "View Project"
tags:
  - "Python"
  - "pandas"
  - "scikit-learn"
  - "Regression"
  - "Regularisation"
summary: "Comparing Linear, Ridge and Lasso regression to estimate property sale prices and examine generalisation."
description: "Postgraduate project at IADE · Predictive modelling"
---

## Project Overview

This project analysed a dataset of 1,460 properties with 79 descriptive features to explore price drivers and compare regression models.

## Approach

- Explored distributions, correlations, missing values and potential outliers.
- Imputed missing values according to variable meaning, encoded categorical features and scaled explanatory variables.
- Compared Linear, Ridge (L2) and Lasso (L1) regression, using cross-validation and GridSearchCV for regularisation parameters.
- Assessed train/test RMSE and R², coefficient behaviour and residual patterns.

## Results

| Model | Test RMSE | Test R² |
| --- | ---: | ---: |
| Linear | 63,693.28 | 0.37 |
| Ridge | 39,359.83 | 0.76 |
| Lasso | 55,295.99 | 0.52 |

Ridge produced the lowest test error and strongest test R² in the notebook. The results are exploratory; a future iteration should fit all preprocessing steps within each training fold using a pipeline, and evaluate on an independent holdout.

## Tools

Python · pandas · NumPy · Seaborn · Matplotlib · scikit-learn · GridSearchCV · Jupyter Notebook
