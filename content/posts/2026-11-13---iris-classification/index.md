---
title: "Iris Species Classification"
date: "2026-11-13T10:00:00.000Z"
template: "post"
draft: false
slug: "/posts/iris-classification"
category: "Machine Learning"
buttonLabel: "View Project"
tags:
  - "Python"
  - "scikit-learn"
  - "Classification"
  - "Decision Trees"
  - "Naive Bayes"
summary: "Comparing Gaussian Naive Bayes and Decision Trees on a classic multiclass classification problem."
description: "Postgraduate coursework at IADE · Supervised learning"
---

## Project Overview

This exercise used the Iris dataset (150 observations, four measurement features and three species) to compare two supervised classifiers.

## Approach

- Explored the distribution of species and visualised the measurement features.
- Created a stratified 75/25 training/test split.
- Trained Gaussian Naive Bayes and a depth-limited Decision Tree (maximum depth 3).
- Compared test accuracy, inspected classification errors and visualised the decision tree and feature importance.

## Results

| Model | Test accuracy |
| --- | ---: |
| Gaussian Naive Bayes | 92.11% |
| Decision Tree | 89.47% |

Naive Bayes performed slightly better on this specific split, while the tree offered an interpretable set of decisions. With just 38 test samples, the difference should not be treated as a definitive ranking.

## Tools

Python · NumPy · scikit-learn · Matplotlib · Jupyter Notebook
