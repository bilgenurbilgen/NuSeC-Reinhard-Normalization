# NuSeC-Reinhard-Normalization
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
