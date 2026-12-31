# ReceptorNet-Ordinal: Ordinal classification of estrogen receptor positivity from breast cancer WSIs

This is a deep learning pipeline using PyTorch to predict ordinal Estrogen Receptor (ER) positivity classes in breast cancer from TCGA-BRCA whole slide images (WSIs), using multiple instance learning (MIL) with an attention mechanism.

## Overview
- **Architecture:** `ReceptorNet` — a ResNet-50 feature extractor paired with an attention-based aggregation module and an ordinal decision module. In the paper, the model is referred to as ReceptorNet-Ordinal, but in the code, it is referred to as ReceptorNet. ReceptorNet-Ordinal is adapted from ReceptorNet (binary ER+/ER- classification) of Naik et al. (2020).
- **Loss & Sampling:** `WeightedOrdinalLoss` (inverse-frequency class-weighted ordinal cross-entropy loss) combined with a `WeightedRandomSampler` (class-balanced weighted random sampler) to handle class imbalance across four ER positivity levels:
  - **Class 0:** ER-low/negative (`<10%` or ER-negative)
  - **Class 1:** ER-moderate (`10–49%`)
  - **Class 2:** ER-high-moderate (`50–89%`)  
  - **Class 3:** ER-high (`90–99%`)
- **Evaluation Metrics:** Quadratic Weighted Kappa (QWK), Mean Absolute Error (MAE), exact and adjacent (±1 class) match accuracy, per-threshold cumulative AUCs, per-class classification metrics (support, precision, recall, and F1-score) and a confusion matrix.

## Repository Contents
- `ReceptorNet_Ordinal.ipynb` — Full pipeline covering tissue masking, tile extraction using `OpenSlide`, clinical label mapping, `ReceptorNet-Ordinal` training, and final test evaluation.

## Data
Data (TCGA-BRCA WSIs and clinical metadata) should be downloaded directly from the NCI Genomic Data Commons (GDC). Items to be downloaded:
- Diagnostic H&E whole slide images (.svs) for TCGA-BRCA.
- The TCGA-BRCA clinical patient file, saved as `TCGA_BRCA_clinical.tsv`. Columns used are `bcr_patient_barcode`, `er_status_by_ihc` and `er_status_ihc_Percent_Positive`.

Only slides with ER status "Positive" or "Negative" were used. ER-positive slides without percentage positivity data were excluded.

## Running the notebook
- **Folder setup:** The following folders have to be set up as shown below. `WSI/` and `model/` have to be created manually, with `WSI/` containing all the downloaded and filtered slides.

```
project-root/
├── WSI/                          # Dataset of raw .svs whole-slide images from GDC
├── WSI_tiles/                    # Extracted 256x256 PNG tiles (created automatically)
├── model/                        # Saved checkpoints and confusion matrix plot (create this empty folder)
└── repo/                         # This repository
    ├── ReceptorNet_Ordinal.ipynb
    └── TCGA_BRCA_clinical.tsv    # Clinical metadata from GDC (download and add this)
```

The notebook cells should be run in order.

## Results
The following results were reported in the paper.
There were 64 slides in the test set.

| Metric | Value |
|---|---|
| Quadratic Weighted Kappa (QWK) | 0.312 |
| Mean Absolute Error (MAE) | 1.000 class |
| Exact Match Accuracy | 26.56% |
| Adjacent Match Accuracy (±1 class) | 73.44% |

Per-threshold cumulative Area Under Curve (AUC) scores of ReceptorNet-Ordinal on the test set:

| Threshold | AUC |
|---|---|
| Threshold 0: P(Y>0) | 0.827 |
| Threshold 1: P(Y>1) | 0.710 |
| Threshold 2: P(Y>2) | 0.597 |

<img width="1050" height="900" alt="ordinal_confusion_matrix" src="https://github.com/user-attachments/assets/2f3bfe3a-7c02-4ed6-bf10-df5a6e5f5818" />

## Notes on reproducibility
- Random seeds were not fixed for training or tile sampling.
- Each test slide was evaluated with one randomly drawn bag of 50 of its tissue tiles.
- The train/validation/test split uses `random_state=42`, but different machines may produce different splits as the slide order depends on the file system. Hence, re-running the code will give similar but not identical results.

## License
The code is released under the MIT License. The TCGA data is not included and is not covered by this license; it is subject to the GDC/TCGA data use terms.
