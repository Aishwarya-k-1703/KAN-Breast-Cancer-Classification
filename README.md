# KAN Breast Cancer Classification

## Overview

This project implements a Breast Cancer Classification model using **Kolmogorov-Arnold Networks (KAN)** and PyTorch. The model predicts whether a tumor is benign or malignant using the Wisconsin Breast Cancer Dataset.

The project demonstrates the complete machine learning pipeline including data preprocessing, feature scaling, model training, evaluation, and confusion matrix visualization.

---

## Dataset

**Dataset:** Wisconsin Breast Cancer Dataset

### Features

- Clump Thickness
- Cell Size Uniformity
- Cell Shape Uniformity
- Marginal Adhesion
- Single Epithelial Cell Size
- Bare Nuclei
- Bland Chromatin
- Normal Nucleoli
- Mitoses

### Target

- Benign
- Malignant

---

## Technologies Used

- Python
- PyTorch
- PyKAN
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib

---

## Workflow

1. Load and clean dataset
2. Handle missing values
3. Normalize features using StandardScaler
4. Split data into training and testing sets
5. Convert data into PyTorch tensors
6. Train KAN model
7. Evaluate model performance
8. Generate confusion matrix

---

## Model Configuration

| Parameter | Value |
|------------|---------|
| Hidden Neurons | 16 |
| Grid Size | 10 |
| K Value | 5 |
| Optimizer | Adam |
| Learning Rate | 0.0005 |
| Loss Function | BCEWithLogitsLoss |
| Epochs | 50 |

---

## Evaluation Metrics

- Accuracy
- Confusion Matrix

---

## Repository Structure

```text
KAN-Breast-Cancer-Classification/
│
├── README.md
├── Data.csv
├── Wisconsin.ipynb
└── confusion_matrix.png
```

---

## Results

The KAN model was trained for 50 epochs and evaluated on the test dataset. Performance was measured using classification accuracy and confusion matrix analysis.

---

## Future Improvements

- Hyperparameter tuning
- K-Fold Cross Validation
- Comparison with ANN and Random Forest
- Streamlit deployment
- Precision, Recall and F1-Score analysis

---

## Project Type

Machine Learning Learning Project

---

## License

This project is intended for educational and learning purposes.
