# Breast Cancer Classification using K-Nearest Neighbors (KNN)

A machine learning project that classifies breast tumors as **Malignant (M)** or **Benign (B)** using the **K-Nearest Neighbors (KNN)** algorithm. The project demonstrates data understanding, exploratory data analysis, preprocessing, feature scaling, model development, evaluation, and visualization of classification results.

---

## Project Objective

The objective of this project is to develop a K-Nearest Neighbors (KNN) classification model capable of predicting whether a breast tumor is malignant or benign based on diagnostic measurements. The project also demonstrates the importance of feature scaling for distance-based machine learning algorithms.

---

## Dataset

**Dataset Name:** Breast Cancer Wisconsin Diagnostic Dataset

**Source:** Kaggle

**Dataset Link:**

https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data

> **Note:** The dataset is not included in this repository. Please download it from Kaggle and place it inside the `data/` directory.

---

## Project Structure

```text
breast-cancer-classification-knn/
│
├── notebook/
│   └── breast-cancer-classification-knn.ipynb
│
├── data/
│
├── images/
│   ├── confusion-matrix.png
│   ├── correlation-matrix.png
│   ├── diagnosis-distribution.png
│   ├── radius-mean-vs-diagnosis.png
│   └── texture-mean-vs-diagnosis.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Libraries Used

```python
pandas
numpy
matplotlib
scikit-learn
```

---

## Methodology

The project follows a structured machine learning workflow:

1. Import the required libraries.
2. Load and inspect the dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Remove unnecessary columns.
5. Encode the target variable.
6. Standardize numerical features using StandardScaler.
7. Split the dataset into training and testing sets (80:20).
8. Train a K-Nearest Neighbors classifier (K = 5).
9. Predict tumor classifications.
10. Evaluate the model using classification metrics.
11. Visualize the classification performance.

---

## Exploratory Data Analysis

The following analyses were performed:

- Missing value analysis
- Duplicate record detection
- Diagnosis distribution
- Correlation matrix
- Radius Mean vs Diagnosis
- Texture Mean vs Diagnosis

---

## Model Development

A K-Nearest Neighbors (KNN) classifier was developed to classify breast tumors based on diagnostic measurements.

### Target Variable

- Diagnosis

### Preprocessing Steps

- Removed unnecessary columns (`id` and `Unnamed: 32`, if present)
- Encoded the diagnosis labels
- Standardized numerical features using StandardScaler
- Split the dataset into training and testing sets
- Trained the KNN classifier using **K = 5**

---

## Model Evaluation

The model was evaluated using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix

These metrics provide a comprehensive evaluation of the classifier's performance.

---

## Results

The KNN classifier achieved high classification performance and accurately distinguished between malignant and benign tumors.

Key observations include:

- Most tumors were correctly classified with very few misclassifications.
- Feature scaling significantly improved KNN performance by ensuring all features contributed equally to distance calculations.
- Diagnostic measurements such as radius and texture were effective predictors of tumor type.

---

## Visualizations

### Diagnosis Distribution

![Diagnosis Distribution](images/diagnosis-distribution.png)

---

### Correlation Matrix

![Correlation Matrix](images/correlation-matrix.png)

---

### Radius Mean vs Diagnosis

![Radius Mean vs Diagnosis](images/radius-mean-vs-diagnosis.png)

---

### Texture Mean vs Diagnosis

![Texture Mean vs Diagnosis](images/texture-mean-vs-diagnosis.png)

---

### Confusion Matrix

![Confusion Matrix](images/confusion-matrix.png)

---

## Conclusion

This project developed a K-Nearest Neighbors (KNN) classifier to predict whether a breast tumor is malignant or benign using diagnostic measurements. After preprocessing the data, encoding the target variable, and applying feature scaling, the model achieved strong performance based on accuracy, precision, recall, and F1-score. Feature scaling proved essential because KNN relies on distance calculations, ensuring that all features contribute fairly during classification.

---


## Setup & Installation

### Clone the repository

```bash
git clone https://github.com/Avinash0717/breast-cancer-classification-knn.git
```

### Navigate to the project

```bash
cd breast-cancer-classification-knn
```

### Create a virtual environment

```bash
python -m venv .venv
```

### Activate the virtual environment

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Download the dataset

Download the Breast Cancer Wisconsin Diagnostic Dataset from Kaggle and place:

```
data.csv
```

inside:

```
data/
```

### Run the notebook

```bash
jupyter notebook
```

Open:

```
notebook/breast-cancer-classification-knn.ipynb
```

---

## Author

**Avinash Rajput**

B.Tech Computer Science Engineering

VIT Bhopal University
