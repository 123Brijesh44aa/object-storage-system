# BHU MCA Semester III -- Machine Learning Lab Practical

## CS-209 \| Previous Year Question Paper 2025 \| Exam Preparation Notes

**Exam format:** Answer any 2 questions\
**Duration:** 3 hours\
**Maximum marks:** 30

This document covers all three practical questions from the uploaded
question paper, with complete Python programs, explanations, expected
outputs, important concepts, viva questions, and last-minute revision
notes.

------------------------------------------------------------------------

# Question 1 -- MNIST + PCA + Logistic Regression

## 1. Understand the question

The MNIST dataset contains handwritten digit images from 0 to 9.

-   70,000 grayscale images.
-   Each image is 28 × 28 pixels.
-   Each image contains 784 pixel values.
-   The task is to classify each image into one of ten digits (0--9).

### Tasks in the question

1.  Load MNIST and flatten images into feature vectors.
2.  Apply PCA to reduce the features to 50 principal components.
3.  Train a Logistic Regression classifier on the reduced feature space.
4.  Evaluate the classifier on the test set and print accuracy.

## 2. Important concepts

### What is flattening?

An image has 28 rows and 28 columns.

`28 × 28 = 784`

Flattening converts the 28 × 28 image into a one-dimensional array
containing 784 values.

``` python
X = X.reshape(X.shape[0], -1)
```

The resulting dataset shape is:

``` text
(70000, 784)
```

### What is PCA?

PCA stands for **Principal Component Analysis**. It is a
dimensionality-reduction technique.

Here, each image initially has 784 features. PCA reduces these features
to 50 principal components while trying to preserve as much information
(variance) as possible.

``` text
784 features → 50 components
```

### What is Logistic Regression?

Despite the word "Regression" in its name, Logistic Regression is
commonly used for classification. In this question, it predicts which
digit (0--9) is shown in an image.

## 3. Complete Python program

``` python
# MNIST Classification using PCA and Logistic Regression

import numpy as np
from sklearn.datasets import fetch_openml
from sklearn.model_selection import train_test_split
from sklearn.decomposition import PCA
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

# 1. Load MNIST dataset
mnist = fetch_openml("mnist_784", version=1, as_frame=False)

X = mnist.data
y = mnist.target.astype(int)

# 2. Flatten images into feature vectors
X = X.reshape(X.shape[0], -1)

# 3. Split dataset into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# 4. Apply PCA with 50 components
pca = PCA(n_components=50)

X_train_pca = pca.fit_transform(X_train)
X_test_pca = pca.transform(X_test)

# 5. Train Logistic Regression classifier
model = LogisticRegression(max_iter=1000)

model.fit(X_train_pca, y_train)

# 6. Predict on test data
y_pred = model.predict(X_test_pca)

# 7. Calculate accuracy
accuracy = accuracy_score(y_test, y_pred)

print("Accuracy:", accuracy)
```

## 4. Explanation, step by step

### Step 1: Import libraries

``` python
import numpy as np
from sklearn.datasets import fetch_openml
```

-   NumPy is used for working with arrays.
-   `fetch_openml()` downloads datasets from OpenML.

### Step 2: Load the dataset

``` python
mnist = fetch_openml("mnist_784", version=1, as_frame=False)

X = mnist.data
y = mnist.target.astype(int)
```

-   `X` contains the image features.
-   `y` contains the actual digit labels.
-   `astype(int)` converts the labels into integers.

### Step 3: Flatten images

``` python
X = X.reshape(X.shape[0], -1)
```

This converts each 28 × 28 image into a vector of 784 values.

### Step 4: Split the dataset

``` python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

-   80% of the data is used for training.
-   20% is used for testing.
-   `random_state=42` makes the split reproducible.

### Step 5: Apply PCA

``` python
pca = PCA(n_components=50)

