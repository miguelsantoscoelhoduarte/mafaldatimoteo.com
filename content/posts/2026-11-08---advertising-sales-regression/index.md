---
title: "Advertising Spend and Sales Prediction"
date: "2026-11-08T10:00:00.000Z"
template: "post"
draft: false
slug: "/posts/advertising-sales-regression"
category: "Machine Learning"
buttonLabel: "View Project"
tags:
  - "Python"
  - "scikit-learn"
  - "Regression"
  - "Matplotlib"
summary: "Can a quadratic model capture the relationship between advertising spend and sales better than a straight line?"
description: "Postgraduate coursework at IADE · Supervised learning"
---

## Project Overview

A coursework exercise exploring how monthly advertising investment relates to monthly retail sales using 30 observations.

## Approach

- Explored the relationship through scatter plots and identified a non-linear pattern.
- Split the data into 80% training and 20% testing sets.
- Trained simple linear regression and second-degree polynomial regression models with scikit-learn.
- Compared predictions using RMSE and R² and visualised fitted curves.

## Results

| Model | Test RMSE | Test R² |
| --- | ---: | ---: |
| Linear regression | 5.21 | 0.7327 |
| Polynomial regression (degree 2) | 2.67 | 0.9301 |

The polynomial model better captured the curvature of this dataset. A high-degree polynomial could overfit, and the small test set limits generalisation.

## Tools

Python · NumPy · scikit-learn · Matplotlib · Jupyter Notebook
