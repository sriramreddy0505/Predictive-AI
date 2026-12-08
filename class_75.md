 1. What is Logistic Regression?
Logistic Regression is a Supervised Machine Learning algorithm used for classification problems.
It predicts the probability of an input belonging to a particular class.
   Where do we use Logistic Regression?
1. Email spam detection (Spam / Not Spam).
2. Disease prediction (Disease / No Disease).
3. Customer churn (Leave / Stay).
4. Loan approval (Approved / Rejected).
5. Student results (Pass / Fail).
    2. What is the Sigmoid Function?
The Sigmoid Function is the most important concept in Logistic Regression.
It converts any real number into a value between 0 and 1.4
 3. What is Convex and Non-Convex?
These concepts are related to optimization and finding the minimum loss during model training.
 A. Convex function
A Convex function has a bowl-shaped curve.
It has one global minimum in a convex region.
Global minimum: The lowest point of the entire function.
 B. Non-Convex function
A Non-Convex function can have multiple valleys and peaks.
and it can contain:
- Local minimum.
- Global minimum.
- Local maximum.
- Multiple valleys.
  4.What is the Loss Function in Logistic Regression?
Loss Function measures how far the model's predictions are from the actual answers.
Logistic Regression commonly uses Log Loss (Binary Cross-Entropy).
5.What is a Confusion Matrix?
A Confusion Matrix is used to evaluate classification model performance.
It compares:
- Actual values.
- Predicted values.
  Let's take a disease prediction example.

1. True Positive (TP)
- Actual: Disease.
- Predicted: Disease.
- Correct prediction.
2. True Negative (TN)
- Actual: No Disease.
- Predicted: No Disease.
- Correct prediction.
3. False Positive (FP)
- Actual: No Disease.
- Predicted: Disease.
- Incorrectly predicted positive.
  6.7. Performance Metrics and Their Formulas
Performance Metrics help us understand how well our model is performing.
There are five important metrics.
A. Accuracy
Accuracy tells us how many predictions are correct out of all predictions.
 B. Precision
Precision tells us how many predicted positive cases are actually positive.
C. Recall (Sensitivity)
Recall tells us how many actual positive cases the model correctly identified.
D. F1 Score
F1 Score is the harmonic mean of Precision and Recall.
E. Specificity
Specificity measures how many actual negative cases were correctly identified.
