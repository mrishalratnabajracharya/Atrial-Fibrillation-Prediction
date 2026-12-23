# Predicting atrial fibrillation after heart attack

*A learning project and research prototype. Not for clinical use.*

## Question
Can atrial fibrillation (AF) after myocardial infarction be predicted at hospital admission, and does information from the first 72 hours improve the prediction?

## Data
[UCI Myocardial Infarction Complications](https://archive.ics.uci.edu/dataset/579/myocardial+infarction+complications): 1,700 patients from a hospital in Krasnoyarsk, Russia (1992–1995).

After removing patients with AF recorded on the admission ECG: **1,587 patients, 139 AF cases (about 9%)**.

## Method
- Removed two columns with over 95% missing values; filled other gaps with the training-data median.
- Excluded later treatments and symptoms from the admission model.
- Compared logistic regression and random forest.
- 75% training and 25% test split, with 5-fold cross-validation on the training data.

## Results
| Time point | Model | CV AUROC | Test AUROC | PR-AUC | Brier |
|---|---|---|---|---|---|
| Admission | Logistic regression | 0.68 | 0.68 | 0.24 | 0.078 |
| Admission | Random forest | 0.67 | 0.64 | 0.15 | 0.079 |
| 72 hours | Logistic regression | 0.67 | 0.70 | 0.27 | 0.078 |
| 72 hours | Random forest | 0.67 | 0.66 | 0.19 | 0.078 |

The models showed modest discrimination. 72-hour information did not clearly improve performance.

Brier scores were only slightly better than giving every patient the average AF risk (about 0.080), so the predicted probabilities add limited value.
## Calibration (admission, logistic regression)
![Calibration](calibration.png)

Reasonable for most patients, but risk was overestimated in the highest-risk group.

## Top predictors (admission, logistic regression)
![Top predictors](top_predictors.png)

A history of AF, age and history of exertional angina ranked highest. These are associations, not causes.

## A leakage problem and its correction
An early version included patients whose admission ECG already showed AF episodes. This leaked information about the outcome, so I removed them and reran the analysis. The test data had already been viewed once, so the final test scores should be read with caution.

## Limitations
- Heart attack patients, not cardiac surgery patients.
- Old data from one hospital, with no external validation.
- Small test set (about 35 AF cases), so estimates are uncertain.
- Some AF may have started before 72 hours, so the 72-hour model is not a clean forecast.

## Next step
Validate the approach on Dutch cardiac surgery data, with approved access.

*Built with guidance from an AI assistant.*
