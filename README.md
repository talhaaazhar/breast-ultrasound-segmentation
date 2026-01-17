# Breast Ultrasound Tumor Segmentation using Deep Learning

## 📌 Project Overview
Breast cancer is one of the leading causes of mortality among women worldwide. Early detection significantly improves survival rates, and ultrasound imaging is commonly used due to its safety, low cost, and accessibility. However, ultrasound images suffer from low contrast, speckle noise, and high operator dependency, making manual tumor segmentation difficult and time-consuming.

This project presents an automated breast tumor segmentation pipeline using deep learning. Multiple state-of-the-art semantic segmentation models were implemented and evaluated to identify the most effective architecture for breast ultrasound images.

---

## 🎯 Objectives
- Develop a complete deep learning–based segmentation workflow
- Implement and compare multiple segmentation architectures
- Evaluate performance using standard segmentation metrics
- Save trained models for future deployment or experimentation

---

## 🧠 Dataset
**Breast Ultrasound Images Dataset (BUSI)**  
- 780 grayscale ultrasound images  
- Categories: Normal, Benign, Malignant  
- Pixel-wise ground truth masks provided  

📎 Dataset Source: Kaggle (Al-Dhabyani et al., 2019)

### Dataset Split
- Training: 70%
- Validation: 15%
- Testing: 15%

---

## ⚙️ Data Preprocessing & Augmentation
- Resized images and masks to `256 × 256`
- Normalized pixel values to `[0,1]`
- Converted to single-channel grayscale input
- Data augmentation applied during training:
  - Horizontal & vertical flips
  - Random rotations
  - Scaling & zooming
  - Brightness & contrast adjustments

---

## 🏗️ Model Architectures
Three deep learning segmentation models were trained using **ResNet34** as the encoder backbone:

| Model | Description |
|------|------------|
| **UNet** | Encoder–decoder architecture with skip connections |
| **PSPNet** | Pyramid pooling for multi-scale contextual features |
| **DeepLabV3+** | Atrous Spatial Pyramid Pooling with refined decoder |

All models were implemented using `segmentation_models_pytorch`.

---

## 🧪 Training Details
- Loss Function: Dice Loss
- Optimizer: Adam (`lr = 1e-4`)
- Batch Size: 8
- Epochs: Up to 100
- Early Stopping: Patience = 10
- Learning Rate Scheduler: ReduceLROnPlateau
- Mixed Precision Training (AMP) enabled
- Best checkpoint saved based on validation Dice score

---

## 📊 Results (Test Set)

| Model | Dice | IoU | Precision | Recall | F1-Score |
|------|------|-----|----------|--------|---------|
| **UNet (ResNet34)** | **0.7749** | **0.7100** | 0.8113 | 0.8688 | **0.7749** |
| PSPNet (ResNet34) | 0.7594 | 0.6848 | **0.8487** | 0.7882 | 0.7594 |
| DeepLabV3+ (ResNet34) | 0.7372 | 0.6542 | 0.7896 | 0.8282 | 0.7372 |

**Best Performing Model:** UNet with ResNet34 backbone

---

## 📈 Discussion
- UNet achieved the best overall performance due to strong skip connections and stable convergence.
- PSPNet produced fewer false positives but sometimes missed smaller tumor regions.
- DeepLabV3+ was less effective, likely due to the relatively small dataset size.
- Extensive data augmentation and early stopping significantly improved generalization.

---

