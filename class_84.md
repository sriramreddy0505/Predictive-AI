1. What is AdaBoost?
AdaBoost stands for Adaptive Boosting.
It is an Ensemble Learning algorithm that combines multiple weak learners to create one strong learner.
Step 1: What is a weak learner?
A weak learner is a simple ML model that performs better than random guessing but may make several prediction mistakes.
Usually, AdaBoost uses a Decision Tree with only one split.
This is called a Decision Stump.
   2. AdaBoost Classification
Step 1: What is AdaBoost Classification?
AdaBoost Classification is used to predict categorical outputs.
Examples:
- Disease / No Disease
- Yes / No
- Fraud / Not Fraud
- Pass / Fail
Its main goal is to improve classification by combining multiple weak classifiers.
    3. AdaBoost Regression
Now let's move from Classification to Regression.
Step 1: What is AdaBoost Regression?
AdaBoost Regression is used to predict continuous numerical values.
Examples:
- House prices
- Car prices
- Student marks
- Sheep weight
- Monthly sales
      4. Gradient Boosting – Introduction?
Step 1: What is Gradient Boosting?
Gradient Boosting is an Ensemble Learning technique that builds decision trees sequentially.
Each new tree tries to reduce the errors made by the existing ensemble.
It uses the concept of Gradient Descent to minimize a loss function.
   Understand the Gradient Descent concept
Gradient Descent is an optimization technique used to minimize a loss function.
For example:
Imagine you want to find the minimum value of a mathematical function.
The algorithm takes steps in the direction that decreases the loss.
In Gradient Boosting:
1. Calculate the current prediction error.
2. Calculate the negative gradient of the loss function.
3. Train a new tree to predict that negative gradient.
4. Add the new tree's contribution to the existing model.
5. Repeat.
For squared-error regression, the negative gradient corresponds to the residual.
   5. Gradient Boosting Regression
Step 1: What is Gradient Boosting Regression?
Gradient Boosting Regression is used to predict continuous numerical values.

Examples:
- House price prediction.
- Stock price prediction.
- Sheep weight prediction.
- Sales prediction.
- Temperature prediction.
It builds multiple regression trees sequentially to minimize a regression loss function.
