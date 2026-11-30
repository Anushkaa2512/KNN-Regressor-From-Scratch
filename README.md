# KNN Regressor From Scratch

## About the Project
This project implements a K-Nearest Neighbors (KNN) Regressor from scratch using Python without using Scikit-learn.

The algorithm predicts output values by finding the nearest training data points using Euclidean distance and calculating the average of their target values.

## Technologies Used
- Python
- Math Library

## Dataset
The project uses a simple dataset:

**Training Data**
X_train = [[1], [2], [3], [4], [5]]
y_train = [2, 4, 6, 8, 10]


**Testing Data**

X_test = [[1.5], [3.5], [6]]


## How It Works
1. Calculate Euclidean distance between test and training points.
2. Store distances along with their corresponding indices.
3. Sort distances in ascending order.
4. Select the K nearest neighbors.
5. Retrieve their corresponding target values.
6. Calculate the average to predict the output.

## Algorithm
**KNN Regression**

Euclidean Distance Formula:
[
d(x,y) = \sqrt{\sum_{i=1}^{n}(x_i-y_i)^2}
]

Prediction Formula:
[
Prediction = \frac{\text{Sum of K nearest target values}}{K}
]

## Sample Output
Input: [1.5] Prediction: 4.0
Input: [3.5] Prediction: 6.0
Input: [6] Prediction: 8.0

## Key Learning Outcomes
- Understanding KNN Regression.
- Implementing Euclidean distance.
- Finding nearest neighbors using Python.
- Working with lists, loops, functions and sorting.
- Understanding how regression predictions are calculated.

## Author
Anushka Kushwah
