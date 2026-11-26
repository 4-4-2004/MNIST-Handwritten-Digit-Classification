# MNIST Handwritten Digit Classification

## Project Overview
This project implements and compares three deep learning architectures — **Convolutional Neural Network (CNN), Recurrent Neural Network (RNN), and Long Short-Term Memory (LSTM)** — for handwritten digit classification using the MNIST dataset.

The objective is to evaluate how different neural network architectures perform on image classification and compare their accuracy, loss, and classification performance.

## Problem Statement
Handwritten digit recognition is a computer vision task that involves identifying numerical digits (0–9) from grayscale images. This project explores how different deep learning models learn patterns from handwritten digits and evaluates their performance on unseen data.

## Dataset
The MNIST dataset contains:

- 60,000 training images
- 10,000 testing images
- 10 digit classes (0–9)
- Image dimensions: 28 × 28 pixels
- Grayscale images

The dataset is loaded using `torchvision.datasets.MNIST`.

## Models Implemented

### 1. Convolutional Neural Network (CNN)
CNN is designed for image data and extracts spatial features through convolutional and pooling layers.

### 2. Recurrent Neural Network (RNN)
The images are represented as sequences of rows, allowing the RNN to learn sequential patterns from the image.

### 3. Long Short-Term Memory (LSTM)
LSTM is a recurrent architecture with memory mechanisms designed to capture sequential dependencies and retain relevant information.

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Model Performance

| Model | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| CNN | 99.22% | **99.11%** |
| RNN | 95.46% | 95.55% |
| LSTM | 98.65% | 98.12% |

### Accuracy Comparison

![Model Accuracy Comparison](results/accuracy_comparison.png)

## Confusion Matrices

### CNN
![CNN Confusion Matrix](results/cnn_confusion_matrix.png)

### RNN
![RNN Confusion Matrix](results/rnn_confusion_matrix.png)

### LSTM
![LSTM Confusion Matrix](results/lstm_confusion_matrix.png)

## Key Findings

- CNN achieved the highest test accuracy of **99.11%**, demonstrating strong performance in extracting spatial features from handwritten digit images.
- LSTM achieved **98.12%** test accuracy, outperforming the basic RNN.
- RNN achieved **95.55%** test accuracy.
- CNN produced the fewest misclassifications among the three models.
- The results demonstrate that architecture selection can significantly influence classification performance.

## Conclusion

The comparative analysis shows that CNN performed best on the MNIST handwritten digit classification task, achieving 99.11% test accuracy. LSTM was the second-best performer, while the basic RNN achieved the lowest accuracy among the three.

CNN's ability to extract spatial features makes it particularly effective for image classification tasks. This project provided practical experience in implementing deep learning architectures, training models using PyTorch, evaluating classification performance, and comparing model results.

## Project Structure

```text
MNIST-Handwritten-Digit-Classification/
│
├── MNIST_Digit_Classification.ipynb
├── requirements.txt
├── README.md
│
├── models/
│   ├── cnn_model.pth
│   ├── rnn_model.pth
│   └── lstm_model.pth
│
└── results/
    ├── accuracy_comparison.png
    ├── cnn_confusion_matrix.png
    ├── rnn_confusion_matrix.png
    └── lstm_confusion_matrix.png
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/4-4-2004/MNIST-Handwritten-Digit-Classification.git
```

### 2. Navigate to the project folder

```bash
cd MNIST-Handwritten-Digit-Classification
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `MNIST_Digit_Classification.ipynb` and run the notebook cells.

## Author

**Sonal Mishra**

BCA Graduate | Aspiring Data Scientist

[GitHub Profile](https://github.com/4-4-2004)
