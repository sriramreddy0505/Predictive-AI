  1. What is DBSCAN Clustering?
Unsupervised Learning
DBSCAN stands for:
Density-Based Spatial Clustering of Applications with Noise.
Let's understand the name.
- Density-based: Groups points that are close together.
- Spatial: Works with the position or distance between data points.
- Clustering: Creates groups of similar points.
- Noise: Identifies points that don't belong to any cluster.
      How does DBSCAN work?
DBSCAN uses two important parameters.
1. Epsilon (eps)
Epsilon defines the maximum distance between two points for them to be considered neighbours.
For example:
If eps = 2, DBSCAN searches for neighbouring points within a distance of 2 units.
2. Min_samples
Minimum number of points required in an eps neighbourhood to form a dense region.
 2.What is Anomaly Detection?
Anomaly Detection means identifying unusual or abnormal data points that are different from normal observations.
Another name is Outlier Detection.
  Types of anomalies
There are three important types.
1. Point Anomaly
A single data point is very different from the other points.
Example: A normal transaction is ₹500, but one transaction is ₹5 lakh.
2. Contextual Anomaly
A value is unusual in a particular context.
Example:
- Temperature of 35°C in summer: Normal.
- Temperature of 35°C in winter: Could be unusual.
3. Collective Anomaly
A group or sequence of data points behaves unusually.
Example:
A machine normally produces 10 products per minute, but suddenly produces 100 products per minute continuously.
     3.What is Isolation Forest?
Anomaly Detection Algorithm
Isolation Forest is an unsupervised machine learning algorithm used to detect anomalies.
The main idea is very simple:
 Anomalies are easier to isolate than normal data points.
    How does Isolation Forest work?
It uses random decision trees.

Step-by-step:
1. Take a random sample of the dataset.
2. Randomly select a feature.
3. Randomly select a splitting value for that feature.
4. Divide the data into two groups.
5. Continue splitting until individual observations are isolated or a stopping condition is reached.
6. Repeat the process using multiple trees.
7. Calculate how easily each observation is isolated.
   4.What is Local Outlier Factor (LOF)?
Anomaly Detection Algorithm
LOF stands for Local Outlier Factor.
It identifies anomalies by comparing the local density of a data point with the density of its neighbouring points.
Let's understand this with a simple example.
Imagine two groups of people:
- Group A: People standing very close together.
- Group B: People standing somewhat far apart.
Now one person is standing much farther away from the people in Group A.
LOF checks how isolated that person is compared with their neighbours.
       How does LOF work?
LOF mainly uses the concept of local density.
Step 1: Find nearest neighbours
For each point, identify its nearest neighbouring points.
Step 2: Calculate reachability distance
It measures the effective distance between a point and its neighbour, taking the neighbour's k-distance into consideration.
Step 3: Calculate local reachability density
It measures how densely a point is surrounded by its neighbours.
Step 4: Calculate LOF score
It compares the average local density of neighbouring points with the local density of the current point.
