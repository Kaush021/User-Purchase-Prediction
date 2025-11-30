# **User Purchase Prediction Using Machine Learning**

This project predicts whether a user will make a purchase based on behavioral and demographic features.
The experiment was implemented in **Google Colab** as part of *Experiment 10* and includes data preprocessing, feature engineering, model training, and evaluation.

# **Project Overview**

The goal of this experiment is to build a machine learning model that can classify whether a user is likely to purchase a product.

This involves:

* Cleaning and preparing user activity/demographic data
* Extracting useful features
* Training ML models
* Evaluating model accuracy
* Analyzing predictions


##  **Features Implemented**

* Data loading and preprocessing
* Handling missing and noisy data
* Feature normalization and encoding
* Implementation of ML models
* Accuracy calculation
* Prediction visualization
* Interpretation of results


##  **Model Used**

Common ML models used for purchase prediction include:

* **Logistic Regression**
* **Decision Tree / Random Forest**
* **Naive Bayes**
* **Custom-implemented classifier (no sklearn version on request)**

Your notebook includes at least one model-based classification workflow.


##  **Project Structure**

 User_Purchase_Prediction
- purchase_prediction.ipynb   # Main Colab code
- dataset.csv (optional)      # Input data used for training/testing
- README.md                   # Project documentation
- outputs/ (optional)         # Result graphs, tables, screenshots



##  **Colab Notebook**

Use the following link to view or run the model in Google Colab:

https://colab.research.google.com/drive/1YMEExTfyVIFbwShg8wcwg24g96Zwh_qW?usp=sharin



## **Results**

The model outputs:

* Accuracy Score
* Prediction results (0 = No Purchase, 1 = Purchase)
* Graphs / tables (if included)

These results help understand how user patterns influence purchase behavior.


##  **Observations**

* Data quality and feature selection strongly affect performance.
* Behavioral attributes (e.g., time spent, clicks) show higher influence than demographics alone.



##  **Conclusion**

The purchase prediction model successfully classifies user intent with good accuracy.
This experiment demonstrates how machine learning can support e-commerce decision-making by identifying users most likely to convert.
