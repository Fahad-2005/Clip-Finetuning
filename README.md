# CLIP Fine-Tuning Assignment (LoRA)

## Overview
This repository contains the implementation, evaluation results, and report for parameter-efficient fine-tuning of OpenAI's `clip-vit-base-patch32` using **Low-Rank Adaptation (LoRA)** on Flickr8k, evaluated both in-domain (Flickr8k test set) and out-of-domain (800 custom vehicle image-text pairs).

> **Note:** Per the updated assignment guidelines permitting selection of a single fine-tuning method, **LoRA** was implemented and **Full Fine-Tuning** was skipped (`N/A`).

## Repository Structure
```text
CLIP-Fine-Tuning-Assignment/
├── README.md
├── CLIP_Full_vs_LoRA.ipynb
├── reports/
│   └── report.pdf
├── results/
│   ├── comparison.csv
│   └── plots/
│       ├── 1_training_loss.png
│       ├── 2_validation_loss.png
│       ├── 3_retrieval_performance.png
│       ├── 4_trainable_parameters.png
│       └── 5_training_time.png
└── checkpoints/
    └── checkpoint_link.txt
```

## Checkpoint Download
- **LoRA Adapter Checkpoint (`5.37 MB`):** [Download from Google Drive](https://drive.google.com/drive/folders/1fRnythP7lCUMll_g8m9BzaPJc9sJYh1V?usp=sharing)

## Results Summary (Flickr8k Test Split)
| Metric | Original CLIP | Full Fine-Tuning | LoRA |
| :--- | :---: | :---: | :---: |
| **Training loss** | — | N/A (Skipped) | **0.2022** |
| **Validation loss** | — | N/A (Skipped) | **0.2364** |
| **Test loss** | **2.3256** | N/A (Skipped) | **0.6393** |
| **Image-to-text R@1** | **53.95%** | N/A (Skipped) | **58.24%** |
| **Image-to-text R@5** | **80.56%** | N/A (Skipped) | **86.90%** |
| **Text-to-image R@1** | **53.71%** | N/A (Skipped) | **60.71%** |
| **Text-to-image R@5** | **80.40%** | N/A (Skipped) | **85.26%** |
| **Trainable parameters** | **0** | N/A (Skipped) | **491,520** |
| **Trainable percentage** | **0%** | N/A (Skipped) | **0.3239%** |
| **Training time (seconds)** | — | N/A (Skipped) | **82.33** |
| **Checkpoint size (MB)** | — | N/A (Skipped) | **5.37** |

## Custom 800-Image Evaluation (Before vs. After LoRA)
| Metric | Before Fine-Tuning | After LoRA Tuning |
| :--- | :---: | :---: |
| **Image-to-text R@1** | 14.88% | 12.75% |
| **Image-to-text R@5** | 57.00% | 50.00% |
| **Text-to-image R@1** | 12.50% | 12.87% |
| **Text-to-image R@5** | 46.50% | 45.50% |

## Visual Results & Comparison Plots

### 1. Training Loss Comparison
![Training Loss Comparison](results/plots/1_training_loss.png)

### 2. Validation Loss Comparison
![Validation Loss Comparison](results/plots/2_validation_loss.png)

### 3. Retrieval Performance Comparison
![Retrieval Performance Comparison](results/plots/3_retrieval_performance.png)

### 4. Trainable Parameter Comparison
![Trainable Parameter Comparison](results/plots/4_trainable_parameters.png)

### 5. Training Time Comparison
![Training Time Comparison](results/plots/5_training_time.png)