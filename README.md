# NephroXAI-Net: Hybrid Explainable Deep Learning for Kidney Stone Detection on CT

Final-year research project, Faculty of Computing, University of Sri Jayewardenepura.

NephroXAI-Net fuses a CNN trained from scratch with ResNet50 to classify axial
non-contrast CT slices as Stone or Non-Stone. Each prediction is explained with a
hybrid of Grad-CAM, SHAP and LIME, and comes with an uncertainty-based referral
flag and similar training cases.

## Results (held-out test set, 530 images, 29 patients)

| Model | Accuracy | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| NephroXAI-Net | 86.42% | 86.69% | 85.66% | 91.42% |
| Baseline CNN | 86.23% | 74.60% | 83.52% | 93.16% |
| ResNet50 | 76.42% | 76.61% | 75.25% | 82.55% |

## Repository contents

- `notebooks/01_data_preparation.ipynb`: inspection, standardisation, patient-level split
- `notebooks/02_NephroXAI_Net_Training.ipynb`: six candidate models, fusion model, test evaluation
- `notebooks/03_NephroXAI_Net_Explainability_v2.ipynb`: Grad-CAM, Score-CAM, SHAP, LIME,
  hybrid explanation, uncertainty, similar-case retrieval
- `results/`: result tables and figures

## Dataset

The CT images are not included. Download the "Axial CT Imaging Dataset for Kidney
Stone Detection" from [Mendeley Data link] and cite:
Abdalla, P.A. et al.: Kidney stone detection via axial CT imaging: A dataset for AI
and deep learning applications. Data in Brief 59, 111446 (2025).

## How to run

1. Open the notebooks in Google Colab with a GPU runtime (T4).
2. Upload the dataset's `Original` folder to Google Drive and set its path in notebook 01.
3. Run notebooks 01, 02 and 03 in order. Trained weights are available under Releases.

## Disclaimer

Research prototype for learning and decision support. Not a diagnostic tool.