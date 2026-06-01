# CNN for Handwritten Digit Recognition (MNIST)

BTech final year project — Bharath Institute of Higher Education and Research, 2025.

## Overview
A Convolutional Neural Network (CNN) built with PyTorch to classify handwritten digits from the MNIST dataset. The model is trained on 60,000 images and tested on 10,000 images across 10 digit classes (0–9).

## Results
| Metric | Value |
|--------|-------|
| Dataset | MNIST |
| Training samples | 60,000 |
| Test samples | 10,000 |
| Test accuracy | ~98.5% |
| Epochs | 10 |
| Optimizer | Adam |

## Model Architecture
```
Input (28x28 grayscale image)
    → Conv2D (32 filters, 3x3) → ReLU → MaxPool → Dropout
    → Conv2D (64 filters, 3x3) → ReLU → MaxPool → Dropout
    → Fully Connected (128 units) → ReLU → Dropout
    → Output (10 classes)
```

## Tech Stack
- Python 3.x
- PyTorch
- torchvision
- NumPy
- Matplotlib

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/vasanthreddylingala/CNN-MNIST-Digit-Recognition.git
cd CNN-MNIST-Digit-Recognition
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Run training**
```bash
python cnn_mnist.py
```
The MNIST dataset will download automatically on first run.

**4. Output**
- Training loss printed per epoch
- Final test accuracy printed after training
- Trained model saved as `mnist_cnn_model.pth`

## Key Concepts Used
- Convolutional layers for feature extraction
- MaxPooling for dimensionality reduction
- Dropout for regularization to prevent overfitting
- Adam optimizer for adaptive learning rate
- CrossEntropyLoss for multi-class classification

## Author
Vasanth Reddy Lingala
BTech Computer Science — Bharath Institute of Higher Education and Research, 2025
GitHub: https://github.com/vasanthreddylingala
