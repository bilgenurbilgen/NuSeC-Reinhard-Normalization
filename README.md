# NuSeC-Reinhard-Normalization-and-U-Net-Segmentation
Reinhard color normalization of NuSeC histopathology images using Python and Google Colab.
# NuSeC Reinhard Color Normalization

## About the Project

This project focuses on applying Reinhard color normalization to 75 histopathology training images from the NuSeC dataset.

The goal is to reduce color distribution differences between images by matching their LAB color statistics to a selected reference image.

## Method

**Reinhard Color Normalization**

The normalization process uses the LAB color space and statistical properties of images.

The method adjusts the source image using the mean and standard deviation of the reference image.

Formula:

\[
I_{norm} = \frac{I-\mu_{source}}{\sigma_{source}}\times\sigma_{ref}+\mu_{ref}
\]

## Tools and Libraries

- Python
- Google Colab
- NumPy
- Pillow
- Matplotlib
- Scikit-image

## Workflow

1. Prepared the NuSeC training dataset.
2. Selected `00.tif.tif` as the reference image.
3. Converted images from RGB to LAB color space.
4. Calculated reference mean and standard deviation.
5. Implemented Reinhard normalization in Python.
6. Applied normalization to 75 training images.
7. Compared original and normalized images.
8. Saved the normalized dataset.

## Results

Successfully processed 75 training images and saved the normalized outputs separately.

## Dataset

## Author & Attribution

**Author:** Bilgenur Bilgen

**Project:** NuSeC Reinhard Color Normalization

This project was implemented as an individual educational image processing project.

The implementation, Python code, and project documentation were prepared by the author.

The original NuSeC dataset belongs to its respective creators and is not claimed as original work by the author.

**Year:** 2026

The original NuSeC dataset is not included in this repository. Please refer to its original source and usage terms.

## Purpose

This project is an image preprocessing exercise focused on histopathology image normalization and Python-based image processing.

## U-Net Nuclei Segmentation

The project was extended with a U-Net baseline to segment nuclei from background in the NuSeC histopathology images.

### Dataset Preparation

- The 75 training images were split into 60 training images and 15 validation images using `random_state=42`.
- The separate set of 25 test images was reserved for the final evaluation.
- RGB images were converted to `float32` and scaled to `[0, 1]`.
- Masks were converted to binary values with `mask > 0`. This supports nuclei-versus-background segmentation; it does not preserve individual nucleus identities.
- Images and masks were processed at `1024 x 1024` pixels.

### Model and Training

- U-Net input shape: `1024 x 1024 x 3`; output shape: `1024 x 1024 x 1` with a sigmoid activation.
- The encoder used 8, 16, 32, and 64 filters, with 128 filters in the bottleneck and skip connections in the decoder.
- The model has 485,817 trainable parameters.
- Training used Adam (`learning_rate=0.0001`), binary cross-entropy, `batch_size=1`, and up to 10 epochs.
- Early stopping monitored validation loss and restored the best weights. The lowest validation loss was 0.2635 at epoch 9.

### Results

| Split | Images | Precision | Recall | Global pixel F1 |
| --- | ---: | ---: | ---: | ---: |
| Validation | 15 | 0.7260 | 0.6982 | 0.7118 |
| Test | 25 | 0.7355 | 0.7034 | 0.7191 |

F1 was calculated with a `0.5` threshold by pooling pixel counts across each split. It is not pixel accuracy. The held-out test set was used for final evaluation, not model tuning.

The trained model was saved in Google Drive as `NuSeC_unet_baseline.keras`.


