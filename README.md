🍅 Tomato Leaf Disease Classification Using CNN
📌 Overview

This project focuses on the automatic classification of tomato leaf diseases using Convolutional Neural Networks (CNNs).
The system analyzes leaf images and predicts the disease category, helping support early detection and prevention in agriculture.

The model is trained on labeled tomato leaf images and follows a complete computer vision pipeline, from data preprocessing to real-time inference.

🎯 Objectives

Detect and classify multiple tomato leaf diseases from images

Build an end-to-end deep learning pipeline using CNNs

Apply computer vision techniques for agricultural disease detection

Enable fast and reliable prediction for practical use cases

🧠 Diseases Covered

Early Blight

Late Blight

Leaf Mold

Septoria Leaf Spot

Healthy Leaves

🛠️ Tech Stack

Python

TensorFlow / Keras

OpenCV

NumPy

Matplotlib

📂 Project Structure
Tomato-Disease-Classification/
│
├── data/
│   ├── train/
│   └── val/
│
├── model.py
├── train.py
├── predict.py
├── requirements.txt
└── README.md

⚙️ Methodology

Data Preprocessing

Image resizing and normalization

Data augmentation (rotation, zoom, flipping)

Model Architecture

Convolutional layers with ReLU activation

MaxPooling and Batch Normalization

Fully connected dense layers

Softmax output for multi-class classification

Training & Validation

Categorical cross-entropy loss

Adam optimizer

Validation-based performance monitoring

Inference

Load trained model

Predict disease class and confidence score for new images

🚀 How to Run the Project
1️⃣ Install Dependencies
pip install -r requirements.txt

2️⃣ Train the Model
python train.py

3️⃣ Run Inference
python predict.py

📊 Results

Achieves strong accuracy on validation data

Effectively distinguishes between visually similar diseases

Robust against variations in lighting and leaf orientation

🌱 Applications

Smart agriculture systems

Crop disease monitoring

Precision farming solutions

Early-stage plant health assessment

🔮 Future Improvements

Transfer learning using ResNet or MobileNet

Grad-CAM visual explanations

Web or mobile deployment (Flask / FastAPI)

Edge deployment using TensorFlow Lite
