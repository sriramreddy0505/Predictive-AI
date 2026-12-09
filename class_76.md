1. Logistic Regression
1.1 What is Logistic Regression?
Definition: Logistic Regression is a supervised Machine Learning algorithm used to predict categorical outcomes.
In simple words, Logistic Regression predicts which category an input belongs to.
The algorithm learns the relationship between study hours and the result.

1.2 How does Logistic Regression work?
It calculates a probability between 0 and 1.
For example:
- Probability = 0.90 → 90% chance of Pass.
- Probability = 0.20 → 20% chance of Pass.
  1.3Decision boundary
The model uses a threshold to classify the prediction.
Usually, the default threshold is 0.5.
- Probability greater than or equal to 0.5 → Class 1
- Probability less than 0.5 → Class 0
   2.1 What is OVR?
OVR stands for One-vs-Rest. It is a strategy used to solve multiclass classification problems.
Suppose we have five classes:
1. Healthy
2. Nitrogen Deficiency
3. Kalium
4. Magnesium
5. Boron
How can a binary classifier classify five different categories?
OVR solves this problem by creating one binary classifier for each class
 Important: OVR is a classification strategy, not a separate learning algorithm. It allows binary classifiers such as Logistic Regression to handle multiple classes.
  3.1 What is GridSearchCV?
GridSearchCV is a hyperparameter tuning technique in Scikit-learn.
It searches through different parameter combinations and identifies the best combination based on cross-validation performance.
  Hyperparameter: A setting selected before or during model tuning.

Examples:
- C
- penalty
- solver
- max_iter
    3.2 Why do we need GridSearchCV?
Suppose we build a Logistic Regression model.
We don't know which value of C gives the best performance.
We can test different values:
C = [0.01, 0.1, 1, 10, 100]
GridSearchCV tests these values using cross-validation.
 4.1 What is a Classification Report?
A Classification Report is used to evaluate the performance of a classification model.
It provides four important metrics:
1. Precision
2. Recall
3. F1-score
4. Support
   
