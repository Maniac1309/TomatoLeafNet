# TomatoLeafNet 🌿

Deep Learning based tomato leaf disease detection using transfer learning.

## Overview
TomatoLeafNet is a computer vision project that classifies tomato leaf images into three categories:

- Tomato Early Blight
- Tomato Leaf Mold
- Healthy Leaf

The model uses a pretrained ResNet18 architecture and transfer learning to detect plant diseases.

## Dataset
PlantVillage dataset (Kaggle)

https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset

Classes used:
- Tomato_Early_blight
- Tomato_Leaf_Mold
- Tomato_healthy

Dataset size:
900 images (balanced subset)

Train / Validation / Test split:
80 / 10 / 10

## Model

Base Model:
ResNet18 (pretrained)

Changes:
Final fully connected layer modified from:

512 → 3

Optimizer:
Adam

Loss:
CrossEntropyLoss

Epochs:
3

Batch Size:
32

Learning Rate:
0.001

Training done on Google Colab GPU.

## Results

Test Accuracy: **73.99%**

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### Sample Predictions
![Predictions](images/predictions.png)

## Future Work

- Train with larger dataset
- Use MobileNet for mobile deployment
- Add bounding box detection for infected regions
- Build a mobile app for farmers