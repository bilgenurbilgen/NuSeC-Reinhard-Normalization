NuSeC Reinhard Color Normalization & U-Net Nuclei Segmentation
An educational image-processing and deep-learning project using Python
and Google Colab. The project applies Reinhard color normalization
to NuSeC histopathology images and builds a U-Net baseline for
binary nuclei segmentation.

Author: Bilgenur Bilgen
Year: 2026
Environment: Google Colab
Language: Python
Project Overview
Histopathology images can show color variation between samples. This
project applies Reinhard color normalization to align image color
statistics with a selected reference image. The normalized images are
then used in a U-Net model to distinguish nuclei pixels from background
pixels.

The segmentation task is binary: it identifies nuclei versus
background. The binary masks do not preserve the identity of individual
nuclei.
Methods
1. Reinhard Color Normalization
The reference image is 00.tif.tif. Images are converted from RGB to
the CIE LAB color space. For each image, the source channel means and
standard deviations are adjusted to match the corresponding statistics
of the reference image.

The transformation is:
I_normalized = ((I - mean_source) / std_source) * std_reference + mean_reference
The normalization workflow was applied to the 75 training images and the
25 test images. Normalized outputs were saved separately from the
original dataset.
2. Dataset Preparation
- 75 training images and their corresponding masks were used to
  prepare the training/validation data.
- Image and mask filenames were checked for correspondence.
- All images and masks were processed at 1024 × 1024 pixels.
- RGB images were converted to float32 and scaled to [0, 1].
- Masks were converted to binary values using mask > 0.
- The 75 labeled training images were split into 60 training images
  and 15 validation images using train_test_split, test_size=0.2,
  and random_state=42.
- The separate 25-image test set was kept for final evaluation.
3. U-Net Model and Training
A U-Net baseline was implemented with an encoder, a bottleneck, a
decoder, and skip connections.
  Setting                             Value
  Input shape                         1024 × 1024 × 3

  Output shape                        1024 × 1024 × 1

  Encoder filters                     8, 16, 32, 64

  Bottleneck filters                  128

  Output activation                   Sigmoid

  Trainable parameters                485,817

  Optimizer                           Adam

  Learning rate                       0.0001

  Loss function                       Binary cross-entropy

  Batch size                          1

  Maximum epochs                      10
Early stopping                      Monitor val_loss, patience 3,
restore best weights
The model was trained using the 60-image training split and monitored on
the 15-image validation split. Training ran for 10 epochs. The recorded
validation loss at epoch 10 was 0.3035.
Results
Predictions were thresholded at 0.5. Precision, recall, and F1 were
calculated by pooling pixel-level true-positive, false-positive, and
false-negative counts across each split. F1 is not pixel accuracy.

  Split          Images   Precision   Recall   Global pixel F1
  Validation         15      0.6579   0.7701        0.7096
Test               25      0.6731   0.7583        0.7132

The validation set was used during model development. The separate test
set was used for final evaluation, not model tuning.
Tools and Libraries
- Python
- Google Colab
- NumPy
- Pillow
- Matplotlib
- scikit-image
- scikit-learn
- TensorFlow / Keras
Repository Contents
- NuSeC_Reinhard_Color_Normalization_and_Segmentation.ipynb ---
  notebook containing the normalization workflow, dataset preparation,
  U-Net implementation, training, and evaluation.
- README.md --- project documentation.
The original NuSeC dataset and the trained .keras model are not
included in this repository. The trained model was saved in Google
Drive as NuSeC_unet_baseline.keras.
Dataset and Attribution
The original NuSeC dataset belongs to its respective creators. This
project does not claim ownership of the dataset or its images. The
dataset is not redistributed in this repository; users should obtain it
from its original source and follow the dataset's access and usage
terms.

The implementation, notebook code, and project documentation were
prepared by Bilgenur Bilgen as an individual educational project, with
AI-assisted coding guidance.
Scope and Limitations
- This is a baseline educational implementation, not a clinically
  validated system.
- The segmentation masks were binarized, so the model predicts nuclei
  versus background rather than separate instance identities.
- The reported metrics are pixel-level metrics calculated over each
  complete split.
- Results depend on the dataset, preprocessing, split, training setup,
  and selected threshold.
