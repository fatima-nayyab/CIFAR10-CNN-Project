# CIFAR-10 Image Classification using CNN

## 📌 Overview
This project implements a Convolutional Neural Network (CNN) for classifying images from the CIFAR-10 dataset into 10 categories:
`airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck`.

## 🛠 Technologies Used
- Python
- TensorFlow / Keras
- Matplotlib

## 📂 Dataset
- **CIFAR-10**: 60,000 color images (32x32 pixels)
- 50,000 images for training, 10,000 images for testing
- Dataset automatically loaded using TensorFlow's `keras.datasets` module

## ⚙ Model Architecture
1. Conv2D Layer (32 filters, 3×3 kernel) + ReLU activation
2. MaxPooling2D (2×2)
3. Conv2D Layer (64 filters, 3×3 kernel) + MaxPooling
4. Conv2D Layer (64 filters, 3×3 kernel)
5. Flatten Layer
6. Dense Layer (64 units) + ReLU activation
7. Output Dense Layer (10 units) for classification

## 📊 Results
- **Test Accuracy:** 69%
- Achieved using only 5 epochs of training
- Potential improvements: Data augmentation, more epochs, deeper architectures (ResNet, VGG)

## 📷 Sample Output
(You can upload your training accuracy graph screenshot here)

## ✨ Future Work
- Implement data augmentation for better generalization
- Experiment with transfer learning
- Deploy as a simple web app for live classification

---
**Author:** Fatima  
**LinkedIn:** [Your LinkedIn Profile URL]  
