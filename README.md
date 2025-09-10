# Pneumothorax Segmentation with U-Net

This repository contains a PyTorch implementation of a U-Net model for **pneumothorax segmentation** using the [SIIM-ACR Pneumothorax Segmentation](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation) dataset of Kaggle.

## Project Overview
- **Goal:** Detect pneumothorax in chest X-ray DICOM images and generate pixel-level masks.
- **Dataset:** SIIM-ACR Pneumothorax Segmentation (Kaggle competition)
  - Used Stage 1 dataset in a mirror site
- **Model:** U-Net with group normalization and reflect padding
- **Loss:** Weighted combination of BCE and Dice loss (with optional border suppression penalty)
- **Augmentations:** Resize, flip, normalization
- **Evaluation Metrics:** Dice coefficient (overall and positive-only), image-level TP/FP/FN/TN rates

## Key Results
- False positive rate on negatives was reduced by combining:
  - Border suppression loss
  - Post-processing (connected component filtering)
  - 
## Current Challenges & Work in Progress
During experiments, I observed that the model tends to learn **spurious features at the image border (e.g., predicting a vertical line along the left-bottom edge)** instead of the actual pneumothorax regions.  

To address this, I am exploring:
- **Reflect padding** instead of zero padding in all convolutions  
- **Loss weighting** to suppress predictions at the image border while protecting ground-truth near the edge  
- **Safe random cropping** to ensure positive regions are always included during augmentation  
- **Post-processing refinements** (discarding small/low-confidence border-connected components)  

The ongoing goal is to **maintain high Dice scores on positive images while maintaining low false positives rates**.  
This reflects a real-world challenge in medical imaging: ensuring models learn clinically relevant features rather than dataset artifacts.

## Kaggle Notebook
[A reproducible notebook is available on Kaggle.](https://www.kaggle.com/code/minatoyamashita/siim-pneumothorax-unet)

## References
- [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597)
- [SIIM-ACR Pneumothorax Segmentation Kaggle Competition](https://www.kaggle.com/competitions/siim-acr-pneumothorax-segmentation)
