# Diabetes Prediction Research — XGBoost and Interaction Features

Research paper presented at the **2026 World Conference on Cognitive Computing and Generative AI (WCCG)**.

## Paper details

**Title:** A Robust XGBoost-Based Framework for Diabetes Prediction Using Interaction Features and Explainable Evaluation  
**Paper ID:** 2040  
**Conference:** 2026 World Conference on Cognitive Computing and Generative AI (WCCG)  
**Presentation:** Presented at the conference; presentation certificate received.

## Research overview

The manuscript describes a diabetes-classification pipeline using the PIMA Indians Diabetes dataset (768 records; 8 original predictors). The proposed workflow includes:

1. Replacing zero entries treated as clinically invalid in selected measurements with missing values.
2. Median imputation.
3. Four engineered interaction variables based on BMI, glucose, and age.
4. An 80/20 stratified train-test split.
5. Robust scaling and SMOTE applied to the training data.
6. Extra Trees-based feature selection.
7. XGBoost hyperparameter search using RandomizedSearchCV.
8. Probability-threshold selection and model evaluation.

The manuscript reports **78.57% test accuracy** and **0.8398 ROC-AUC**, with a reported threshold of **0.55**. It also describes confusion-matrix, ROC, precision-recall, calibration, learning-curve, feature-importance, permutation-importance, and SHAP analyses.

> These are results reported in the manuscript, not independently reproduced or clinically validated results. The PIMA dataset is a benchmark dataset, and this work should not be used as a medical diagnostic tool.

## Repository contents

The original submission archive is preserved as [2040.zip](./2040.zip). The archive contains:

- main.tex — IEEE-style LaTeX manuscript source
- README.txt — accompanying notes
- figures/calibration_curve.png
- figures/confusion_matrix.png
- figures/learning_curve.png
- figures/learning_curve_cv.png
- figures/model_accuracy_comparison.png
- figures/precision_recall_curve.png
- figures/roc_curve.png
- figures/shap_summary.png

The ZIP is retained unchanged as the original submission package. The individual files have not yet been extracted into the repository.

## Reproducibility

The current repository preserves the submission archive and its figures. The underlying experiment notebook or executable training code, dataset, dependency list, and run instructions are not currently provided as standalone repository files. Therefore, the reported metrics cannot yet be independently reproduced from this repository alone.

See [RESEARCH_REVIEW_NOTES.md](./RESEARCH_REVIEW_NOTES.md) for manuscript consistency and evaluation issues identified during review.

## Author

**Pavan Sai Kolnati**  
GitHub: [Pavansai-24](https://github.com/Pavansai-24)

---

*Academic research documentation only. Not intended for diagnosis or treatment decisions.*
