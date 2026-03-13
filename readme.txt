 Spam Message Classification 

## Project Objective

 The objective of this project is to build a machine learning model that can automatically classify email or text messages as Spam or Not Spam. Spam messages usually contain unwanted advertisements, fraudulent offers, or malicious links, which can be harmful to users. In this project, machine learning techniques are used to analyze the text content of messages and identify patterns that distinguish spam messages from legitimate ones. The system converts text messages into numerical features using a text processing technique and then trains a classification model to detect spam messages.The goal is to demonstrate how Natural Language Processing (NLP) and machine learning algorithms can be applied to solve real-world problems like email filtering and spam detection.

## Dataset Information

Dataset used: **SMS Spam Collection Dataset**

Main columns used in the dataset:

  Column   Description
  -------- ---------------------
  v1       Label (ham or spam)
  v2       SMS message content

After preprocessing:

  Column          Description
  --------------- ---------------------------------------
  target          Binary label (0 = Not Spam, 1 = Spam)
  sms             Original message
  processed_sms   Cleaned message used for training

Dataset file required:

    spam.csv

## Technologies Used

Pandas – Used for loading and handling the dataset
NumPy – Used for numerical operations
Scikit-learn – Used for machine learning algorithms and evaluation
TF-IDF Vectorizer – Used to convert text data into numerical features
Multinomial Naive Bayes – Machine learning algorithm used for classification
Matplotlib & Seaborn - Data visualization

## Project Workflow

#  Data Loading - The dataset is loaded using **Pandas** and unnecessary columns are
removed.
    
# Data Preprocessing

Text preprocessing includes:
-   Converting text to lowercase
-   Removing numbers and special characters
-   Keeping only alphabetical characters

This improves model performance by reducing noise.

#  Machine Learning Pipeline

The project uses a Scikit‑learn Pipeline that combines:

1.  TF‑IDF Vectorizer
2.  Multinomial Naive Bayes Classifier

Pipeline structure:

    TF-IDF Vectorization → Naive Bayes Classifier

# Model Evaluation

The model is evaluated using:

-   Cross‑Validation
-   Accuracy Score
-   Classification Report
-   Confusion Matrix

These metrics help understand how well the model performs in detecting
spam messages.


# Visualization

A Confusion Matrix Heatmap is generated to visualize:
-   True Positives
-   True Negatives
-   False Positives
-   False Negatives

This helps analyze model performance visually.

#  Important Feature Extraction

The program identifies words strongly associated with spam messages using TF‑IDF scores.

Examples may include words like:
-   free
-   win
-   cash
-   prize
-   call

These keywords are commonly found in spam messages.


# Predicting New Messages

The program includes a function that allows classification of new SMS messages.

Example:

Message:

    Win cash prize now!!! Call immediately

Output:

    Spam | Confidence: 98%

## Outcome

The project successfully demonstrates how machine learning can be used to detect spam messages automatically.
 - The model can classify messages into Spam or Not Spam based on their content.
 - Text data was successfully converted into numerical features using TF-IDF vectorization.
 - The Multinomial Naive Bayes classifier performed well for the spam classification task.
 - The system allows users to test the model with custom messages interactively.

## Author
  
  Manvendra Singh


