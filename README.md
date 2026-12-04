# SAFE-Net: Sparse Attention Feature Ensemble Network

Non-invasive prediction of breast cancer **hormone receptor (HR) status** from DCE-MRI, using fused clinical, radiomic and deep features.

> SAFE-Net is the journal extension of **RaFT-Net** (IEEE SWC 2026).

## Overview

SAFE-Net classifies patients as **HR+** (HR-positive / HER2-negative) or **HR−** (HER2-positive or triple-negative). It is designed for small cohorts (N < 100) and has three main parts:

- **Feature-Token Self-Attention (FTSA):** each feature is treated as a token, with 4-head self-attention.
- **Residual feature tower:** 3 residual blocks (width 128, GELU, LayerNorm).
- **MC Dropout head:** 100 stochastic passes give a probability and an uncertainty score for each patient.

Before fine-tuning, the encoder is pre-trained with **SimCLR-style contrastive learning** (NT-Xent loss) on all 61 patients, including 17 without labels. The final prediction is a soft-vote ensemble of SAFE-Net (0.45), Logistic Regression (0.35) and Linear SVM (0.20).

## Data

- **Dataset:** [Breast-MRI-NACT-Pilot](https://www.cancerimagingarchive.net/) (TCIA). It is not included here; download it from TCIA.
- **Input:** `selected_features.csv` has 61 patients and 44 PCA components, fused from:
  - clinical metadata
  - 107 PyRadiomics features per timepoint
  - ResNet-50, DenseNet-121 and EfficientNet-B0 features (pre-contrast, peak and delta)
- **Columns:** `patient_id`, `HR_HER2_STATUS`, `target_label`, plus the feature columns.
- **Labels:** 44 patients are labelled (20 HR+, 24 HR−) and 17 are unlabelled (used only for pre-training).

## Usage

1. Open `safenet_pipeline_Final.ipynb` in Google Colab with a GPU runtime.
2. Set `DATA_PATH` to point to `selected_features.csv`.
3. Run all cells.

For a quick test, set `EPOCHS_PRETRAIN = 50`. Final results use 200 pre-training and 300 fine-tuning epochs. The full LOOCV run takes about 1 to 1.5 hours on a T4.

**Requirements:** Python 3.10, PyTorch ≥ 2.2, scikit-learn ≥ 1.4, numpy, pandas, matplotlib, seaborn

## Evaluation

The pipeline uses leave-one-out cross-validation (44 folds). Within each fold, scaling and SelectKBest (k = 30, ANOVA F) are fitted on the training patients only. 95% confidence intervals come from 2,000 bootstrap resamples.

| Model | Accuracy | AUC |
|---|---|---|
| SAFE-Net | 0.860 | 0.919 |
| Logistic Regression | 0.773 | 0.896 |
| Linear SVM | 0.841 | 0.915 |
| **Ensemble** | **0.841** | **0.929** (95% CI 0.817–0.996) |

The ensemble reaches sensitivity 0.750, specificity 0.917, PPV 0.882 and NPV 0.815.

## Outputs

- ROC and PR curves
- Confusion matrices
- Bootstrap confidence intervals
- MC Dropout uncertainty analysis
- Feature selection frequency
- Per-patient predictions

## Citation

```bibtex
@article{haddadi2026safenet,
  title  = {SAFE-Net: Sparse Attention Feature Ensemble Network for Non-Invasive
            Breast Cancer Hormone Receptor Status Prediction from DCE-MRI},
  author = {Haddadi, Yasser Radouane and Hazarika, Ruhul Amin and Guzzo, Antonella and Fortino, Giancarlo},
  note   = {Under review},
  year   = {2026}
}
```

## Contact

Yasser Radouane Haddadi: yasser.haddadi@dimes.unical.it (DIMES, University of Calabria)
