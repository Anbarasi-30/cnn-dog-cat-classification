
# Dog and Cat Image Classification Using CNN

## Project Title
Development of a Convolutional Neural Network (CNN) for Dog–Cat Image Classification Using Three Convolutional Layers.

## Introduction
This project uses a Convolutional Neural Network (CNN) to classify images into two categories: cats and dogs.

The model is developed using Python and TensorFlow/Keras.

## Dataset
The Cats vs Dogs dataset is loaded using TensorFlow Datasets.

A subset of the dataset is used for training and validation to reduce execution time.

## Technologies Used
- Python
- TensorFlow
- Keras
- TensorFlow Datasets
- Matplotlib
- Google Colab

## CNN Architecture
The model contains exactly three convolutional layers:

1. First Conv2D layer – 32 filters
2. Second Conv2D layer – 64 filters
3. Third Conv2D layer – 128 filters

Additional layers:
- MaxPooling2D
- Flatten
- Dense
- Dropout
- Sigmoid output layer

## Model Training
- Image size: 96 × 96 pixels
- Optimizer: Adam
- Loss function: Binary Crossentropy
- Epochs: 3
- Batch size: 32

## Results
The model was evaluated using validation accuracy and validation loss.

The notebook also generates a graph comparing training accuracy and validation accuracy.

## How to Run
1. Open the notebook using Google Colab.
2. Run the cells in order.
3. Wait for the dataset to load.
4. Train and evaluate the CNN model.

## Conclusion
This project demonstrates how a CNN with three convolutional layers can be used for binary image classification of cats and dogs.
