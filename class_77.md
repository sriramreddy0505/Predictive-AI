    1.What is Imbalanced Data?
Imbalanced data means one class has significantly more observations than another class.
For example, imagine a bank fraud detection dataset containing 1,000 transactions.
 Here:
- Majority class = Normal (Class 0).
- Minority class = Fraud (Class 1).
This is called an imbalanced dataset.
Why is imbalanced data a problem?
Suppose a model predicts every transaction as Normal.
 The accuracy is 95%, but the model cannot identify even one fraudulent transaction!
Therefore, accuracy alone is not sufficient for imbalanced classification.
   2.What is Stratified Train-Test Split?
Stratified splitting maintains approximately the same class distribution in both training and testing datasets.
For example:
Original dataset:
- 950 Normal transactions.
- 50 Fraud transactions.
  What does stratify=y do?
It maintains the target class proportions in both datasets.
For imbalanced classification, this is generally a good practice.
3.What is Stratified K-Fold Cross-Validation?
Cross-validation is a technique used to evaluate model performance across multiple training and validation splits.
Suppose we use 5-fold cross-validation.
The dataset is divided into five parts.
What is Stratified K-Fold?
Normal K-Fold divides the data into folds.
Stratified K-Fold maintains the class distribution in every fold.
For imbalanced datasets, Stratified K-Fold is generally preferable.
  4.What is Hyperparameter Tuning?
Before understanding GridSearchCV, let's understand two important terms.
Parameters: Values that the model learns during training.
Examples:
- Coefficients.
- Intercept.
Hyperparameters: Values that we provide before training the model.
Examples in Logistic Regression:
- C
- penalty
- solver
- class_weight
- max_iter
What is C in Logistic Regression?
C controls the strength of regularization.
Regularization helps prevent overfitting.
C value	Meaning
  What is GridSearchCV?
GridSearchCV automatically tests different hyperparameter combinations and identifies the best combination according to a scoring metric.
For imbalanced classification, we can use roc_auc as our scoring metric.
  Important: GridSearchCV must only use training data. Keep the test data separate until final evaluation.
  5. What is a Dummy Model?
This is a very important concept.
A Dummy Model is a baseline model.
It does not learn meaningful relationships between input features and the target. Instead, it follows a simple prediction strategy.
Why do we need it?
Imagine:
- Dummy Model accuracy = 95%.
- Logistic Regression accuracy = 94%.
Can we say Dummy Model is better?
No!
We need to compare precision, recall, F1-score and ROC-AUC too.
6.What is ROC Curve?
ROC stands for Receiver Operating Characteristic.
ROC Curve is used to evaluate how well a classification model separates positive and negative classes across different classification thresholds.
A lower threshold generally identifies more positive cases but may also produce more false positives.
A higher threshold generally reduces positive predictions but may miss more actual positives.
What is AUC?
AUC stands for Area Under the Curve.
It represents the area under the ROC curve.
AUC is a ranking metric: it measures how well the model ranks positive examples above negative examples.
Important: A high AUC does not automatically mean that the model has good precision or recall at the default threshold of 0.5.
