CIFAR-10 Image Classification using Artificial Neural Network (ANN)
📌 Project Overview

This project demonstrates image classification on the CIFAR-10 dataset using a basic Artificial Neural Network (ANN) implemented with TensorFlow and Keras.
Instead of using Convolutional Neural Networks (CNNs), this project focuses on a fully connected feedforward neural network (Multilayer Perceptron) to establish a baseline model for image classification.

🎯 Objectives

To understand image classification using a simple ANN

To preprocess and normalize image data

To train and evaluate a neural network on CIFAR-10

To analyze model performance using accuracy and loss curves

📂 Dataset

CIFAR-10 Dataset

60,000 color images (32×32 pixels)

10 classes:

Airplane

Automobile

Bird

Cat

Deer

Dog

Frog

Horse

Ship

Truck

Split:

50,000 training images

10,000 testing images

The dataset is automatically loaded using tf.keras.datasets.cifar10.

🧠 Model Architecture

The model is a fully connected neural network consisting of:

Flatten layer (32×32×3 → 3072)

Dense layer (512 neurons, ReLU)

Dense layer (256 neurons, ReLU)

Dense layer (128 neurons, ReLU)

Output layer (10 neurons, Softmax)

This architecture helps understand how ANN performs on image data without spatial feature extraction.

⚙️ Technologies Used

Python

TensorFlow

Keras

NumPy

Matplotlib

Google Colab

🚀 How to Run the Project

Open Google Colab

Create a new notebook

Copy and paste the provided Python code

Run all cells

The model will:

Load the dataset

Train the ANN

Display accuracy and loss graphs

Evaluate performance on test data

📊 Results

Training Accuracy: ~55–60%

Testing Accuracy: ~45–55%

Note: Lower accuracy is expected since ANN does not use convolutional layers, which are more suitable for image data.

📈 Visualization

Training vs Validation Accuracy

Training vs Validation Loss

These plots help analyze model learning behavior and overfitting.

🔍 Key Learnings

Importance of data normalization

Limitations of ANN for image classification

Need for CNNs for better spatial feature extraction

Understanding baseline models in deep learning

🔮 Future Enhancements

Replace ANN with CNN for higher accuracy

Add data augmentation

Implement confusion matrix

Compare ANN vs CNN performance

Hyperparameter tuning
