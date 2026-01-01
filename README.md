# Exercise 1 of "Into To Computer Vision" (83551) course in BIU - Fully Connected Neural Network (From Scratch)

This repository contains my implementation of a multi-layer Fully Connected Neural Network for image classification on the CIFAR-10 dataset. 
The project was built entirely from scratch using **Python** and **NumPy**, without relying on high-level deep learning frameworks like PyTorch or TensorFlow.

## Features:
* **From Scratch Implementation:** Manual implementation of forward and backward propagation (backpropagation) and gradient descent.
* **Optimization:** Implemented **SGD** and **Adam** optimizers manually.
* **Hyperparameter Tuning:** Used different strategies to optimize learning rates, regularization, and network architecture.
* **Architecture:** 3-Layer Fully Connected Network (Input $\to$ Hidden $\to$ Hidden $\to$ Output).

## Results:
* **Dataset:** CIFAR-10 (49,000 training images, 1,000 validation, 1,000 test).
* **Performance:** Achieved **~54% accuracy** on the test set using a pure Fully Connected architecture (without Batch Normalization or Dropout).

## Used: 
* Python 3
* NumPy
* Matplotlib (for visualization)
