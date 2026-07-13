# Handwritten Digit Recognition

A machine learning project that recognizes handwritten digits using a neural network built with TensorFlow and Keras. This project trains a model on the MNIST dataset and can make predictions on custom handwritten digit images.

## Overview

This project implements a deep learning solution to classify handwritten digits (0-9) with high accuracy. It uses a sequential neural network model trained on the MNIST dataset and demonstrates how to make predictions on new, custom digit images.

## Features

- **MNIST Dataset**: Uses TensorFlow's built-in MNIST dataset with 60,000 training images and 10,000 test images
- **Deep Neural Network**: Multi-layer dense neural network with ReLU and Softmax activation functions
- **Image Processing**: OpenCV-based image preprocessing and inversion for accurate predictions
- **Model Evaluation**: Evaluates model performance with accuracy and loss metrics
- **Custom Predictions**: Predicts handwritten digits from custom PNG images

## Requirements

- Python 3.x
- TensorFlow
- NumPy
- Pandas
- OpenCV (cv2)
- Matplotlib

Install dependencies using:
```bash
pip install tensorflow numpy pandas opencv-python matplotlib


handwritten-digit-recognition/
├── main.py              # Main script with model training and prediction
├── 1.png               # Sample digit image 1
├── 2.png               # Sample digit image 2
├── 3.png               # Sample digit image 3
├── 4.png               # Sample digit image 4
└── README.md           # Project documentation

How It Works
1. Data Loading and Normalization
Python
mnist = tf.keras.datasets.mnist
(x_train, y_train), (x_test, y_test) = mnist.load_data()
x_train = tf.keras.utils.normalize(x_train, axis=1)
x_test = tf.keras.utils.normalize(x_test, axis=1)
The MNIST dataset is loaded and pixel values are normalized to the range [0, 1].

2. Model Architecture
The neural network consists of:

Input Layer: Flattens 28×28 pixel images
Hidden Layer 1: 128 neurons with ReLU activation
Hidden Layer 2: 128 neurons with ReLU activation
Output Layer: 10 neurons with Softmax activation (one for each digit 0-9)
3. Model Training
Optimizer: Adam
Loss Function: Sparse Categorical Crossentropy
Metric: Accuracy
Epochs: 3 (adjustable to prevent overfitting)
4. Prediction on Custom Images
The model reads PNG images (1.png, 2.png, 3.png, 4.png), inverts the colors for proper model input, and predicts the digit value.

Usage
Training and Testing
Run the main script to train the model and evaluate its performance:

bash
python main.py
The script will:

Load and normalize the MNIST dataset
Train the neural network for 3 epochs
Evaluate the model on test data
Display accuracy and loss metrics
Make predictions on custom digit images (1.png through 4.png)
Display each image with its predicted digit value
Output Example
Code
The predicted value is: 2
The predicted value is: 7
The predicted value is: 1
The predicted value is: 9
Model Performance
The model achieves high accuracy on the MNIST test set. The exact accuracy depends on the number of training epochs and can be adjusted by modifying the epochs parameter in model.fit().

Note on Overfitting
As mentioned in the code, increasing epochs beyond 11 may lead to overfitting on the training data. The current implementation uses 3 epochs for a balance between accuracy and generalization.

Custom Images
To test with your own handwritten digit images:

Save your images as PNG files (e.g., 5.png, 6.png)
Modify the range in the loop: for x in range(1, 5): to for x in range(1, 7):
Run the script
Important: Ensure your images are:

PNG format
Similar style to MNIST digits (hand-drawn, black digits on white background)
Approximately 28×28 pixels or resizable to that size
Image Preprocessing
The script automatically:

Reads the image using OpenCV
Extracts the first channel (grayscale)
Inverts the colors (black to white, white to black) to match MNIST format
Normalizes the image for model input
Displays the processed image using Matplotlib
Technologies Used
TensorFlow/Keras: Deep learning framework
OpenCV: Image processing
NumPy: Numerical computations
Pandas: Data manipulation
Matplotlib: Data visualization
Future Enhancements
Increase model accuracy with more layers or epochs
Implement data augmentation
Add model persistence (save/load trained models)
Create a GUI for user-friendly predictions
Support for additional image formats (JPG, BMP)
Implement batch prediction
License
This project is open source and available for educational purposes.

Author
Created by saloni90000000

Acknowledgments
MNIST Dataset from TensorFlow
TensorFlow and Keras documentation
OpenCV documentation
