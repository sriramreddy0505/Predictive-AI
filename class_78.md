1. What is KNN?
KNN stands for K-Nearest Neighbors.
KNN is a supervised machine learning algorithm used for:
- Classification
- Regression
KNN works based on the similarity between data points.

Simple example:
Imagine you have two types of fruits:
- Apple
- Orange
You receive a new fruit, but you don't know its category.
KNN checks the nearest fruits based on their features, such as weight and size.
  2. How does KNN work?
KNN follows five important steps:
1. Collect the dataset
    First, collect the training data.
2. Choose K value
    Example: K = 3 or K = 5.
3. Calculate distance
    Calculate the distance between the new point and existing data points.
4. Find nearest neighbors
    Select the K closest data points.
5. Make prediction
    Use majority voting for classification or average for regression.

     3. Euclidean Distance
Euclidean distance is one of the most commonly used distance metrics in KNN.
It calculates the straight-line distance between two points.
formula:
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
   4. Manhattan Distance
Manhattan distance is another distance measurement method used in KNN.
It calculates distance by adding the absolute differences between coordinates.
  formula:
d=|x_2-x_1|+|y_2-y_1|
    5. Training Phase in KNN
In many machine learning algorithms, training means the model learns parameters from the training dataset.
But KNN is different.
KNN is called a lazy learning algorithm.
Why?
Because KNN does not build a complicated mathematical model during training. It mainly stores the training dataset.
     6. Prediction Phase in KNN
Prediction phase is where KNN actually performs its main calculations.
Suppose:
K = 3
New data point = (4, 5)
KNN performs these operations:
1. Takes the new data point.
2. Calculates its distance from all training data points.
3. Sorts the distances.
4. Selects the nearest 3 points.
5. Checks their classes.
6. Predicts the majority class.
   7.Advantages of KNN
1. Easy to understand and implement.
2. Simple mathematical concept.
3. No complicated training process.
4. Supports classification and regression.
5. Can work with multiclass classification.
6. No strong assumption about the data distributi