X_train_pca = pca.fit_transform(X_train)
X_test_pca = pca.transform(X_test)
```

Important functions:

  Function            Meaning
  ------------------- ------------------------------------
  `fit()`             Learns parameters from data
  `transform()`       Applies the learned transformation
  `fit_transform()`   Learns and transforms together

Use `fit_transform()` on training data and only `transform()` on test
data. This avoids data leakage from the test set.

### Step 6: Train the model

``` python
model = LogisticRegression(max_iter=1000)
model.fit(X_train_pca, y_train)
```

The model learns the relationship between the image features and digit
labels.

### Step 7: Predict and evaluate

``` python
y_pred = model.predict(X_test_pca)
accuracy = accuracy_score(y_test, y_pred)
```

The model predicts digits for the test images. `accuracy_score()`
compares the predictions with the actual labels.

### Expected output

``` text
Accuracy: 0.92
```

This is only an illustrative value. Actual accuracy may differ depending
on the split, solver, and execution environment.

------------------------------------------------------------------------

# Question 2 -- Iris + KNN + Gaussian Naive Bayes

## 1. Understand the question

The Iris dataset contains measurements of flowers belonging to three
species:

-   Setosa
-   Versicolor
-   Virginica

The dataset contains:

-   150 samples.
-   4 numerical features:
    1.  Sepal length
    2.  Sepal width
    3.  Petal length
    4.  Petal width

### Tasks in the question

1.  Load the Iris dataset and split it into training and test sets
    (80/20).
2.  Standardize the features using `StandardScaler`.
3.  Train a K-Nearest Neighbors classifier with `k = 5`.
4.  Train a Gaussian Naive Bayes classifier on the same standardized
    data.
5.  Compare the accuracy of both models and print which classifier
    performs better.

## 2. Important concepts

### What is StandardScaler?

Different features can have different value ranges. StandardScaler puts
them on a comparable scale.

Formula:

`z = (x - μ) / σ`

Where:

-   `x` = original value
-   `μ` = mean
-   `σ` = standard deviation

After standardization, each feature has approximately mean 0 and
standard deviation 1.

### What is KNN?

KNN stands for **K-Nearest Neighbors**.

It classifies a new data point based on the nearest existing data
points.

Here, `k = 5` means that the algorithm looks at the five nearest
training samples and predicts the class that occurs most frequently.

Example:

``` text
Setosa
Setosa
Versicolor
Setosa
Virginica
```

The predicted class is Setosa because it appears three times.

### What is Gaussian Naive Bayes?

Gaussian Naive Bayes is a probabilistic classification algorithm based
on Bayes' theorem.

It assumes that features follow a Gaussian (normal) distribution within
each class and are conditionally independent given the class.

It calculates the probability of each flower species and predicts the
most probable class.

## 3. Complete Python program

``` python
# Iris Classification using KNN and Gaussian Naive Bayes

from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score

# 1. Load Iris dataset
iris = load_iris()

X = iris.data
y = iris.target

# 2. Split dataset into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# 3. Standardize the features
scaler = StandardScaler()

X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)

# 4. Train KNN classifier
knn = KNeighborsClassifier(n_neighbors=5)

knn.fit(X_train, y_train)

# 5. Train Gaussian Naive Bayes classifier
gnb = GaussianNB()

gnb.fit(X_train, y_train)

# 6. Make predictions
y_pred_knn = knn.predict(X_test)
y_pred_gnb = gnb.predict(X_test)

# 7. Calculate accuracy
acc_knn = accuracy_score(y_test, y_pred_knn)
acc_gnb = accuracy_score(y_test, y_pred_gnb)

# 8. Display results
print("KNN Accuracy:", acc_knn)
print("Gaussian Naive Bayes Accuracy:", acc_gnb)

# 9. Compare both models
if acc_knn > acc_gnb:
    print("KNN performs better")
elif acc_gnb > acc_knn:
    print("Gaussian Naive Bayes performs better")
else:
    print("Both models perform equally")
```

## 4. Explanation, step by step

### Step 1: Load the dataset

``` python
iris = load_iris()

X = iris.data
y = iris.target
```

-   `X` contains the four flower measurements.
-   `y` contains the flower species labels.

### Step 2: Split the data

``` python
train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

The split is 80% training and 20% testing.

For 150 samples:

-   Training = 120 samples.
-   Testing = 30 samples.

### Step 3: Standardize the data

``` python
scaler = StandardScaler()

X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)
```

We learn the scaling parameters from the training data and apply the
same transformation to test data.

Why standardize before KNN? KNN calculates distances. A feature with a
much larger range could otherwise dominate the distance calculation.

### Step 4: Train KNN

``` python
knn = KNeighborsClassifier(n_neighbors=5)

knn.fit(X_train, y_train)
```

This creates a KNN classifier using five neighbors and trains it.

