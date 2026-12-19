1. What is Ensemble Learning?
Ensemble Learning is a Machine Learning technique where we combine multiple ML models to create one powerful model.
In simple words:
Instead of depending on only one model, we combine several models to get better predictions.
How does Ensemble Learning work?
1. Take a dataset.
2. Train multiple ML models.
3. Each model makes its own prediction.
4. Combine all predictions.
5. Produce the final prediction.
   2. What is Bagging?
Bagging stands for:
BAGGING = Bootstrap Aggregating
Bagging is an Ensemble Learning technique in which we train multiple models independently using different random samples of the original dataset.
The final predictions are combined.
 3. What is Boosting?
Boosting is another Ensemble Learning technique.
In Boosting, multiple weak learners are combined to create a strong learner.
Important: Unlike Bagging, Boosting trains models sequentially. Each new model tries to improve the errors made by previous models.
What is a Weak Learner?
A weak learner is a model that performs slightly better than random guessing.
For example:
Suppose a model has 55% accuracy.
It is not a very powerful model, but it may contribute useful information.
  4. AdaBoost (Adaptive Boosting)
AdaBoost stands for Adaptive Boosting.
It is a boosting algorithm that gives more importance (weight) to incorrectly predicted training samples.
How does AdaBoost work?
1. Initially, all training samples receive equal weights.
2. Train the first weak learner.
3. Identify incorrectly predicted samples.
4. Increase the weights of incorrectly predicted samples.
5. Train the next weak learner with more focus on those samples.
   Example
Suppose we have 10 student records.
The first model predicts 7 correctly and 3 incorrectly.
AdaBoost gives more importance to those 3 incorrect records.
The second model focuses more on those difficult records.
 5. Gradient Boosting
Gradient Boosting is an Ensemble Learning algorithm that builds models sequentially by minimizing the errors of previous models.
It uses the concept of Gradient Descent to minimize a loss function.
  Step-by-step working
1. Start with an initial prediction.
2. Calculate the prediction error.
3. Train a new decision tree to predict the errors.
4. Add the new tree's contribution to the previous prediction.
5. Repeat the process.
6. Produce the final prediction.
   6. XGBoost
XGBoost stands for Extreme Gradient Boosting.
It is an optimized and regularized implementation of gradient boosting.
It is popular in machine learning competitions and structured/tabular datasets.
  Important features
- Regularization to control overfitting.
- Efficient tree-building.
- Handles missing values internally.
- Supports parallel computation of certain tree-building operations.
- Supports classification and regression.
   7. LightGBM
LightGBM stands for Light Gradient Boosting Machine.
It is a gradient boosting framework designed for efficient and fast training, especially on larger datasets.
Important features
- Fast training.
- Memory efficient.
- Supports large datasets.
- Uses histogram-based splitting.
- Grows trees leaf-wise by default.
   8. CatBoost
CatBoost stands for Categorical Boosting.
It is a gradient boosting algorithm particularly useful for datasets containing categorical features.
 9. What is Random Forest?
Now let's understand one of the most important algorithms.
Random Forest is an Ensemble Learning algorithm based on Bagging.
It combines multiple Decision Trees to make a final prediction.
