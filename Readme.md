# 🌸 Iris Flower Classification Using K-Nearest Neighbors (KNN)
### Supervised Machine Learning | Multi-Class Classification

A supervised machine learning project that classifies iris flowers into three different species using the **K-Nearest Neighbors (KNN)** algorithm and **Scikit-learn**.

The model analyzes four numerical measurements of an iris flower — sepal length, sepal width, petal length, and petal width — to predict its species.

This project demonstrates a fundamental machine learning workflow, covering dataset exploration, feature preparation, model training, prediction, and performance evaluation.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/Algorithm-KNN-7952B3?style=for-the-badge" alt="KNN"/>
  <img src="https://img.shields.io/badge/Problem-Multi--Class%20Classification-0D6EFD?style=for-the-badge" alt="Classification"/>
  <img src="https://img.shields.io/badge/Status-Completed-198754?style=for-the-badge" alt="Completed"/>
</p>

<p align="center">
  <strong>Internship Project • Supervised Learning • Classification • Model Evaluation</strong>
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Dataset](#-dataset)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Machine Learning Workflow](#-machine-learning-workflow)
- [Understanding KNN](#-understanding-the-knn-algorithm)
- [Model Configuration](#-model-configuration)
- [Results and Evaluation](#-results-and-evaluation)
- [Future Improvements](#-future-improvements)
- [Learning Outcomes](#-learning-outcomes)
- [License](#-license)

---

## 📖 Overview

**Iris Flower Classification** is a supervised machine learning project that predicts the species of an iris flower based on its physical measurements.

The project implements the **K-Nearest Neighbors (KNN)** algorithm, a distance-based classification technique that identifies the nearest data points and predicts the class based on their majority vote.

The classifier uses four input features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Based on these measurements, the model predicts one of three iris species:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

The project uses the built-in Iris dataset provided by Scikit-learn and demonstrates the essential steps involved in developing and evaluating a machine learning classification model.

### Project Highlights

| Component | Implementation |
|---|---|
| Programming Language | Python |
| Machine Learning Library | Scikit-learn |
| Algorithm | K-Nearest Neighbors |
| Learning Type | Supervised Learning |
| Problem Type | Multi-Class Classification |
| Dataset | Iris Flower Dataset |
| Input Features | 4 |
| Target Classes | 3 |
| Training Data | 80% |
| Testing Data | 20% |
| Evaluation Metric | Accuracy |

---

## 🎯 Problem Statement

Given four numerical measurements of an iris flower, the objective is to predict which species the flower belongs to.

The model analyzes the relationship between flower measurements and their corresponding species labels to classify previously unseen samples.

This is a **multi-class classification problem** because the model must choose one class from three possible categories.

### Expected Output

| Input | Prediction |
|---|---|
| Sepal Length | Numerical Measurement |
| Sepal Width | Numerical Measurement |
| Petal Length | Numerical Measurement |
| Petal Width | Numerical Measurement |
| **Predicted Output** | **Iris Species** |

---

## 🚀 Project Objectives

The main objectives of this project are:

- Understand the fundamentals of supervised machine learning.
- Explore and understand the Iris dataset.
- Implement the K-Nearest Neighbors algorithm using Scikit-learn.
- Separate input features from target labels.
- Split the dataset into training and testing sets.
- Train a classification model using training data.
- Generate predictions for unseen samples.
- Evaluate classification performance using accuracy.
- Understand how distance-based classification works.

---

## 🌼 Dataset

The project uses the classic **Iris Flower Dataset**, which is loaded directly from Scikit-learn using the `load_iris()` function.

### Loading the Dataset

```python
from sklearn.datasets import load_iris

iris = load_iris()
```

### Dataset Overview

| Property | Description |
|---|---|
| Dataset Name | Iris Flower Dataset |
| Total Samples | 150 |
| Input Features | 4 |
| Target Classes | 3 |
| Problem Type | Multi-Class Classification |
| Data Type | Numerical |
| Dataset Source | Scikit-learn |

### Input Features

Each flower is represented using four numerical measurements.

| Feature | Description |
|---|---|
| Sepal Length | Length of the flower's sepal |
| Sepal Width | Width of the flower's sepal |
| Petal Length | Length of the flower's petal |
| Petal Width | Width of the flower's petal |

### Target Classes

The dataset contains three different iris species:

| Label | Species |
|---|---|
| 0 | Iris-setosa |
| 1 | Iris-versicolor |
| 2 | Iris-virginica |

### Iris Flower Species

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a7/Irissetosa1.jpg/320px-Irissetosa1.jpg" width="30%" alt="Iris Setosa"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/27/Blue_Flag%2C_Ottawa.jpg/320px-Blue_Flag%2C_Ottawa.jpg" width="30%" alt="Iris Versicolor"/>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/9f/Iris_virginica.jpg/320px-Iris_virginica.jpg" width="30%" alt="Iris Virginica"/>
</p>

<p align="center">
  <sub>Iris-setosa • Iris-versicolor • Iris-virginica</sub>
</p>

---

## 🛠️ Technology Stack

The project uses Python and Scikit-learn to implement the machine learning classification workflow.

### Technologies & Libraries

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
</p>

| Technology / Library | Purpose |
|---|---|
| **Python 3.x** | Main programming language |
| **Scikit-learn** | Machine learning implementation |
| `sklearn.datasets` | Loads the Iris dataset |
| `sklearn.model_selection` | Splits data into training and testing sets |
| `sklearn.neighbors` | Provides the KNN classifier |
| `sklearn.metrics` | Evaluates model accuracy |

### Machine Learning Concepts

- Supervised Learning
- K-Nearest Neighbors (KNN)
- Multi-Class Classification
- Feature Selection
- Training and Testing Data
- Distance-Based Classification
- Model Training
- Prediction
- Performance Evaluation

---

## 📂 Project Structure

The project follows a simple structure centered around the main Python implementation.

```text
iris-knn-classifier/
│
├── iris_knn.py
│
├── requirements.txt
│
└── README.md
```

### File Description

| File | Responsibility |
|---|---|
| `iris_knn.py` | Contains the KNN classification implementation and evaluation workflow. |
| `requirements.txt` | Lists the required Python dependencies. |
| `README.md` | Provides project documentation and setup instructions. |

---

## ⚙️ Getting Started

Follow these steps to run the project on your local machine.

### Prerequisites

Make sure you have the following installed:

- Python 3.x
- pip package manager
- Git
- A code editor such as Visual Studio Code

### 1. Clone the Repository

Replace the repository URL with your actual GitHub repository URL.

```bash
git clone https://github.com/your-username/iris-knn-classifier.git
```

### 2. Navigate to the Project Directory

```bash
cd iris-knn-classifier
```

### 3. Create a Virtual Environment

Creating a virtual environment helps keep project dependencies separate.

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

Install Scikit-learn:

```bash
pip install scikit-learn
```

Alternatively, create a `requirements.txt` file containing:

```text
scikit-learn
```

Then install the dependencies:

```bash
pip install -r requirements.txt
```

### 5. Run the Project

```bash
python iris_knn.py
```

---

## 🔄 Machine Learning Workflow

The project follows a standard supervised machine learning pipeline.

### Workflow Overview

```text
                 IRIS DATASET
                      |
                      v
               DATASET LOADING
                      |
                      v
               FEATURE SELECTION
                      |
                      v
              TRAIN-TEST SPLITTING
                      |
              +-------+-------+
              |               |
              v               v
         TRAINING DATA    TESTING DATA
              |
              v
         INITIALIZE KNN
             (K = 5)
              |
              v
          MODEL FITTING
              |
              v
        PREDICT TEST DATA
              |
              v
       COMPARE PREDICTIONS
        WITH ACTUAL LABELS
              |
              v
        CALCULATE ACCURACY
              |
              v
         MODEL EVALUATION
```

### Implementation

The following code demonstrates the complete classification workflow.

```python
from sklearn.datasets import load_iris
from sklearn.metrics import accuracy_score
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier

iris = load_iris()

X = iris.data
y = iris.target

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)

model = KNeighborsClassifier(n_neighbors=5)

model.fit(X_train, y_train)

y_pred = model.predict(X_test)

accuracy = accuracy_score(y_test, y_pred)

print(f"KNN Model Accuracy: {accuracy * 100:.2f}%")
```

### Step-by-Step Explanation

**1. Load the Dataset**

```python
iris = load_iris()
```

Loads the Iris dataset from Scikit-learn.

**2. Separate Features and Labels**

```python
X = iris.data
y = iris.target
```

- `X` contains the four flower measurements.
- `y` contains the corresponding species labels.

**3. Split the Dataset**

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

Divides the dataset into:

- **80% Training Data:** Used to fit the classifier.
- **20% Testing Data:** Used to evaluate its predictions.

**4. Initialize the KNN Classifier**

```python
model = KNeighborsClassifier(n_neighbors=5)
```

Creates a KNN classifier that considers the five nearest neighbors when predicting a flower's species.

**5. Fit the Model**

```python
model.fit(X_train, y_train)
```

Provides the training samples and their corresponding labels to the KNN classifier.

**6. Generate Predictions**

```python
y_pred = model.predict(X_test)
```

Predicts the species labels for the testing samples.

**7. Evaluate Model Performance**

```python
accuracy = accuracy_score(y_test, y_pred)
```

Compares the predicted labels with the actual labels and calculates the classification accuracy.

---

## 🧠 Understanding the KNN Algorithm

**K-Nearest Neighbors (KNN)** is a supervised machine learning algorithm used for classification and regression problems.

It works by identifying the closest training samples to a new data point and using their information to make a prediction.

### How KNN Works

1. Receive a new data point that needs classification.
2. Calculate its distance from the training data points.
3. Identify the K nearest neighbors.
4. Examine the class labels of those neighbors.
5. Assign the class with the highest number of votes.

### Example: K = 5

Suppose the model identifies the following five nearest neighbors:

| Neighbor | Species |
|---|---|
| Neighbor 1 | Iris-setosa |
| Neighbor 2 | Iris-versicolor |
| Neighbor 3 | Iris-setosa |
| Neighbor 4 | Iris-setosa |
| Neighbor 5 | Iris-virginica |

The predicted class is **Iris-setosa** because it receives the highest number of votes.

### Euclidean Distance

KNN commonly uses Euclidean distance to measure the distance between two data points.

The formula is:

\[
d(x,y)=\sqrt{\sum_{i=1}^{n}(x_i-y_i)^2}
\]

Where:

- `x` represents one data point.
- `y` represents another data point.
- `n` represents the number of features.
- `d` represents the calculated distance.

In this project, the classifier uses Scikit-learn's default Euclidean distance configuration.

---

## ⚙️ Model Configuration

The KNN classifier uses the following configuration:

| Parameter | Value |
|---|---|
| Algorithm | K-Nearest Neighbors |
| Number of Neighbors (`k`) | 5 |
| Distance Metric | Euclidean |
| Training Split | 80% |
| Testing Split | 20% |
| Random State | 42 |
| Evaluation Metric | Accuracy |

### Why K = 5?

The model considers five nearest neighbors when making a prediction.

Using five neighbors allows the classifier to make decisions based on multiple nearby samples rather than relying on only one observation.

The value of K can also be changed to experiment with different classification results.

---

## 📊 Results and Evaluation

<details>
<summary><strong>View Model Evaluation Results</strong></summary>

### Reported Model Performance

<p align="center">
  <img src="https://img.shields.io/badge/Reported%20Accuracy-80.00%25-success?style=for-the-badge" alt="Reported Model Accuracy"/>
</p>

The reported KNN classifier accuracy for this experiment is **80%**.

### Evaluation Summary

| Metric | Result |
|---|---:|
| Total Dataset Samples | 150 |
| Training Samples | 120 |
| Testing Samples | 30 |
| Correct Predictions | 24 |
| Incorrect Predictions | 6 |
| Reported Accuracy | 80.00% |

### Result Interpretation

The reported result demonstrates how KNN uses distances between flower measurements to classify samples into different species.

In this experiment, 24 out of 30 testing samples were classified correctly.

**Note:** The accuracy represents the reported experiment and is not a guarantee of performance on other datasets or future samples.

</details>

---

## 🔮 Future Improvements

The project can be extended by exploring additional machine learning techniques and evaluation methods.

- [ ] **Hyperparameter Tuning:** Experiment with different values of K to identify a suitable number of neighbors.
- [ ] **Cross-Validation:** Implement k-fold cross-validation for more reliable evaluation.
- [ ] **Confusion Matrix:** Analyze correct and incorrect predictions for each species.
- [ ] **Additional Evaluation Metrics:** Calculate precision, recall, and F1-score.
- [ ] **Data Visualization:** Visualize feature distributions and classification results using Matplotlib.
- [ ] **Feature Scaling:** Apply standardization or normalization and compare the effect on distance-based predictions.
- [ ] **Model Comparison:** Compare KNN with SVM, Decision Tree, and Logistic Regression.
- [ ] **Interactive Prediction:** Develop a simple interface for entering flower measurements and receiving predictions.

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding the fundamentals of supervised machine learning.
- Loading and exploring datasets using Scikit-learn.
- Separating numerical features from target labels.
- Preparing training and testing datasets.
- Implementing the K-Nearest Neighbors algorithm.
- Understanding distance-based classification.
- Fitting machine learning classifiers.
- Generating predictions for unseen samples.
- Evaluating classification performance using accuracy.
- Understanding the basic machine learning development workflow.

---

## 📄 License

This project is intended for educational and learning purposes.

---

<p align="center">
  <strong>Internship Project | Machine Learning</strong>
</p>

<p align="center">
  <em>Learning Machine Learning Through Practical Implementation. 🌸</em>
</p>

<p align="center">
  ⭐ If you find this project interesting, consider giving the repository a star!
</p>
