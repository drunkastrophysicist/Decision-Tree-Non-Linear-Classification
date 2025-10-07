Decision Tree – Non-Linear Classification
📘 Overview

This project demonstrates the use of a Decision Tree Classifier to perform non-linear classification on the Mushroom Classification Dataset from Kaggle. The goal is to predict whether a mushroom is edible or poisonous based on its physical features such as odor, color, and gill size.

This project follows the Task Phase objective of implementing a non-linear classification model using a dataset that is not linearly separable.

🧩 Dataset

Name: Mushroom Classification
Source: Kaggle – Mushroom Classification Dataset

Target Variable:

class → edible (e) or poisonous (p)

Features (examples):

cap-shape, cap-color, odor, gill-size, stalk-shape, spore-print-color, etc.
All features are categorical.
⚙️ Model Used

Algorithm: Decision Tree Classifier
Reason:
Decision Trees can handle non-linear relationships and categorical features efficiently. Unlike linear models (like Logistic Regression), trees can create complex decision boundaries by recursively splitting data based on feature values.

🧠 Steps Performed
Load the dataset (mushrooms.csv)
Encode categorical data using LabelEncoder
Split the dataset into training and testing sets
Train a Decision Tree Classifier
Test and evaluate the model
Visualize the decision tree and feature importance
🧮 Results
Accuracy: ~1.0 (The dataset is perfectly separable)
Classification Report: Shows precision and recall near 100% for both edible and poisonous classes.
📊 Visualizations
Decision Tree Diagram: Displays the top few decision splits of the tree.
Feature Importance Chart: Shows which mushroom features were most important in classification (e.g., odor, spore-print-color).
📦 Libraries Used
pandas
numpy
scikit-learn
matplotlib
▶️ How to Run (Google Colab)
Open a new Colab notebook.
Upload mushrooms.csv from Kaggle.
Copy and paste the full code from this repository.
Run all cells sequentially.
View accuracy, classification report, and visualizations.