### Step 5: Train Gaussian Naive Bayes

``` python
gnb = GaussianNB()

gnb.fit(X_train, y_train)
```

This creates and trains a Gaussian Naive Bayes classifier.

### Step 6: Make predictions and calculate accuracy

``` python
y_pred_knn = knn.predict(X_test)
y_pred_gnb = gnb.predict(X_test)
```

Both models predict the species of the test flowers.

``` python
accuracy_score(y_test, y_pred_knn)
```

This calculates the proportion of correct predictions.

### Expected output

An illustrative output could be:

``` text
KNN Accuracy: 1.0
Gaussian Naive Bayes Accuracy: 1.0
Both models perform equally
```

Actual results should be taken from your execution.

------------------------------------------------------------------------

# Question 3 -- Wine + PCA + Agglomerative Clustering + K-Means

## 1. Understand the question

The Wine dataset contains chemical measurements of wines belonging to
three different cultivars.

It contains:

-   178 samples.
-   13 numerical features.
-   3 original classes.

### Tasks in the question

1.  Load and standardize the dataset.
2.  Apply PCA to reduce the dataset to 2 principal components for
    visualization.
3.  Perform Agglomerative Clustering with 3 clusters and plot the
    resulting clusters in PCA space.
4.  Perform K-Means clustering with `k = 3` and plot its clusters on the
    same PCA-transformed space.

## 2. Important concepts

### What is clustering?

Clustering is an unsupervised machine learning technique. It groups
similar data points together without requiring predefined labels during
training.

### What is Agglomerative Clustering?

Agglomerative Clustering is a hierarchical clustering algorithm. It
follows a bottom-up approach:

1.  Initially, every data point is considered a separate cluster.
2.  It finds the two closest clusters.
3.  It merges them.
4.  It repeats the process until the required number of clusters is
    reached.

Here, the required number is 3.

### What is K-Means?

K-Means is an unsupervised clustering algorithm that divides data into K
groups.

Steps:

1.  Select K initial centroids.
2.  Assign every data point to its nearest centroid.
3.  Calculate new centroids.
4.  Repeat until the centroids stop changing significantly.

Here, `K = 3`.

### Why use PCA in this question?

The Wine dataset has 13 features. A normal two-dimensional graph cannot
directly display all 13 dimensions.

PCA reduces the 13 features to 2 principal components:

``` text
13 features → 2 principal components
```

These can be plotted on a graph:

-   X-axis: Principal Component 1
-   Y-axis: Principal Component 2

## 3. Complete Python program

``` python
# Wine Clustering using PCA, Agglomerative and K-Means

import matplotlib.pyplot as plt

from sklearn.datasets import load_wine
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA
from sklearn.cluster import AgglomerativeClustering, KMeans

# 1. Load Wine dataset
wine = load_wine()

X = wine.data

# 2. Standardize the dataset
scaler = StandardScaler()

X_scaled = scaler.fit_transform(X)

# 3. Apply PCA to reduce features to 2 components
pca = PCA(n_components=2)

X_pca = pca.fit_transform(X_scaled)

# 4. Agglomerative Clustering
agg = AgglomerativeClustering(n_clusters=3)

agg_labels = agg.fit_predict(X_pca)

# 5. K-Means Clustering
kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)

kmeans_labels = kmeans.fit_predict(X_pca)

# 6. Plot Agglomerative Clustering
plt.figure(figsize=(8, 5))

plt.scatter(
    X_pca[:, 0],
    X_pca[:, 1],
    c=agg_labels,
    cmap='viridis'
)

plt.title("Agglomerative Clustering")
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.show()

# 7. Plot K-Means Clustering
plt.figure(figsize=(8, 5))

plt.scatter(
    X_pca[:, 0],
    X_pca[:, 1],
    c=kmeans_labels,
    cmap='viridis'
)

plt.title("K-Means Clustering")
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.show()

print("Agglomerative clusters:", set(agg_labels))
print("K-Means clusters:", set(kmeans_labels))
```

## 4. Explanation, step by step

### Step 1: Load the Wine dataset

``` python
wine = load_wine()

X = wine.data
```

`load_wine()` loads the Wine dataset. It contains 13 numerical features.

### Step 2: Standardize the data

``` python
scaler = StandardScaler()

X_scaled = scaler.fit_transform(X)
```

