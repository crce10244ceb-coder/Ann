# Artificial Neural Network (ANN) — Classification and Regression

A machine learning project exploring Artificial Neural Networks for classification and regression tasks using TensorFlow, Keras, and Scikit-learn. This repository includes data preprocessing, model development, experimentation, hyperparameter tuning, and prediction workflows.

---

## Overview

This project demonstrates the implementation of Artificial Neural Networks for two machine learning problems:

- **Classification:** Predicting customer churn using customer-related features.
- **Regression:** Exploring neural networks for predicting continuous values through a salary regression task.

The project focuses on understanding neural network architecture, preprocessing techniques, model training, experimentation, and prediction.

## Projects

### Customer Churn Classification

An Artificial Neural Network model designed to predict whether a bank customer is likely to leave based on customer characteristics.

The workflow includes:

- Data preprocessing and cleaning
- Encoding categorical variables
- Feature scaling
- Neural network architecture development
- Model training and experimentation
- Prediction and evaluation

**Dataset:** Churn Modelling Dataset

### Salary Regression

An Artificial Neural Network regression workflow focused on predicting continuous salary values.

The workflow includes:

- Data preparation
- Model development using TensorFlow and Keras
- Regression-based prediction
- Model experimentation

## Technologies Used

| Technology | Application |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | Neural network development |
| Scikit-learn | Data preprocessing and ML utilities |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Streamlit | Application development |
| Jupyter Notebook | Experimentation and development |

## Repository Structure

```text
Ann/
├── Churn_Modelling.csv
├── experiments.ipynb
├── hyperparametertuningann.ipynb
├── prediction.ipynb
├── salaryregression.ipynb
├── app.py
├── model.h5
├── scaler.pkl
├── onehot_encoder_geo.pkl
├── label_encoder_gender.pkl
├── requirements.txt
└── README.md
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/crce10244ceb-coder/Ann.git
cd Ann
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Environment

**macOS and Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

Run the Streamlit application using:

```bash
streamlit run app.py
```

## Notebooks

| Notebook | Description |
|---|---|
| `experiments.ipynb` | ANN experiments for customer churn classification |
| `hyperparametertuningann.ipynb` | Hyperparameter experimentation and model optimization |
| `prediction.ipynb` | Model prediction workflow |
| `salaryregression.ipynb` | ANN regression experiments for salary prediction |

## Learning Objectives

- Understand the fundamentals of Artificial Neural Networks
- Implement neural networks using TensorFlow and Keras
- Apply preprocessing techniques to machine learning datasets
- Encode categorical features
- Scale numerical features
- Develop classification and regression models
- Experiment with neural network architectures and hyperparameters
- Build prediction pipelines
- Deploy machine learning models using Streamlit

## Author

**Chris Fernandes**

Computer Engineering  
Artificial Intelligence and Machine Learning

---

This repository is part of my journey in exploring machine learning and deep learning through hands-on implementation and experimentation.
