# AI/ML Interview Preparation --- Stage 1 & Stage 2

**Prepared for:** Santosh Yadav

This guide contains the most popular AI & Machine Learning interview
questions with concise, interview-ready answers.

------------------------------------------------------------------------

# Stage 1 --- AI Foundations

## 1. What is Artificial Intelligence?

**Answer:** AI is the field of computer science that enables machines to
perform tasks requiring human intelligence such as learning, reasoning,
decision-making, perception, and language understanding.

## 2. AI vs ML vs DL vs LLM

  Term   Meaning
  ------ ----------------------------------
  AI     Intelligent systems
  ML     Learns from data
  DL     Neural networks
  LLM    Transformer-based language model

## 3. Types of AI

-   Narrow AI: Exists today (ChatGPT, Siri)
-   General AI: Human-level intelligence (research)
-   Super AI: Theoretical

## 4. AI by Functionality

-   Reactive
-   Limited Memory
-   Theory of Mind
-   Self-aware

## 5. What is Machine Learning?

ML is a subset of AI where algorithms learn patterns from historical
data to make predictions without explicit programming.

## 6. Traditional Programming vs ML

-   Traditional: Rules + Data → Output
-   ML: Data + Output → Learned Rules

## 7. Types of ML

-   Supervised Learning
-   Unsupervised Learning
-   Reinforcement Learning

## 8. Supervised Learning

Uses labeled data to predict known outputs.

Examples: House price, Spam detection.

## 9. Unsupervised Learning

Finds hidden patterns in unlabeled data.

Example: Customer segmentation.

## 10. Reinforcement Learning

An agent learns by maximizing rewards through interaction with an
environment.

## 11. Training vs Test Data

-   Training: Teach the model
-   Testing: Evaluate generalization

Typical split: 80/20.

## 12. Feature vs Label

-   Feature = Input variable
-   Label = Target output

## 13. Model Training

The process of updating model parameters to minimize prediction error.

## 14. Inference

Using a trained model to make predictions on new data.

## 15. Overfitting

The model memorizes training data and performs poorly on unseen data.

Prevention: More data, regularization, cross-validation.

## 16. Underfitting

The model is too simple to learn meaningful patterns.

## 17. Bias vs Variance

-   High Bias → Underfitting
-   High Variance → Overfitting

## 18. What is a Model?

A mathematical representation that maps inputs to outputs.

## 19. What is a Dataset?

A structured collection of observations used for training and
evaluation.

## 20. AI Project Lifecycle

1.  Data Collection
2.  Data Cleaning
3.  Feature Engineering
4.  Model Training
5.  Evaluation
6.  Deployment

------------------------------------------------------------------------

# Stage 2 --- Machine Learning

## 1. What is Machine Learning?

ML enables systems to learn patterns from historical data and make
predictions.

## 2. ML Pipeline

1.  Collect Data
2.  Clean Data
3.  Engineer Features
4.  Train Model
5.  Evaluate
6.  Deploy & Monitor

## 3. Supervised Learning

Uses labeled data for regression and classification.

## 4. Unsupervised Learning

Discovers hidden patterns in unlabeled data.

## 5. Regression vs Classification

  Regression        Classification
  ----------------- --------------------
  Predict numbers   Predict categories
  Price             Spam

## 6. Linear Regression

Predicts continuous values using the best-fit line.

Formula: y = mx + c

## 7. Logistic Regression

A classification algorithm that predicts probabilities between 0 and 1.

## 8. Decision Tree vs Random Forest

-   Decision Tree: Single model
-   Random Forest: Multiple trees using bagging

## 9. What is XGBoost?

An optimized gradient boosting algorithm that sequentially corrects
previous errors.

## 10. Why XGBoost?

-   Higher accuracy
-   Regularization
-   Handles missing values
-   Excellent for tabular data

## 11. Feature Engineering

Creating meaningful variables from raw data.

Examples: - Age from DOB - Average Order Value - Days Since Last
Purchase

## 12. Numerical vs Categorical Features

-   Numerical: Age, Salary
-   Categorical: City, Gender

## 13. One-Hot Encoding

Converts categorical values into binary columns.

## 14. Train/Test Split

Separate data into training and testing before modeling.

## 15. Cross Validation

Repeatedly trains and validates on different folds for reliable
evaluation.

## 16. Data Leakage

Future or test information accidentally enters training.

Prevention: - Split first - Fit preprocessing only on training data

## 17. Imbalanced Dataset

One class has far fewer samples.

Example: - Genuine: 98,000 - Fraud: 2,000

## 18. Accuracy

Correct predictions divided by total predictions.

## 19. Precision

Correct predicted positives divided by all predicted positives.

Use when false positives matter.

## 20. Recall

Correctly detected positives divided by all actual positives.

Use when missing positives is dangerous.

## 21. F1 Score

Harmonic mean of Precision and Recall.

Best for imbalanced datasets.

## 22. ROC-AUC

Measures how well a classifier separates positive and negative classes.

0.5 = Random, 1.0 = Perfect.

## 23. MAE vs RMSE

-   MAE: Average absolute error
-   RMSE: Penalizes large errors more

## 24. Confusion Matrix

               Pred +   Pred -
  ---------- -------- --------
  Actual +         TP       FN
  Actual -         FP       TN

## 25. Customer Churn ML Design

Features: - Purchase Frequency - Average Order Value - Days Since Last
Order - Complaint Count

Model: XGBoost

Metrics: ROC-AUC, Precision, Recall, F1

Deployment: FastAPI + Monitoring

------------------------------------------------------------------------

# Most Important Interview Definitions

  Term           One-Line Answer
  -------------- ---------------------------------------
  AI             Machines performing intelligent tasks
  ML             Learning from data
  DL             Neural networks
  LLM            Transformer-based language model
  Feature        Input variable
  Label          Target output
  Precision      Correct predicted positives
  Recall         Found actual positives
  F1             Balance of precision & recall
  ROC-AUC        Class separation ability
  XGBoost        Sequential gradient boosting
  Data Leakage   Test/future data entering training
  Overfitting    Memorizes training data
  Underfitting   Too simple to learn
