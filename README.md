# 😊 Happy vs 😢 Sad Image Classification

## Overview

This project is an image classification model that detects whether a person's facial expression is **Happy** or **Sad**. The model is built using TensorFlow's Sequential API and trained on a dataset containing images of happy and sad faces.

## Features

* Binary image classification (Happy / Sad)
* Built using TensorFlow and Keras
* Deep learning model with Sequential architecture
* Image preprocessing and normalization
* Model training, validation, and prediction

## Dataset

The dataset consists of two classes:

* Happy
* Sad

Images are organized in separate folders for each class and used for training and validation.

## Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* OpenCV
* Matplotlib

## Model Architecture

The model is implemented using TensorFlow's Sequential API and includes:

* Convolutional Layers (CNN)
* Max Pooling Layers
* Flatten Layer
* Dense Layers
* Output Layer with Sigmoid Activation

## Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/happy-sad-classification.git
cd happy-sad-classification
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Training the Model

Run the training script:

```bash
python train.py
```

The model will be trained using the dataset and saved for future predictions.

## Making Predictions

Run:

```bash
python predict.py
```

Provide an image path, and the model will classify the image as:

* Happy 😊
* Sad 😢

## Results

The model learns facial features and classifies emotions with good accuracy on the validation dataset.

## Project Structure

```text
happy-sad-classification/
│
├── data/
│   ├── happy/
│   └── sad/
│
├── train.py
├── predict.py
├── model.h5
├── requirements.txt
└── README.md
```

## Future Improvements

* Add more emotion classes (Angry, Surprise, Neutral, etc.)
* Improve accuracy with data augmentation
* Deploy as a web application
* Real-time emotion detection using webcam
