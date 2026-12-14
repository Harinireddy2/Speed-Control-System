# 🚦 Speed Control System – Traffic Sign Recognition

## Project Overview
The Speed Control System is a Deep Learning-based project that uses Convolutional Neural Networks (CNN) to recognize and classify traffic signs. It identifies 43 different traffic sign categories to support road safety and speed-limit awareness.

## Objectives
- Recognize different traffic signs from images.
- Classify 43 traffic sign categories.
- Improve traffic sign identification using Deep Learning.
- Support safer driving through traffic sign awareness.

## Technologies Used
- Python
- TensorFlow & Keras
- CNN (Convolutional Neural Network)
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Project Workflow
1. Dataset Collection
2. Image Loading and Visualization
3. Image Resizing (30 × 30)
4. Data Shuffling and Preprocessing
5. Train-Validation Split
6. One-Hot Encoding
7. CNN Model Building
8. Data Augmentation
9. Model Training
10. Model Evaluation and Prediction

## Dataset
The project uses the German Traffic Sign Recognition Benchmark (GTSRB) dataset, containing 43 traffic sign classes.

## Model Architecture
A CNN model is developed using:
- Convolutional Layers
- Max Pooling Layers
- Batch Normalization
- Flatten Layer
- Dense Layers
- Dropout
- Softmax Activation

##  Model Evaluation
The model is evaluated using:
- Accuracy
- Classification Report
- Training and Validation Accuracy
- Prediction Results

## How to Run
1. Clone this repository:
   ```bash
   git clone YOUR_REPOSITORY_URL
   ```
2. Install the required libraries:
   ```bash
   pip install tensorflow numpy pandas opencv-python matplotlib scikit-learn pillow