We standardize all 13 features because different chemical measurements
can have different scales.

### Step 3: Apply PCA

``` python
pca = PCA(n_components=2)

X_pca = pca.fit_transform(X_scaled)
```

This converts 13 features into 2 principal components.

Original shape:

``` text
(178, 13)
```

After PCA:

``` text
(178, 2)
```

### Step 4: Agglomerative Clustering

``` python
agg = AgglomerativeClustering(n_clusters=3)

agg_labels = agg.fit_predict(X_pca)
```

-   `n_clusters=3` creates three clusters.
-   `fit_predict()` fits the clustering algorithm and returns cluster
    assignments.

### Step 5: K-Means

``` python
kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)

kmeans_labels = kmeans.fit_predict(X_pca)
```

This creates three clusters using K-Means.

### Step 6: Visualize the clusters

``` python
plt.scatter(
    X_pca[:, 0],
    X_pca[:, 1],
    c=agg_labels,
    cmap='viridis'
)
```

-   `X_pca[:, 0]` selects the first principal component.
-   `X_pca[:, 1]` selects the second principal component.
-   `c=agg_labels` assigns colors according to cluster membership.
-   `cmap='viridis'` selects the color map.

The second scatter plot uses `kmeans_labels` instead of `agg_labels`.

Both algorithms use the same PCA-transformed data, making their
visualizations comparable.

### Expected output

The program displays two scatter plots:

1.  Agglomerative Clustering.
2.  K-Means Clustering.

It also prints the cluster identifiers, usually:

``` text
Agglomerative clusters: {np.int64(0), np.int64(1), np.int64(2)}
K-Means clusters: {np.int32(0), np.int32(1), np.int32(2)}
```

The exact printed representation can vary by NumPy and scikit-learn
version.

**Important:** Cluster labels 0, 1 and 2 are only group identifiers.
They do not necessarily correspond to the original wine class labels.

------------------------------------------------------------------------

# Important Practical Concepts and Viva Preparation

## 1. Frequently asked viva questions

### Q1. What is Machine Learning?

Machine Learning is a branch of Artificial Intelligence that allows
computers to learn patterns from data and make predictions without being
explicitly programmed for every task.

### Q2. What are the three main types of Machine Learning?

1.  **Supervised Learning:** Learns from labelled data.
2.  **Unsupervised Learning:** Finds patterns in unlabelled data.
3.  **Reinforcement Learning:** Learns through rewards and penalties.

### Q3. What is the difference between classification and clustering?

  Classification                 Clustering
  ------------------------------ -------------------------
  Supervised learning            Unsupervised learning
  Uses labelled data             Does not require labels
  Predicts predefined classes    Creates groups
  Example: Logistic Regression   Example: K-Means

### Q4. What is PCA?

PCA stands for Principal Component Analysis. It reduces the number of
features while preserving as much important information (variance) as
possible.

### Q5. Why do we use PCA?

-   Reduces dimensionality.
-   Can reduce computational complexity.
-   Helps visualize high-dimensional data.
-   Can remove redundant information.

### Q6. What is StandardScaler?

It standardizes numerical features so that their mean becomes
approximately 0 and their standard deviation becomes 1.

### Q7. What is the difference between `fit()`, `transform()` and `fit_transform()`?

-   `fit()` learns parameters from data.
-   `transform()` applies the learned transformation.
-   `fit_transform()` performs both operations.

### Q8. What is Logistic Regression?

It is a supervised classification algorithm used to predict categorical
outcomes.

### Q9. What is KNN?

K-Nearest Neighbors classifies a new data point based on the majority
class among its K nearest neighbors.

### Q10. What is Gaussian Naive Bayes?

It is a probabilistic classification algorithm based on Bayes' theorem.
It assumes normally distributed features within each class and
conditional independence of features given the class.

### Q11. What is the difference between K-Means and Agglomerative Clustering?

  K-Means                        Agglomerative
  ------------------------------ -----------------------------
  Uses centroids                 Uses hierarchical merging
  Divides data into K clusters   Merges smaller clusters
  Iterative algorithm            Bottom-up algorithm
  Requires K                     Requires number of clusters

### Q12. What is accuracy?

Accuracy tells us how many predictions are correct out of all
predictions.

`Accuracy = Correct Predictions / Total Predictions`

