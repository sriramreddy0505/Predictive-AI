   1.What is Cross Validation?
Cross Validation is a technique used to evaluate how well a machine learning model performs on different portions of the dataset.
Normally, we divide data into:
- Training data – used to train the model.
- Testing data – used to evaluate the model on unseen data.
But one train-test split may give a misleading result.
That's why we use Cross Validation.
2.What is MSE (Mean Squared Error)?
MSE is an evaluation metric used to measure the prediction errors of a regression model.
It calculates the average of squared differences between actual values and predicted values.
   3.What is Lasso Regression?
Lasso stands for Least Absolute Shrinkage and Selection Operator.
Lasso Regression is a type of Linear Regression that uses regularization to reduce unnecessary feature coefficients.
 Some features may not contribute much to the prediction.
Lasso can reduce some feature coefficients to exactly zero.
  What is Alpha?
Alpha controls the strength of regularization.
  When alpha increases, coefficients generally shrink more.
  4.What is LassoCV?
Now we come to the important concept.
LassoCV = Lasso Regression + Cross Validation.
Normally, in Lasso, you manually select alpha.
ex:
 from sklearn.linear_model import Lasso
 lasso = Lasso(alpha=0.1)
But how do you know whether 0.1 is the best alpha?
You may not know.
That's why we use LassoCV.
5.What is MSE Path?
This is an important concept when working with LassoCV.
MSE Path means the Mean Squared Error values calculated for different alpha values across different cross-validation folds.
          6.What is ElasticNet Regression?
ElasticNet Regression combines two regularization techniques:
1. Lasso Regression (L1).
2. Ridge Regression (L2).
Why combine these two?
Lasso can select features by making some coefficients zero. Ridge shrinks coefficients but generally does not make them exactly zero.
ElasticNet combines both advantages.
 What is L1 ratio?
L1 ratio controls the balance between Lasso and Ridge.
  7.What is ElasticNetCV?
ElasticNetCV = ElasticNet Regression + Cross Validation.
Remember:
- LassoCV selects the best alpha.
- ElasticNetCV selects the best alpha and L1 ratio from the tested combinations.
  
