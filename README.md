# 🐶 Dog Vision - Dog Breed Identification

A deep learning project that identifies the breed of a dog from an image using Transfer Learning with MobileNetV2 and TensorFlow/Keras.

## 📌 Project Overview

Have you ever looked at a dog and wondered what breed it is?

**Dog Vision** is an image classification project designed to predict the breed of a dog from an image. The model is trained on the Kaggle Dog Breed Identification dataset containing images belonging to 120 different dog breeds.

The project uses **MobileNetV2**, a pre-trained convolutional neural network, through transfer learning to classify dog images efficiently.

## 🎯 Objectives

- Identify the breed of a dog from an image.
- Build a multi-class image classification model.
- Use transfer learning with MobileNetV2.
- Train and evaluate the model using GPU acceleration.
- Generate predictions for unseen test images.
- Test the trained model on custom dog images.

## 🧠 Technologies Used

- Python
- TensorFlow 2.x
- Keras
- TensorFlow Hub
- NumPy
- Pandas
- Matplotlib
- Google Colab
- Google Drive
- MobileNetV2
- Transfer Learning

## 📊 Dataset

The project uses the **Dog Breed Identification dataset from Kaggle**.

The dataset contains:

- 120 dog breeds
- Approximately 10,000+ training images
- Approximately 10,000+ test images

Dataset source:

https://www.kaggle.com/c/dog-breed-identification

## 🏗️ Model Architecture

The project uses **MobileNetV2** as the base model.

### Transfer Learning

Instead of training a deep neural network from scratch, a pre-trained MobileNetV2 model is used to extract useful visual features from dog images.

The model then uses a classification layer to predict one of the 120 dog breeds.

### Input Size

```text
224 × 224 × 3
