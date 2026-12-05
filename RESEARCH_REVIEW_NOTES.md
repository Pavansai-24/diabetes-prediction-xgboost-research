# Research Manuscript Review Notes

These notes are based on a review of the supplied main.tex source. They identify issues to verify against the original experiment notebook before making stronger claims about the implementation or results.

## 1. Model naming conflict

- The abstract says the final classifier is **Extra Trees**.
- The methodology, results, tables, figures, and conclusion describe **XGBoost** as the final classifier, with Extra Trees used for feature selection.
- The abstract should be corrected to consistently describe Extra Trees as the feature-selection model and XGBoost as the final classifier, if that matches the actual notebook.

## 2. Threshold selection and test-set leakage

The manuscript says the threshold from 0.30 to 0.70 was selected because it maximized **test accuracy**. If the held-out test set was used to choose the threshold, the test set is no longer an untouched final evaluation set and the reported optimized-threshold accuracy may be optimistic.

Recommended verification/fix:
- Select the threshold using a validation set or out-of-fold predictions from the training data.
- Keep the test set untouched until the final evaluation.
- Recalculate the reported test metrics after fixing the evaluation procedure.

## 3. Preprocessing and cross-validation leakage

The manuscript describes scaling, SMOTE, and Extra Trees feature selection before RandomizedSearchCV. Verify that these operations are fitted independently inside each cross-validation training fold, ideally using an imbalanced-learn pipeline. If they were applied to the full training partition before cross-validation, the cross-validation scores may be optimistic.

## 4. Interaction-feature naming

Four engineered features are defined:
- BMI × Glucose
- Age × Glucose
- BMI × Age
- (Glucose × BMI) / (Age + 1)

However, the selected-feature list and importance table refer to **Glucose–BMI–Age**, which does not exactly match the fourth formula's name. Confirm the actual notebook column name and use it consistently in the equations, tables, plots, and text.

## 5. SMOTE sample-count description

The manuscript reports 614 training records before SMOTE and 800 records after SMOTE, with 400 samples per class. Verify these figures against the actual train split and resampling output.

## 6. Learning-curve description

The text calls the cross-validation learning curve a “leave-one-out curve.” Confirm the actual cross-validation strategy used to generate the plot and correct the description if it was not Leave-One-Out cross-validation.

## 7. References and citation completeness

- Verify the bibliographic details and availability of every cited work.
- The bibliography includes entries that are not cited in the body (for example, liver2023, ckdml2026, and chronicnet2024). Cite them where relevant or remove unused entries.
- Check that the base-paper metrics and reference details match the cited source.

## 8. Reproducibility materials

For a reproducible public repository, consider adding (when permitted):
- The experiment notebook or source training script
- Dataset source and access instructions (do not upload restricted data)
- A dependency file such as requirements.txt
- Clear run instructions
- A description of the exact train/validation/test protocol

## Important

These are review findings and verification tasks, not proof that the original experiment is invalid. Check each point against the actual notebook and submission records before changing scientific claims or reported results.
