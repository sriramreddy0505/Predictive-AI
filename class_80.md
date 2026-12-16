1. What is SVM?
SVM stands for Support Vector Machine.

SVM is a supervised machine learning algorithm used for two major tasks:
1. Classification – predicting categories or classes.
2. Regression – predicting continuous numerical values.
For example:
- Classification: Is an email spam or not spam?
- Classification: Is a plant leaf healthy or diseased?
- Regression: What will be the price of a house?
- Regression: What will be tomorrow's temperature?
SVM tries to find the best decision boundary that separates data points or predicts numerical values.
      2.What is Support Vector Classifier (SVC)?
SVC = Support Vector Classifier.
SVC is used for classification problems.
It predicts which category a given input belongs to.
you want to predict whether a new fruit is an apple or orange.
SVC learns from the training data and creates a decision boundary.
 What is Epsilon (ε)?
This is one of the most important concepts in SVR.

Epsilon defines a tolerance range around the predicted regression line.
- Errors inside the epsilon tube are not penalized.
- Errors outside the tube contribute to the loss.
  3.What is an SVM Kernel?
A kernel helps SVM handle data that cannot be separated easily using a straight line.
Suppose your dataset contains two classes arranged in circular patterns.
A straight line cannot properly separate them.
     4.Important SVM hyperparameters
     Understanding C
C controls the trade-off between a wider margin and classification errors.
- Small C: More tolerance for training errors, often a wider margin.
- Large C: Stronger penalty for training errors, often a narrower margin.
Understanding Gamma
Gamma is especially important for RBF, polynomial, and sigmoid kernels.
- Low gamma: Each point has a broader influence.
- High gamma: Each point has a more local influence.
    5.Advantages and disadvantages
Advantages
1. Works well with high-dimensional data.
2. Can handle linear and nonlinear patterns.
3. Uses support vectors to define the model.
4. Can perform well with smaller and medium-sized datasets.
5. Supports classification and regression.
Disadvantages
1. Training can be slow on large datasets.
2. Feature scaling is important.
3. Choosing the right kernel can be difficult.
4. Hyperparameter tuning can take time.
5. Less interpretable than simple linear models.
Too much gamma can cause overfitting.
