  1. ROC Curve (Receiver Operating Characteristic Curve)
Step 1: What is ROC?
ROC curve is a performance evaluation technique used to measure how well a classification model separates two classes.
For example, imagine you have a disease prediction model:
- 0 = Healthy
- 1 = Diseased
Your model predicts whether a plant is healthy or diseased.
But how do we know whether the model is performing well?
We use the ROC curve.
     2:Understand TPR and FPR
ROC curve uses two important measurements.
A. TPR – True Positive Rate
It tells us how many actual positive cases our model correctly predicted as positive.
Also called Sensitivity or Recall.
 B. FPR – False Positive Rate
It tells us how many actual negative cases were incorrectly predicted as positive.
    3: What is AUC?
AUC means Area Under the Curve.
It measures how well the model distinguishes positive and negative classes.
If your model gives AUC = 0.95, it has excellent ability to distinguish the two classes.
Remember: AUC is not the same as accuracy.
3. Random Forest for Regression
Step 1: What is Random Forest?
Random Forest is an ensemble learning algorithm that combines multiple Decision Trees to produce a better prediction.

It can be used for:
1. Classification – Predicting categories.
2. Regression – Predicting numerical values.
Step 1: What is Underfitting?
Underfitting happens when a machine learning model is too simple to learn the important patterns in the training data.
For example:
\Imagine you want to predict house prices.
But your model only considers house area and ignores other important patterns.
      What are parameters?
Parameters are values that the ML model learns automatically during training.
Example: Linear Regression.
       What are hyperparameters?
Hyperparameters are values that we set before or during model training to control how the model learns.
Examples:
- Number of trees
- Maximum depth
- Learning rate
- Number of neighbours (KNN)
- Number of boosting iterations
  What is hyperparameter tuning?
Hyperparameter tuning means finding the best hyperparameter values to improve model performance.
Two popular techniques:

1. GridSearchCV
Tests all specified combinations of hyperparameters.

2. RandomizedSearchCV
Tests a selected number of randomly sampled combinations.
