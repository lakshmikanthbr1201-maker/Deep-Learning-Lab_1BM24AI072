---
datasets:
- uoft-cs/cifar10
language: en
library_name: keras
license: mit
metrics:
- accuracy
tags:
- image-classification
- cifar10
- cnn
- tensorflow
---

# Model Card: Basic CIFAR-10 CNN

## Model Description
A small Convolutional Neural Network built with TensorFlow/Keras for 10-class CIFAR-10 image classification. It consists of 3 Conv2D (32, 64, 64 filters with 3x3 kernels and ReLU) + MaxPooling2D blocks, followed by Flatten, Dense(64, ReLU), Dropout(0.3), and a 10-unit softmax output layer (122,570 trainable parameters).

## Dataset
- Source: uoft-cs/cifar10 (Hugging Face Hub)
- Training samples: 50000 (10% used for validation during training)
- Test samples: 10000
- Classes (10): airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

## Intended Use
Educational demonstration of CNN training, evaluation, and model documentation on low-resolution (32x32) RGB images.

## Training Setup
- Framework: TensorFlow / Keras
- Optimizer: Adam (learning_rate=0.001)
- Loss: sparse_categorical_crossentropy
- Batch size: 64
- Epochs: 15
- Validation split: 0.1
- Random seed: 42
- Training time: 270.64s on CPU

## Evaluation Results
- Best Validation Accuracy: 0.7240
- Test Accuracy: 0.7235
- Test Loss: 0.8605

## Limitations
- Trained only on 32x32 pixel RGB images from CIFAR-10 without data augmentation or pretrained weights.
- Not suitable for high-resolution real-world images or classes outside the 10 CIFAR-10 categories.
