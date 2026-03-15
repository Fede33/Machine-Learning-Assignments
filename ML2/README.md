# Car Racing Image Classification with CNN

This repository contains the implementation of a **Machine Learning assignment developed for the Machine Learning course of the MSc in Artificial Intelligence and Robotics at Sapienza University of Rome**.

The goal of this project is to solve an **image classification problem** in a car racing simulator environment by training **Convolutional Neural Networks (CNNs)** to predict driving actions from images.

The model learns to map visual observations from the simulator to the corresponding control command for the car.

---

## Problem Description

The dataset consists of images captured from a **2D racing simulator environment**.  
Each image represents the current visual state of the environment and is labeled with the **action taken by the car**.

The task is to classify each image into one of the following **five driving actions**:

| Class | Action |
|------|------|
| 0 | Do nothing |
| 1 | Steer left |
| 2 | Steer right |
| 3 | Accelerate |
| 4 | Brake |

The objective is to train a **CNN-based classifier** that predicts the correct action from the input image.

The images have a resolution of **96×96 pixels with RGB channels**.

---


## Data Preprocessing

### Image Cropping

The original images include a **black sensor panel at the bottom of the screen** containing information such as:

- speed
- ABS
- steering wheel position
- gyroscope

Since these elements are not relevant for the classification task, they were removed.

After cropping, images were resized to **96×96 resolution**.

### Data Augmentation

To improve model generalization and reduce overfitting, several augmentation techniques were applied to the training dataset:

- normalization
- rotation
- zoom
- horizontal flipping
- width and height shifting
- shear transformations

Data augmentation increases dataset diversity without manually collecting additional images.

---

## Implemented Models

Two different CNN architectures were implemented and compared, as required by the assignment.

### Model 1 – Baseline CNN

The first architecture is a simple Convolutional Neural Network designed to establish a baseline.

Architecture:

Input (96x96x3)

Conv2D (32 filters) + ReLU
MaxPooling

Conv2D (64 filters) + ReLU
MaxPooling

Conv2D (128 filters) + ReLU
MaxPooling

Flatten

Dense (128 neurons) + ReLU
Dropout (0.5)

Dense (5 neurons) + Softmax

---


Training configuration:

- Optimizer: **Adam**
- Batch size: **32**
- Epochs: **20**

Results:

- Test Accuracy ≈ **0.68**
- Test Loss ≈ **1.14**

Due to dataset imbalance, the model tends to predict the majority class.

---

### Model 1 with Class Weighting

To mitigate dataset imbalance, class weights were introduced during training.

This technique penalizes errors on minority classes more heavily.

However, this approach significantly **reduced the overall performance**:

- Test Accuracy ≈ **0.52**
- Test Loss ≈ **1.53**

Although minority classes were predicted more often, many predictions became incorrect.

---

### Model 2 – Improved CNN Architecture

The second architecture focuses on improving feature extraction and training stability.

Architecture:

Input (96x96x3)

Conv2D (16 filters, kernel 5x5) + tanh
Batch Normalization
MaxPooling

Conv2D (32 filters, kernel 5x5) + tanh
Batch Normalization
MaxPooling

Flatten

Dense (200 neurons) + tanh
Dropout (0.2)

Dense (5 neurons) + Softmax


Training configuration:

- Optimizer: **Adam**
- Batch size: **32**
- Epochs: **30**

Results:

- Test Accuracy ≈ **0.68**
- Test Loss ≈ **1.21**

The performance is comparable to the baseline model, but training behavior is more stable.

---

## Evaluation Metrics

The models were evaluated using several metrics:

- **Accuracy**
- **Precision**
- **Recall**
- **F1-score**
- **Confusion Matrix**

Accuracy alone is not sufficient due to the dataset imbalance.

Macro-average metrics provide a better overview of model performance across all classes.

Confusion matrices were used to analyze misclassification patterns and understand the model bias toward the majority class.

---

The notebooks include:

- data preprocessing
- CNN model implementation
- training experiments
- hyperparameter exploration
- evaluation and visualization of results

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab

---

## Learning Objectives

This project focuses on:

- designing convolutional neural networks from scratch
- solving image classification problems
- analyzing the impact of dataset imbalance
- comparing different CNN architectures
- evaluating models using multiple performance metrics
- performing hyperparameter analysis in deep learning models
