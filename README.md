# MNIST Digit Classification using TensorFlow & Keras

## Overview
This repository contains a deep learning project for classifying handwritten digits (0-9) using the famous MNIST dataset. The project is implemented in Python using TensorFlow and Keras, demonstrating the end-to-end workflow of a neural network pipeline: data loading, visualization, preprocessing, model building, training, and evaluation.

## Features
* **Data Loading & Visualization:** Fetches the MNIST dataset (60,000 training images and 10,000 testing images) directly via Keras and visualizes sample images using Matplotlib.
* **Data Preprocessing:** Normalizes pixel values (scaling 0-255 down to 0.0-1.0) to help the model converge faster and applies one-hot encoding to the target labels.
* **Model Architecture:** Uses a simple Multi-Layer Perceptron (Sequential) with the following structure:
  * `Flatten`: Converts 28x28 2D image matrices into 784-element 1D arrays.
  * `Dense` (Hidden Layer): 128 neurons utilizing the `ReLU` (Rectified Linear Unit) activation function.
  * `Dense` (Output Layer): 10 neurons utilizing the `Softmax` activation function to output class probabilities.
* **Training:** The model is compiled with the `adam` optimizer and `categorical_crossentropy` loss function. It is trained for 5 epochs using a batch size of 32.
* **Evaluation:** The model achieves approximately **97.3% accuracy** on the unseen test dataset.

## Prerequisites
To run this project, make sure you have the following libraries installed:
* Python 3.x
* TensorFlow (>= 2.0)
* Matplotlib
* Jupyter Notebook (if running the `.ipynb` files directly)

## Getting Started
1. Clone this repository to your local machine.
2. Install the required dependencies using pip:
   ```bash
   pip install tensorflow matplotlib jupyter
