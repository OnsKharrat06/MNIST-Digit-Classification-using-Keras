# MNIST Digit Classification using Keras

A deep learning project that implements a neural network using TensorFlow/Keras to classify handwritten digits from the MNIST dataset.

## Overview

This project demonstrates how to build, train, and evaluate a neural network for image classification. The model is trained on the famous MNIST dataset, which contains 70,000 grayscale images of handwritten digits (0-9), each of size 28×28 pixels.

## Features

- **Data Preprocessing**: Automatic data loading, reshaping, normalization, and one-hot encoding
- **Deep Neural Network**: Multi-layer perceptron with 3 hidden layers
- **Training Visualization**: Plots showing training and validation accuracy/loss over epochs
- **High Accuracy**: Achieves ~96% accuracy on the test set

## Technologies Used

- **Python 3.11**
- **TensorFlow/Keras**: For building and training the neural network
- **NumPy**: For numerical operations
- **Matplotlib**: For data visualization

## Requirements

The project requires the following Python packages:

```sh
numpy
matplotlib
tensorflow
keras
```

## Installation

1. Clone this repository or download the project files
2. Install the required dependencies:

```bash
pip install numpy matplotlib tensorflow keras
```

## Usage

1. Open the Jupyter notebook `mnist-digit-classification-using-keras.ipynb`
2. Run all cells sequentially to:
   - Load and preprocess the MNIST dataset
   - Build the neural network model
   - Train the model
   - Visualize training performance

Alternatively, you can run the notebook in Google Colab or any Jupyter environment.

## Model Architecture

The neural network consists of:

- **Input Layer**: 784 neurons (28×28 flattened image pixels)
- **Hidden Layer 1**: 500 neurons with ReLU activation
- **Hidden Layer 2**: 500 neurons with ReLU activation
- **Hidden Layer 3**: 500 neurons with ReLU activation
- **Output Layer**: 10 neurons with Softmax activation (one for each digit class)

**Total Parameters**: ~1.4 million trainable parameters

## Training Configuration

- **Optimizer**: Adam (learning rate: 0.01)
- **Loss Function**: Categorical Crossentropy
- **Epochs**: 10
- **Training Samples**: 60,000
- **Test Samples**: 10,000
- **Batch Size**: Default (32)

## Results

After 10 epochs of training, the model achieves:

- **Training Accuracy**: ~96.87%
- **Validation Accuracy**: ~96.02%
- **Training Loss**: ~0.1268
- **Validation Loss**: ~0.2297

The training history shows consistent improvement in both accuracy and loss metrics, with the model successfully learning to classify handwritten digits.

## Project Structure

```ini
MNIST Digit Classification using Keras/
│
├── mnist-digit-classification-using-keras.ipynb  # Main Jupyter notebook
└── README.md                                       # This file
```

## Notebook Structure

The notebook is organized into four main tasks:

1. **Task 1: Data Loading** - Loads the MNIST dataset and splits it into training and test sets
2. **Task 2: Build the Model** - Constructs the sequential neural network architecture
3. **Task 3: Compile and Train the Model** - Configures the optimizer and trains the model
4. **Task 4: Evaluate and Visualize Performance** - Creates plots showing training metrics

## Author

**Ons Kharrat**

## 🔗 References

- [MNIST Dataset](http://yann.lecun.com/exdb/mnist/)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Keras Documentation](https://keras.io/)

---

