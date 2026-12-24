# Deep Learning Assignment 1: Data, NumPy and Neural Network Basics

A Jupyter notebook covering the foundations of deep learning: data preprocessing with Pandas, vectorised NumPy, and logistic regression with gradient descent. It was completed for a university Deep Learning course (Lectures 1–4).

## Contents

| Part | Topic | What it covers |
|------|-------|----------------|
| 0 | What is deep learning? | AI vs ML vs DL, structured and unstructured data, network types, why deep learning took off |
| 1 | Data preprocessing | Missing values, duplicates and impossible rows, label, ordinal and one-hot encoding, stratified splitting, standardisation without data leakage |
| 2 | NumPy and vectorisation | Boolean masks, sigmoid and its derivative, image reshaping, row normalisation, stable softmax, loop vs `np.dot` timing, L1 and L2 loss |
| 3 | Neural network basics | Forward pass, cross-entropy loss and cost, numerical derivatives, chain rule, gradient descent and learning rates |

## Highlights

- In the recorded run, `np.dot` was about **743× faster** than a Python loop on vectors of 1,000,000 elements. The exact figure depends on the machine.
- Missing `Calories` values are filled with the median because the distribution appears right-skewed.
- With learning rates of 0.01, 0.1, 0.9 and 1.1, gradient descent shows slow convergence, smooth convergence, oscillating convergence and divergence.

## Datasets

- **Workout data:** 169 records of duration, pulse, maximum pulse and calories, embedded in the notebook.
- **Breast cancer data:** loaded from `sklearn.datasets.load_breast_cancer`.

## Requirements

- Python 3
- NumPy, Pandas, Matplotlib, scikit-learn
- Jupyter Notebook or Google Colab

## How to run

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook assignment-1.ipynb
```

Then choose **Run All**. You can also upload the notebook to Google Colab.

## Project structure

```
.
├── assignment-1.ipynb
└── README.md
```
