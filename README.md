# Optimizing Detection Thresholds for Machine Learning-Based APT Detection

**Author:** Josh Enoch Maxwellson  
**Course:** IT 745 - Machine Learning in Cybersecurity

## Overview

This project examines how the decision threshold of machine-learning classifiers affects the detection of advanced persistent threat (APT) traffic. Logistic regression, random forest and XGBoost models are trained on the SCVIC-APT-2021 benchmark, and their thresholds are selected on validation data with five criteria (the 0.50 default, maximum F1-score, Youden's J, minimum expected cost and maximum recall under a false-positive-rate limit) and then evaluated on the held-out test set. The test set is not used to tune the models or select the thresholds.

**Research questions**

1. How do precision, recall, F1-score and false-positive rate change across thresholds?
2. Does a threshold that maximizes F1 on validation data improve test F1 compared with 0.50?
3. How do the selected thresholds vary across models and objectives, and how well does decision theory predict the cost-optimal threshold for class-weighted models?
4. Which flow features do the models rely on most?

## Dataset

SCVIC-APT-2021 (Liu et al., *IEEE Networking Letters*, 2022), available from IEEE DataPort:
https://ieee-dataport.org/node/9518 (DOI: 10.21227/g2z5-ep97)

The dataset files are not included in this submission because of their size. To run the notebooks, download the two CSV files and place them in a `Datasets` folder next to the notebooks, using these file names:

```
Datasets/SCVIC-APT-2021-Training.csv
Datasets/SCVIC-APT-2021-Testing.csv
```

## Folder structure

```
README.md
requirements.txt
main_run/                      Main experiment (67 features)
    01_data_exploration.ipynb
    02_train_models.ipynb
    03_threshold_experiment.ipynb
    04_feature_importance.ipynb
    results/                   Result tables (CSV)
    figures/                   Figures (PNG and PDF)
ablation_no_port/              Same experiment without destination port (66 features)
    01_data_exploration.ipynb
    02_train_models.ipynb
    03_threshold_experiment.ipynb
    04_feature_importance.ipynb
    results/
    figures/
```

All notebooks are submitted with their outputs, so the results can be read without running the code.

## Setup

Python 3.10 or later is recommended. Install the required packages with

```
pip install -r requirements.txt
```

## How to run

Run the notebooks in order, from the folder that contains them and the `Datasets` folder:

| Notebook | Purpose | Approx. run time |
|---|---|---|
| `01_data_exploration.ipynb` | Loads the data, defines the binary target, removes identifier, constant and time-encoding features, removes duplicate training rows and saves the cleaned data | 1 to 2 min |
| `02_train_models.ipynb` | Tunes and trains the three models over five random seeds and saves validation and test scores | 20 to 60 min |
| `03_threshold_experiment.ipynb` | Threshold sweep, the five selection criteria, test evaluation, bootstrap confidence intervals, McNemar tests, cost and calibration analysis, figures | 2 to 5 min |
| `04_feature_importance.ipynb` | Permutation importance and agreement between models | 5 to 15 min |

Each notebook reads the files saved by the previous one, so they must be run in sequence. Notebook 02 should finish completely before Notebook 03 is started.

**Main run and ablation.** The two folders contain the same code. The only difference is one setting in the first code cell of `01_data_exploration.ipynb`:

```python
EXCLUDE_DST_PORT = False   # main run
EXCLUDE_DST_PORT = True    # ablation without destination port
```

The copy of Notebook 01 in `main_run/` was executed before this switch was added. It keeps destination port, which is equivalent to `EXCLUDE_DST_PORT = False`, and produces the same 67 features and 206,610 training flows.

In both runs, duplicate rows are identified on the full feature set, so the two experiments use exactly the same training flows and differ only in whether destination port is available to the models.

## Preprocessing decisions

- Identifier fields (flow ID, source and destination IP, timestamp, source port) are removed so that the models cannot learn host identities specific to the testbed.
- The `Idle` features are removed. `Idle Mean`, `Idle Max` and `Idle Min` contain absolute clock values (about 10^15 microseconds since 1970), with medians in December 2015 for normal flows and October 2020 for attack flows. `Idle Std` is computed from the same values and is removed with them.
- Exact duplicate rows are removed from the training file. The official test file is kept unchanged, and the main results are also reported for the test flows that do not occur in the training file.
- Missing values are imputed with training-set medians inside each model pipeline.

## Main results

| | Logistic Regression | Random Forest | XGBoost |
|---|---|---|---|
| Test average precision, AP (with / without port) | 0.956 / 0.965 | 0.999 / 0.993 | 0.999 / 0.995 |
| F1-optimal threshold (with / without port) | 0.97 / 0.98 | 0.37 / 0.56 | 0.56 / 0.88 |
| Change in test F1 vs. 0.50 (with port) | +0.047 on average (95% CI above 0 in all 5 seeds) | +0.001 (n.s.) | -0.003 (n.s.) |

- For logistic regression, the F1-optimal threshold improved test F1 by 0.047 on average (bootstrap interval above zero in all five seeds) and reduced false alerts by about 69%, while recall fell from 0.971 to 0.929.
- For the tree ensembles, the F1-optimal threshold gave no reliable improvement while the port was available. In the exploratory run without the port, the XGBoost threshold moved to 0.88 and varied less across seeds.
- The F1-optimal and equal-cost (c = 1) thresholds coincided in 14 of 15 model-seed runs. Youden's J matched the minimum-cost threshold at c = 50, the grid value closest to N/P = 47. Under idealized calibration assumptions, 47 is also the cost ratio associated with the 0.50 default of a class-weighted model. Logistic regression broadly followed this benchmark, and the tree ensembles did not.
- The tree ensembles relied heavily on destination port. About 93% of APT training flows used non-standard ports (4455 to 4499, 5500, 6200) that rarely or never occur in normal traffic.

Detailed tables are in each `results/` folder (`table_main_results.csv`, `table_rq2.csv`, `table_threshold_free.csv`, `table_top_features.csv` and others).

## Reproducibility

Random seeds 0 to 4 are fixed throughout. Generated files that are not included (`data/processed/`, `results/scores.pkl`, `results/models/`) are recreated when the notebooks are run.

## Selected hyperparameters (main run)

Tuned by stratified 3-fold cross-validation on average precision (see Notebook 02).

| Seed | Model | Selected values | CV AP |
|---|---|---|---|
| 0 | Logistic Regression | C = 1 | 0.9615 |
| 0 | Random Forest | max_depth = 20, max_features = 0.3, min_samples_leaf = 5 | 0.9969 |
| 0 | XGBoost | learning_rate = 0.05, max_depth = 4, min_child_weight = 1 | 0.9979 |
| 1 | Logistic Regression | C = 10 | 0.9627 |
| 1 | Random Forest | max_depth = None, max_features = sqrt, min_samples_leaf = 1 | 0.9975 |
| 1 | XGBoost | learning_rate = 0.1, max_depth = 4, min_child_weight = 5 | 0.9983 |
| 2 | Logistic Regression | C = 10 | 0.9672 |
| 2 | Random Forest | max_depth = 20, max_features = 0.3, min_samples_leaf = 1 | 0.9982 |
| 2 | XGBoost | learning_rate = 0.05, max_depth = 4, min_child_weight = 1 | 0.9993 |
| 3 | Logistic Regression | C = 10 | 0.9622 |
| 3 | Random Forest | max_depth = None, max_features = 0.3, min_samples_leaf = 1 | 0.9968 |
| 3 | XGBoost | learning_rate = 0.05, max_depth = 4, min_child_weight = 5 | 0.9990 |
| 4 | Logistic Regression | C = 10 | 0.9628 |
| 4 | Random Forest | max_depth = 20, max_features = 0.3, min_samples_leaf = 5 | 0.9975 |
| 4 | XGBoost | learning_rate = 0.1, max_depth = 4, min_child_weight = 1 | 0.9989 |

## Software versions

Python 3.14.7, pandas 3.0.5, scikit-learn 1.9.1, XGBoost 3.4.1.

To print the versions, run this in a notebook cell:

```python
import sys, pandas, sklearn, xgboost
print(sys.version.split()[0], pandas.__version__, sklearn.__version__, xgboost.__version__)
```
