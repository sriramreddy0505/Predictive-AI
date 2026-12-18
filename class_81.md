1. What is Binary Classification?
Binary Classification is a Machine Learning technique used to predict one of two possible classes.
Binary means only TWO outputs.
ex:Imagine you have 1,000 emails. You want to identify which emails are spam and which are not spam.
   2. What is a Decision Tree?
A Decision Tree is a supervised Machine Learning algorithm used for both classification and regression.
It works like a flowchart.
It makes decisions based on questions.
ex:1. Is the person's income greater than ₹30,000?
2. Does the person have a job?
3. Does the person have interest in the product?
Based on these conditions, the decision tree predicts Buy or Not Buy.
   3. What is Entropy?
Entropy is used to measure the impurity or uncertainty in a dataset.
In simple words, entropy tells us how mixed the classes are.
Let's understand with an example.
Imagine you have 10 sheep:
- 5 Healthy
- 5 Diseased
Both classes are equally distributed. So uncertainty is high.
Now imagine:
- 10 Healthy
- 0 Diseased
There is no uncertainty because all sheep belong to one class.
  4. What is Gini Impurity?
Gini Impurity is another technique used by Decision Trees to measure impurity.
It tells us how likely it is that a randomly selected sample would be incorrectly classified if its class were assigned according to the class distribution in that node.
Both Entropy and Gini help a Decision Tree choose the best feature to split the dataset.
 5.What is Pre-Pruning?
Pre-Pruning means stopping the Decision Tree from growing too much during training.
Imagine a tree keeps creating more and more branches.
It may learn even small unnecessary details from the training data.
This can cause Overfitting.
Pre-pruning controls the growth of the tree.
    6. What is Post-Pruning?
Post-Pruning means first allowing the Decision Tree to grow and then removing unnecessary branches.

For example:
1. Build a large Decision Tree.
2. Check its performance.
3. Identify unnecessary branches.
4. Remove those branches.
5. Keep a simpler tree that generalizes better.
In Scikit-learn, one popular technique is Cost Complexity Pruning.
  7.What is Decision Tree Classifier?
A Decision Tree Classifier is used when the output is a category or class.

Examples:
- Spam / Not Spam
- Healthy / Diseased
- Buy / Not Buy
- Loan Approved / Rejected
  
