   1. What is XGBoost?
XGBoost stands for Extreme Gradient Boosting.
It is an ensemble machine learning algorithm based on Decision Trees.
It uses the boosting technique to combine multiple weak learners (usually small decision trees) and create a strong predictive model.
Simple example:
Imagine you want to predict whether a student will pass or fail.
- Tree 1 makes some predictions.
- Tree 2 learns from the mistakes of Tree 1.
- Tree 3 learns from the remaining mistakes.
- More trees are added to improve predictions.
Finally, all trees contribute to the final prediction.
  2. What is Boosting?
Before understanding XGBoost, we need to understand boosting.
Boosting is an ensemble learning technique.
It combines multiple weak learners sequentially to create a strong learner.
Example:
Suppose we have 100 students and want to predict their results.
- First model predicts 70 correctly.
- Second model focuses on the errors from the first model.
- Third model improves the remaining errors.
The final model combines the learning from these trees.
 3. What is XGBoost Classifier?
XGBoost Classifier is used when the target variable is categorical.
It predicts classes or categories.
Examples
- Email: Spam or Not Spam
- Disease: Healthy or Diseased
- Student: Pass or Fail
- Customer: Purchased or Not Purchased
Important: Classification predicts categories, not continuous numerical values.
    4. What is XGBoost Regression?
XGBoost Regression is used when the target variable is continuous numerical data.
Examples
- House price prediction.
- Sheep weight prediction.
- Stock price estimation.
- Temperature prediction.
- Sales prediction.
  
