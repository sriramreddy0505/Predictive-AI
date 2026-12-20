1.K-Means Clustering
 What is K-Means?
K-Means is an Unsupervised Machine Learning algorithm used to divide a dataset into K different clusters.
   Important K-Means terminology
1. Cluster
A group of similar data points.

2. Centroid
The centre point of a cluster.
For example, if a cluster contains 10 flowers, the centroid represents the average feature values of those flowers.

3. Euclidean Distance
It measures the straight-line distance between two data points.

4. Inertia
Inertia measures the sum of squared distances between each data point and its assigned cluster centroid.
K-Means tries to minimize inertia. Lower inertia means points are closer to their assigned centroids, but it doesn't automatically mean the clusters are better overall.
2.What is Hierarchical Clustering?
Hierarchical Clustering is an Unsupervised Machine Learning algorithm that groups similar data points into clusters by creating a hierarchy.
Unlike K-Means, it does not require you to specify the final number of clusters at the beginning when building a full hierarchy.
      3.What is Linkage?
Linkage tells the algorithm how to calculate the distance between two clusters.
There are four important types.
1. Single Linkage
Distance between the two closest points in different clusters.
2. Complete Linkage
Distance between the two farthest points in different clusters.
3. Average Linkage
Average distance between all pairs of points in two clusters.
4. Ward Linkage
  4. Introduction to IRIS
The IRIS dataset is a famous, beginner-friendly dataset used in Machine Learning.
It contains information about three different types of Iris flowers.

 The dataset contains:
- 150 total flower records.
- 3 flower species.
- 50 records for each species.
- 4 numerical features.
       5.What does the IRIS dataset do?
We use this dataset to understand and practice Machine Learning algorithms.
For example:
Imagine you receive a new flower with these measurements:
- Sepal length = 5.1
- Sepal width = 3.5
- Petal length = 1.4
- Petal width = 0.2
Can we identify which flower species it belongs to?
Yes!
We can use Machine Learning algorithms to predict its species.
Some algorithms:
- Logistic Regression
- KNN
- Decision Tree
- Random Forest
- SVM
- K-Means Clustering
- Hierarchical Clustering
Important difference: Classification algorithms use the known species labels to learn. Clustering algorithms group similar flowers without using those labels.
Merges clusters in a way that minimizes the increase in within-cluster variance.
