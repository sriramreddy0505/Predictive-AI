 
1. What is data preprocessing?
Data preprocessing means preparing raw data before giving it to a Machine Learning algorithm.
Real-world datasets may contain:
- Missing values.
- Duplicate records.
- Categorical data (text).
- Different numerical ranges.
- Incorrect data types.
- Unnecessary columns.
Machine Learning algorithms generally need clean numerical data.
Data preprocessing is the process of converting raw data into a suitable format for Machine Learning.
 2. What is encoding?
Encoding means converting categorical (text) data into numerical values.
Why do we need encoding?
Because most traditional ML algorithms cannot directly calculate mathematical operations on text values.
 There are different types of encoding.
A. Label Encoding
Label Encoding assigns a numerical value to each category.
Important: Label encoding is useful for categories with a meaningful order. For unordered categories, assigning numbers can accidentally suggest an order that does not exist.
B. One-Hot Encoding
One-Hot Encoding creates separate columns for each category.
 3. What is training data and testing data?
Suppose you have 1,000 records.
You divide them into two parts:
- Training data: 80% (800 records).
- Testing data: 20% (200 records).
Training data: Used to teach the Machine Learning model.
Testing data: Used to evaluate how well the trained model performs on data it has not seen before.
ex:from sklearn.model_selection import train_test_split
X = data[['Age']]
y = data['Salary']
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42)
print(X_train.shape)
print(X_test.shape)
print(y_train.shape)
print(y_test.shape)

 What is sklearn.preprocessing?
sklearn.preprocessing is a module inside Scikit-learn.
It provides tools to prepare your data before model training.
5. What is a scaler?
A scaler is used to transform numerical features so that they have comparable scales.
here:
- Age ranges from 22 to 30.
- Salary ranges from 25,000 to 40,000.
The difference between these numerical ranges is very large.
Some Machine Learning algorithms are affected by feature scales.
We use scaling to help them.
A. StandardScaler
StandardScaler transforms data so that the mean is approximately 0 and the standard deviation is approximately 1.
  - fit() = Learns the mean and standard deviation from training data.
- transform() = Applies the learned scaling.
- fit_transform() = Learns and applies scaling together.
Important: Always fit the scaler on training data only. Never fit it on the complete dataset before splitting, because that causes data leakage.
 B. MinMaxScaler
MinMaxScaler usually transforms numerical values into a range between 0 and 1.
   What is Cross-Validation?
Cross-validation is a technique used to evaluate how well a Machine Learning model performs on different portions of the dataset.
K-Fold Cross-Validation
K-Fold is one of the most commonly used cross-validation techniques.
