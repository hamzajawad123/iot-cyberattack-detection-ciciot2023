# Multiclass Cyberattack Detection in IoT Networks (CICIoT2023, 34 classes)

Course project for NS312 Information Security, University of Central Punjab.
Authors: Muhammad Ahmad, Hamza Jawad, Sumain Ahmad.

This repository holds the code and the saved results of a leakage-free comparison of four tree-based classifiers
(Decision Tree, Random Forest, XGBoost, LightGBM) for 34-class attack detection on the CICIoT2023 CSV file from Kaggle,
with Optuna tuning, 5-fold cross-validation, bootstrap confidence intervals, SHAP and an AES-256-GCM secure-pipeline test.

## Code Availability

The whole experiment is one Google Colab notebook:

- Notebook: [IoT_Intrusion_Detection_Colab_v2_2.ipynb](https://github.com/hamzajawad123/iot-cyberattack-detection-ciciot2023/blob/main/IoT_Intrusion_Detection_Colab_v2_2.ipynb)
- Open in Colab: [IoT_Intrusion_Detection_Colab_v2_2.ipynb](https://colab.research.google.com/github/hamzajawad123/iot-cyberattack-detection-ciciot2023/blob/main/IoT_Intrusion_Detection_Colab_v2_2.ipynb)
- Repository: https://github.com/hamzajawad123/iot-cyberattack-detection-ciciot2023

The notebook runs the complete pipeline: data loading and checks, exploratory analysis, preprocessing, partitioning, ablation,
Optuna tuning, cross-validated evaluation, learning curves, bootstrap statistics, SHAP analysis, saving of candidate models, peak-memory
measurement, explanations of single predictions, the AES-GCM pipeline test and the export of all results. The copy in this repository is
the executed notebook with all outputs. The random seed is 42, every finished stage is saved so an interrupted run can resume, and
`QUICK_RUN = True` tests the whole pipeline on a small sample in about 10-15 minutes. The notebook stops if the input file does not have
1,048,575 rows or the recorded SHA-256 digest.

**Execution history.** The ablation, tuning and cross-validation stages were computed in an earlier Colab session, in which LightGBM used
its GPU (OpenCL) build. The executed notebook in this repository is the final session: it loaded those stages from the saved checkpoints and
ran the add-on stage and the AES test with LightGBM forced to the CPU (`lgb_device = "cpu"` in the hardware cell). A CPU refit of the fold-0
LightGBM model reproduced 99.86% of the GPU-run predictions.

### How to run

1. Download `IoT_Intrusion.csv` from the Kaggle dataset (link below) without opening it in Excel, and put it in the root of your Google Drive.
2. Open the notebook in Colab (link above), choose **Runtime > Change runtime type > T4 GPU**.
3. Run it first with `QUICK_RUN = True`, then set `QUICK_RUN = False` and run all cells. A full run from scratch takes about 6-8 hours.
4. If Colab disconnects, reopen the notebook and run all cells again: finished work is loaded from the Drive folder `iot_ids_v2`.

The AES keys are generated at run time and are deliberately not stored.

## Data Availability

- Dataset file: `IoT_Intrusion.csv` from https://www.kaggle.com/datasets/subhajournal/iotintrusion
- Original collection: https://www.unb.ca/cic/datasets/iotdataset-2023.html
- Rows in the downloaded file: 1,048,575 (the Kaggle page text states 1,191,264). The file is analysed exactly as downloaded.
- SHA-256 of the file: `8b87e17e99ce8ce7274c2c21c321a83e55e26e6f96a9b2c16875a953e0084ba7`
- Terms: the Canadian Institute for Cybersecurity states that its datasets may be redistributed, republished and mirrored in any form,
  provided that any use or redistribution cites the dataset and its research paper (https://www.unb.ca/cic/datasets/index.html).
  Please cite: E. C. P. Neto et al., "CICIoT2023: A real-time dataset and benchmark for large-scale attacks in IoT environment,"
  Sensors, vol. 23, no. 13, Art. no. 5941, 2023. The licence of the Kaggle copy was not verified; the CSV is not redistributed here.

## Repository contents

| Path | Content |
|---|---|
| `IoT_Intrusion_Detection_Colab_v2_2.ipynb` | Executed notebook with all outputs |
| `results/results.json` | All numbers used in the paper |
| `results/tables/*.csv` | Result tables |
| `results/figures/*.png` | Figures |
| `results/label_mapping.json`, `results/feature_schema.json` | Label encoding and feature schema |
| `results/partitions.npz` | Row positions kept after de-duplication, TUNE/EVAL indices and fold test indices |
| `results/models/` | Candidate models (fold-0 models): `decisiontree_fold0.joblib`, `randomforest_fold0.joblib`, `xgboost_fold0.json`, `lightgbm_fold0.txt` |
| `paper/` | IEEE-format paper (Word) |

The candidate models are trained on four fifths of the EVAL partition (fold 0) and are all smaller than 20 MB.

## Main results (EVAL partition, 5-fold CV, 737,265 records)

| Model | Accuracy (%) | Pooled macro-F1 [95% CI] | Rare-class recall | Benign false alarms (%) |
|---|---|---|---|---|
| Decision Tree | 99.31 | 0.857 [0.846, 0.866] | 0.556 | 4.5 |
| Random Forest | 99.32 | 0.840 [0.832, 0.847] | 0.471 | 1.8 |
| XGBoost | 99.28 | 0.833 [0.823, 0.842] | 0.520 | 8.3 |
| LightGBM | 99.19 | 0.730 [0.725, 0.735] | 0.032 | 5.0 |

Accuracy is almost identical for all models; macro-F1 separates them. The Decision Tree is significantly best.
See the paper for the ablation, per-class and category results, learning curves, SHAP, peak memory and the AES-GCM results.

## Limitations

The data come from one laboratory testbed and the CSV has no timestamps or device identifiers, so records were split at random
and scores are probably optimistic for new captures. The file has fewer rows than the Kaggle page states. The AES keys are
demonstration keys and key management is out of scope. See the Limitations section of the paper.
