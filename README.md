# iris-quantum-classifier
A beginner-friendly Quantum Machine Learning project using Qiskit and a Variational Quantum Classifier to classify Iris flowers.

# Iris Quantum Classifier

A beginner-friendly Quantum Machine Learning (QML) project using **Qiskit** to classify Iris flowers with a **Variational Quantum Classifier (VQC)**.

The model distinguishes between Iris Setosa and Iris Versicolor using petal length and petal width, demonstrating classical data preprocessing, quantum feature encoding, parameterized quantum circuits, and classical optimization.

## Project Overview

This project explores how quantum circuits can be used for a simple supervised classification task.

The pipeline includes:
- Dataset preparation and binary classification
- Feature normalization
- Quantum angle encoding
- Variational quantum circuit construction
- Parameter optimization using COBYLA
- Model evaluation using classification metrics

## Objectives

- Implement a simple Quantum Machine Learning classifier using Qiskit.
- Encode classical data into qubits using rotation gates.
- Explore trainable quantum circuits.
- Evaluate a quantum classifier on a real-world dataset.

## Dataset

**Dataset:** Iris Flower Dataset  
**Source:** `sklearn.datasets`

| Property | Description |
|---|---|
| Original samples | 150 |
| Selected classes | Iris Setosa, Iris Versicolor |
| Selected samples | 100 |
| Features | Petal length, Petal width |
| Training samples | 80 |
| Testing samples | 20 |

The original three-class dataset was converted into a binary classification problem.

## Methodology

### 1. Data Preprocessing
- Selected Iris Setosa and Iris Versicolor.
- Extracted petal length and petal width.
- Split the data into training and testing sets.
- Scaled features to the range [0, π].

### 2. Quantum Feature Encoding

Angle encoding was used to represent classical feature values in quantum states using RY rotation gates.

### 3. Variational Quantum Circuit

The circuit consists of:
- Two qubits
- RY feature encoding gates
- Trainable RY rotation gates
- CNOT entangling gates

### 4. Optimization

The COBYLA classical optimizer adjusts the trainable circuit parameters to minimize Mean Squared Error (MSE).

### 5. Measurement and Classification

The Pauli-Z expectation value is used as the circuit output.

The output is converted into a binary class prediction using a threshold of zero.

## Results

| Metric | Result |
|---|---:|
| Initial Loss | 2.2730 |
| Final Loss | 0.0310 |
| Test Accuracy | 100% |
| Precision | 1.00 |
| Recall | 1.00 |
| F1-Score | 1.00 |

The model correctly classified all 20 samples in the test set.

**Note:** These results are based on a small test set and do not establish that quantum models outperform classical machine learning models.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- NumPy
- Pandas
- Scikit-learn
- SciPy
- Matplotlib
- Google Colab

## How to Run

### On Google Colab

Open the notebook:

`iris_quantum_classifier.ipynb`

Upload it to Google Colab and execute the cells sequentially.

