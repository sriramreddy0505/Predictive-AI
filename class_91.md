  1. What is PCA?
PCA stands for Principal Component Analysis.
PCA is an unsupervised machine learning technique used for dimensionality reduction.
      2. Why do we use PCA?
There are several reasons to use PCA.
1. Dimensionality reduction: Reduce the number of features.
2. Reduce complexity: Make datasets easier to process.
3. Visualization: Convert high-dimensional data into 2D or 3D.
4. Reduce multicollinearity: Create uncorrelated principal components.
5. Improve computational efficiency: Some algorithms can train faster with fewer features.
6. Noise reduction: Removing low-variance components can sometimes remove noise.
Example
Imagine you have a dataset with 50 features.
- Without PCA: Model processes 50 features.
- With PCA: Model may process only 10 features.
This can reduce computation, depending on the dataset and model.
       Why is variance important in PCA?
PCA tries to find directions in the data that capture the maximum variance.
Generally, more variance means more information about how the observations differ, although not necessarily more predictive information.
  3. What is Covariance?
Covariance measures how two variables change together.
Let's understand with examples.
Positive covariance:
When one variable increases, another variable also tends to increase.
Example:
- Height increases.
- Weight generally increases.
Negative covariance:
When one variable increases, another tends to decrease.
Example:
- Product price increases.
- Demand may decrease.
  6. What is an Eigenvector?
This is one of the most important concepts in PCA.
An eigenvector is a special direction in a mathematical transformation that does not change its direction when the matrix acts on it.
It may change in length, but its direction stays the same.
  What is an Eigenvalue?
An eigenvalue represents the amount of scaling associated with its eigenvector.
In PCA, an eigenvalue tells us how much variance exists along the corresponding principal component.
