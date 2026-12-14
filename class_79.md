 1. What is Probability?
Probability means the possibility of an event happening.
For example:
- What is the probability of getting heads when tossing a coin?
- What is the probability of rain tomorrow?
- What is the probability that an email is spam?
  2. What are Independent Events?
Two events are independent when one event does not affect the probability of the other event.
Example:
- Event A: Tossing a coin and getting Heads.
- Event B: Rolling a dice and getting 6.
  Remember:
- Independent events: One event does not affect another.
- Dependent events: One event affects the probability of another.
  3. What is Bayes' Theorem?
Bayes' Theorem is a mathematical formula used to calculate the probability of an event based on previously available information.
In simple words:
Bayes' Theorem helps us update our probability when we receive new information.
For example:
Suppose you want to predict whether an email is spam based on the words present in the email.
If an email contains the word "offer", what is the probability that it is spam?
  Understand with an example
Suppose:
- 20% of emails are spam.
- 80% of emails are normal.
- 70% of spam emails contain the word "offer".
- 10% of normal emails contain the word "offer".
      4. What is Naive Bayes Classifier?
Naive Bayes is a Supervised Machine Learning Classification Algorithm based on Bayes' Theorem.
It is used to predict which category or class a particular data point belongs to.
Examples:
- Spam or Not Spam
- Healthy or Diseased
- Positive or Negative review
- Fraud or Not Fraud
- News category prediction
Why is it called Naive Bayes?
There are two words:
Naive: It assumes that features are conditionally independent of each other, given the class.
Bayes: It uses Bayes' Theorem to calculate probabilities.
For example, imagine an email contains three words:
- Free
- Offer
- Win
Naive Bayes calculates the probability of the email belonging to the Spam class using these words.
It assumes the words are conditionally independent given that the email is Spam.
This is a simplifying assumption. In real life, words may be related to each other.
  5. What is Bernoulli Naive Bayes?
Bernoulli Naive Bayes is a type of Naive Bayes algorithm that works with binary features.
Binary means only two possible values:
- 0 = No / Absent
- 1 = Yes / Present
  6.Bernoulli Naive Bayes Theorem and Formula
  Because the word Offer is absent (0), so we use its absence probability.
Important: Bernoulli Naive Bayes considers both presence and absence of features.
   What is Laplace smoothing?
Sometimes a feature has zero occurrences in a particular class.
Without smoothing, its probability can become zero, making the entire likelihood zero.
   Advantages of Naive Bayes
1. Easy to implement: Simple Python code.
2. Fast training: Requires relatively little training time.
3. Fast prediction: Suitable for large datasets.
4. Works with high-dimensional data: Useful when there are many features.
5. Good for text classification: Commonly used for spam detection.
6. Works with small datasets: Can perform reasonably well with limited training data.
7. Supports multiple classes: Can classify more than two categories.
    Disadvantages of Naive Bayes
1. Feature independence assumption: Real-world features may be related.
2. Zero probability problem: Without smoothing, zero likelihoods can cause problems.
3. Probability calibration: Predicted probabilities may not represent actual real-world frequencies.
4. Limited feature relationships: It cannot naturally learn complex relationships between features.
5. Continuous data: Bernoulli and Multinomial variants are not designed for arbitrary continuous features.
