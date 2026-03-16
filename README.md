**Brain Tumor Segmentation using Attention Residual U-Net**

Deep learning based medical image segmentation system for detecting brain tumors from MRI images using an Attention Residual U-Net architecture implemented in TensorFlow/Keras.

The model focuses on improving tumor recall and segmentation accuracy on highly imbalanced datasets where tumor pixels represent only a small portion of the image.

**Project Overview:**

Brain tumor segmentation is an important task in medical image analysis that assists radiologists in identifying tumor regions from MRI scans.

This project implements an Attention Residual U-Net architecture, combining:

Residual learning (ResNet concept)

Attention gates (Attention U-Net)

Encoder-decoder architecture (U-Net)

This design helps the model focus on relevant tumor regions while suppressing background noise.

**Model Architecture:**

Residual Blocks: Residual connections allow deeper neural networks and help prevent gradient vanishing.

Attention Gates: Attention gates filter encoder features before passing them to the decoder, ensuring that only important spatial regions (tumor areas) are forwarded.

Encoder–Decoder Structure:
Input Image → Encoder (Feature Extraction) → Bottleneck → Decoder (Upsampling + Attention) → Segmentation Mask

**Network Design:**

Encoder:

Residual Block (64 filters)

Residual Block (128 filters)

Residual Block (256 filters)

Residual Block (512 filters)

Bottleneck:

Residual Block (1024 filters)

Decoder:
Each decoder block performs: Upsampling → Attention Gate → Concatenate → Residual Block

Final output layer: 1x1 Convolution + Sigmoid
Output mask size: 128 x 128 x 1

**Dataset Processing:**

Preprocessing steps include:

Image resizing to 128x128

RGB conversion

Mask binarization

Pixel normalization (0–1 scaling)

Data Augmentation:

Random horizontal flip

Random vertical flip

Random 90° rotations

Random brightness adjustment

Random contrast adjustment

Gaussian noise injection

**Loss Functions:**

Combined loss to handle highly imbalanced datasets:

Focal Tversky Loss: Improves detection of small tumor regions.

Binary Cross Entropy: Final loss = 0.5 * BCE + 0.5 * Focal Tversky

**Training Configuration:**

Optimizer: Adamax, learning rate 0.0005, gradient clipping 1.0
Metrics: Recall, Precision, Mean IoU
Callbacks: Early Stopping, Reduce Learning Rate on Plateau, Model Checkpoint

**TensorFlow Dataset Pipeline:**

Efficient data pipeline using tf.data.Dataset with parallel preprocessing, data augmentation, batch loading, and prefetching for GPU performance.

**Visualization:**

The project visualizes:

Original MRI image

Ground truth tumor mask

Predicted segmentation mask

This helps evaluate model performance visually.

**Technologies Used:**
Python, TensorFlow, Keras, NumPy, OpenCV, Matplotlib, Scikit-learn, PIL

**Key Features:**

Attention Residual U-Net architecture

Custom loss for imbalanced medical datasets

TensorFlow optimized data pipeline

Medical image data augmentation

End-to-end deep learning segmentation system

Possible Improvements:

Dice loss optimization

Multi-class tumor segmentation

3D U-Net for volumetric MRI data

Transformer-based segmentation models

Author:
Zabeeh Ullah Noor
Machine Learning & Computer Vision Engineer