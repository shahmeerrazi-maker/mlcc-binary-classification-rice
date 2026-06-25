# mlcc-binary-classification-rice
Binary classification model built with TensorFlow/Keras to distinguish between Cammeo and Osmancik Turkish rice varieties using MLCC dataset. Includes logistic regression, feature normalization, and evaluation using accuracy, precision, recall, and AUC.
Binary Classification of Rice Varieties
Project Name

Binary Classification of Rice Grains Using Logistic Regression

Description

This project demonstrates how to build a binary classification model using logistic regression to distinguish between two varieties of Turkish rice: Cammeo and Osmancik.

The dataset contains measurements extracted from rice grain images, including geometric and shape-based features such as area, perimeter, eccentricity, and axis lengths. The goal is to train a machine learning model that can accurately classify rice grains into one of the two species.

The project is based on Google’s Machine Learning Crash Course and uses TensorFlow/Keras for model training and evaluation.

Objectives
Load and explore a real-world dataset of rice grain measurements
Perform data preprocessing and normalization using Z-scores
Build a logistic regression model using Keras
Train and evaluate the model using accuracy, precision, recall, and AUC
Compare models trained with a subset of features vs. all features
Evaluate generalization using validation and test datasets
Dataset

The dataset includes the following features:

Area
Perimeter
Major Axis Length
Minor Axis Length
Eccentricity
Convex Area
Extent
Class (Cammeo or Osmancik)

Source:
Cinar, I. and Koklu, M. (2019)
Classification of Rice Varieties Using Artificial Intelligence Methods
International Journal of Intelligent Systems and Applications in Engineering

Technologies Used
Python
TensorFlow / Keras
Pandas
NumPy
Matplotlib / Plotly
Google ML Education Library (ml_edu)
Model Overview

The model is a logistic regression classifier implemented using a single dense layer with a sigmoid activation function.

Key components:

Loss Function: Binary Crossentropy
Optimizer: RMSprop
Evaluation Metrics: Accuracy, Precision, Recall, AUC
Workflow
Load dataset from CSV
Select relevant numerical features
Normalize features using Z-score standardization
Encode labels (Cammeo = 1, Osmancik = 0)
Split data into training, validation, and test sets
Train logistic regression model
Evaluate performance on validation set
Train extended model with all features
Compare performance between models
Test final model on unseen data
Results
Baseline model accuracy: ~90% on validation data
Full-feature model accuracy: ~91% on validation data
AUC: ~0.97–0.98 for both models
Minimal improvement when using all features due to feature correlation
Key Insights
Normalization improves model stability and performance
A small subset of features can perform nearly as well as all features
Logistic regression performs well for linearly separable data
AUC is a better metric than accuracy for threshold-independent evaluation
Conclusion

This project demonstrates the effectiveness of logistic regression for binary classification tasks on structured data. It also highlights the importance of feature selection, normalization, and proper evaluation using validation and test sets.

License

This project is based on educational material from Google ML Crash Course and uses a dataset provided under CC0 license.
