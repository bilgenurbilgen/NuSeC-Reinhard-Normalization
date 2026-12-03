# NuSeC Reinhard Color Normalization & U-Net Nuclei Segmentation

An educational image-processing and deep-learning project using Python and Google Colab. This project applies Reinhard color normalization to NuSeC histopathology images and uses a U-Net model for binary nuclei segmentation.

**Author:** Bilgenur Bilgen  
**Year:** 2026  
**Environment:** Google Colab  
**Language:** Python

---

## 1. Project Overview

Histopathology images may show color variations between samples. This project aims to reduce these differences using Reinhard color normalization.

The normalized images are then used in a U-Net baseline model to distinguish nuclei pixels from background pixels.

The segmentation task is binary. It identifies nuclei and background but does not preserve individual nucleus identities.

## 2. Reinhard Color Normalization

The reference image used in this project is `00.tif.tif`.

The images are converted from RGB to LAB color space. Their color statistics are adjusted using the mean and standard deviation of the reference image.

**Normalization Formula:**

```text
I_normalized = ((I - mean_source) / std_source) * std_reference + mean_reference
```

The normalization workflow was applied to 75 training images and 25 test images. Normalized outputs were saved separately.

## 3. Dataset Preparation

- 75 training images and their corresponding masks were prepared.
- Image and mask filenames were checked for correspondence.
- Image and mask dimensions: `1024 x 1024`.
- RGB images were converted to `float32` and scaled to `[0, 1]`.
- Masks were converted to binary values using `mask > 0`.
- 60 images were used for training.
- 15 images were used for validation.
- The split used `random_state=42`.
- The separate 25-image test set was reserved for final evaluation.

## 4. U-Net Model and Training

A U-Net baseline architecture was implemented for nuclei segmentation.

**Model Architecture:**

- Input shape: `1024 x 1024 x 3`
- Output shape: `1024 x 1024 x 1`
- Encoder filters: 8, 16, 32, 64
- Bottleneck filters: 128
- Skip connections in the decoder
- Output activation: Sigmoid
- Trainable parameters: 485,817

**Training Configuration:**

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Learning Rate | 0.0001 |
| Loss Function | Binary Cross-Entropy |
| Batch Size | 1 |
|


[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bilgenurbilgen/NuSeC-Reinhard-Normalization/blob/main/NuSeC_Reinhard_Color_Normalization_and_Segmentation.ipynb)
