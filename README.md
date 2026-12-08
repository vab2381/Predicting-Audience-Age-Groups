# Audience Age Group Classification

[Русская версия](README_RU.md) · [Russian notebook](audience_age_group_classification_RU.ipynb) · [English notebook](audience_age_group_classification_EN.ipynb)

## Business objective

The project classifies users into five age groups from aggregated activity data. Linear and nonlinear models are compared using **macro F1, with a target of at least 0.75**. Macro averaging weights each age group equally regardless of its size.

## Classification task

The task is multiclass classification from aggregated user features. Macro F1 averages the F1 scores of all five age groups with equal weights.

## Data and evaluation design

The starting user table contains **5,826 distinct users** across five age groups. The largest group, age 56 and over, contains **1,766 users**, or **30.31%** of the source population. Joined sources describe sessions, advertising activity, browsing depth, devices, and cloud-service usage. Each source is checked for key coverage and repeated records. Features are aggregated per user. Stratified cross-validation guides model selection, and the selected pipeline is checked on held-out data.

## Experiments

1. **Simple reference.** DummyClassifier always predicts the largest class. Its cross-validation macro F1 of about **0.093** shows the cost of ignoring the other groups.
2. **Linear models.** Logistic regression with alternative class weights and LinearSVC provide comparative benchmarks. The saved baseline logistic regression comparison reports macro F1 of about **0.819**.
3. **Nonlinear decision boundary.** Several SVC kernels and settings are compared. The polynomial model is selected on validation and then assessed on the test set. Error patterns are examined by age group.

## Held-out results

A **degree-two polynomial SVC** was selected. It uses a single preprocessing and classification pipeline, C = 1.0, and no extra class weights.

| Metric | Result |
| --- | ---: |
| Macro F1 | **0.886** |
| Macro precision | 0.889 |
| Macro recall | 0.883 |
| Per-group F1 | Approximately 0.78–0.95 |

The saved confusion matrix shows that most errors occur between neighboring age groups. The macro score summarizes the result, while per-group values reveal where performance falls.

The linked notebooks show saved results from the original run, including selected aggregate outputs.

![Confusion matrix on the test set](results.png)

## Interpretation

The features reflect activity on the services represented in the source. Other audiences may differ in class mix, source coverage, and behavioral signals. Any application requires separate performance checks across age groups, including those with less representation. Source user records and model files are excluded.

**Tools.** pandas, scikit-learn, category_encoders, Matplotlib, and joblib.

## Project materials

- [English notebook](audience_age_group_classification_EN.ipynb)