### Q13. What is `random_state`?

It controls randomness so that we can reproduce the same results when
executing the program again.

### Q14. What is the difference between training and testing data?

Training data teaches the model. Testing data checks how well the
trained model performs on unseen data.

### Q15. Why do we use Matplotlib?

Matplotlib is a Python library used for creating graphs and
visualizations, such as scatter plots, bar charts and line graphs.

------------------------------------------------------------------------

# Important Python Functions to Remember

  Function / Class              Purpose
  ----------------------------- ------------------------------------------------
  `fetch_openml()`              Load MNIST from OpenML
  `load_iris()`                 Load Iris dataset
  `load_wine()`                 Load Wine dataset
  `train_test_split()`          Divide data into training and testing
  `StandardScaler()`            Standardize features
  `PCA()`                       Reduce dimensions
  `LogisticRegression()`        Classification
  `KNeighborsClassifier()`      KNN classification
  `GaussianNB()`                Naive Bayes classification
  `AgglomerativeClustering()`   Hierarchical clustering
  `KMeans()`                    K-Means clustering
  `accuracy_score()`            Calculate accuracy
  `fit_predict()`               Fit clustering model and return cluster labels
  `plt.scatter()`               Create scatter plot
  `plt.show()`                  Display graph

------------------------------------------------------------------------

# Libraries to Install Before the Examination

If you are using your own laptop, install these packages:

``` bash
pip install numpy pandas matplotlib scikit-learn
```

Check whether Scikit-learn is installed:

``` bash
python -c "import sklearn; print(sklearn.__version__)"
```

**Important note about MNIST:** The `fetch_openml()` function downloads
the dataset from OpenML. Download it before the exam if the lab internet
connection may be unreliable.

------------------------------------------------------------------------

# Last-Minute Revision Sheet

## Question 1 -- MNIST

**Type:** Classification

-   Dataset: 70,000 images.
-   Image size: 28 × 28.
-   Features after flattening: 784.
-   PCA: 50 components.
-   Model: Logistic Regression.
-   Evaluation: Accuracy.

## Question 2 -- Iris

**Type:** Classification

-   Dataset: 150 samples.
-   Features: 4.
-   Split: 80/20.
-   Scaling: StandardScaler.
-   Model 1: KNN (`k=5`).
-   Model 2: Gaussian Naive Bayes.
-   Evaluation: Compare accuracy.

## Question 3 -- Wine

**Type:** Unsupervised Learning

-   Dataset: 178 samples.
-   Features: 13.
-   Scaling: StandardScaler.
-   PCA: 2 components.
-   Model 1: Agglomerative Clustering (3 clusters).
-   Model 2: K-Means (`k=3`).
-   Evaluation: Scatter plots.

------------------------------------------------------------------------

# Practice Viva Mini-Test

Try answering these questions without looking at the notes.

1.  In the MNIST dataset, how many features does one image have after
    flattening?
    -   Answer: **784**
2.  Why do we use PCA?
    -   Answer: **To reduce dimensionality while preserving as much
        variance as possible.**
3.  In KNN, what does `k=5` mean?
    -   Answer: **The algorithm considers the five nearest neighbors.**
4.  Which algorithm is used for hierarchical clustering?
    -   Answer: **Agglomerative Clustering.**
5.  Which method is used to standardize features?
    -   Answer: **StandardScaler.**

------------------------------------------------------------------------

# Recommended Preparation Strategy

Prepare Question 2 and Question 3 first, then Question 1.

-   **Q2:** Relatively easy and has a short program.
-   **Q3:** Straightforward once you understand PCA and clustering.
-   **Q1:** Has more steps and requires downloading a comparatively
    large dataset.

Do not only memorize the code. Understand what each algorithm does, why
it is used, and what output it produces. This will help you write the
practical and answer the examiner's viva questions.

**Final checklist before the exam:**

-   [ ] Practise writing all three programs without copying.
-   [ ] Remember the imports for each question.
-   [ ] Understand `fit()`, `transform()` and `fit_transform()`.
-   [ ] Remember the difference between classification and clustering.
-   [ ] Know why scaling is important for KNN and clustering.
-   [ ] Practise reading accuracy values and scatter plots.
-   [ ] Make sure the required Python libraries are installed.
-   [ ] Download MNIST beforehand if internet access may be limited.
