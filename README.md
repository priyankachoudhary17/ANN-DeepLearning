# ANN-DeepLearning

Project Overview

This project builds an Artificial Neural Network (ANN) model to predict whether a patient is likely to have heart disease based on clinical attributes such as age, cholesterol, blood pressure, and ECG results.

The goal is to demonstrate the full machine learning pipeline:

Data loading

Preprocessing

Feature scaling

Neural network design

Training and validation

Performance evaluation

Model saving

📂 Dataset

The dataset is a small tabular medical dataset commonly used for binary classification tasks.

Each row represents one patient.
The target column contains:

1 → Presence of heart disease

0 → No heart disease

⚙️ Technologies Used

Python

Pandas, NumPy

Scikit-learn

TensorFlow / Keras

Matplotlib, Seaborn

🪜 Step-by-Step Implementation
✅ Step 1: Importing Required Libraries

We first import all necessary packages.

Why these libraries:

Pandas / NumPy for data handling

Matplotlib / Seaborn for visualization

Scikit-learn for preprocessing, splitting data, and evaluation

TensorFlow/Keras for building the ANN model

✅ Step 2: Loading the Dataset

The CSV file is read into a Pandas DataFrame.

Why:

Converts raw data into a structured table

Makes exploration and manipulation easier

✅ Step 3: Exploratory Data Analysis (EDA)

We inspect:

Shape of the dataset

Column names and data types

Statistical summary

Missing values

Purpose:

Understand how large the dataset is

Detect null values

Check feature ranges

Spot possible anomalies

✅ Step 4: Splitting Features and Target

The input variables and output label are separated.

X contains all independent features

y contains the target column

Why:

Neural networks learn a mapping from features to outputs, so we separate them explicitly.

✅ Step 5: Train–Test Split

The dataset is divided into training and testing sets.

Typical ratio:

80 percent training

20 percent testing

Why:

The model must be evaluated on unseen data

Prevents memorization

Gives a fair estimate of real-world performance

✅ Step 6: Feature Scaling

All numeric features are standardized using StandardScaler.

This transforms values so that:

Mean = 0

Standard deviation = 1

Why scaling is critical for ANN:

Neural networks use gradient descent

Large-range features dominate small-range ones

Scaling improves convergence speed

Leads to more stable training

Important:

The scaler is fit only on training data and applied to test data to avoid data leakage.

✅ Step 7: Building the Neural Network

We create a Sequential ANN with:

Input layer connected to first hidden layer

Two hidden layers with ReLU activation

Dropout for regularization

One output neuron with Sigmoid activation

Architecture reasoning:

ReLU handles nonlinear patterns well

Two hidden layers allow learning complex relationships

Dropout reduces overfitting

Sigmoid is used for binary classification because it outputs probabilities between 0 and 1

✅ Step 8: Compiling the Model

We configure:

Optimizer: Adam

Loss function: Binary Crossentropy

Metric: Accuracy

Why:

Adam adapts learning rate automatically

Binary crossentropy is ideal for two-class problems

Accuracy is easy to interpret

✅ Step 9: Training the Model

The model is trained for several epochs with mini-batches.

We also keep aside part of the training data for validation.

Why:

Training data teaches the model

Validation data tracks generalization

Helps detect overfitting

Shows learning progress across epochs

✅ Step 10: Visualizing Training History

We plot:

Training accuracy

Validation accuracy

Purpose:

See if the model is improving

Identify overfitting or underfitting

Compare both curves

✅ Step 11: Model Evaluation

Predictions are generated on the test set.

Probabilities are converted into class labels using a 0.5 threshold.

Metrics computed:

Accuracy

Precision

Recall

F1-score

Why:

Accuracy shows overall correctness

Precision and recall matter in medical problems

F1 balances both

✅ Step 12: Confusion Matrix

A confusion matrix shows:

True Positives

True Negatives

False Positives

False Negatives

Why:

Gives deeper insight into classification behavior

Shows what type of errors the model makes

✅ Step 13: Saving the Model

The trained ANN is saved as an .h5 file.

Purpose:

Allows reuse without retraining

Makes deployment easier

Enables sharing
