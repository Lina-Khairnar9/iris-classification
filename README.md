# iris_classification

Iris Flower Species Classification

A supervised Machine Learning classification project that predicts the species of Iris flowers (Iris-setosa, Iris-versicolor, and Iris-virginica) based on sepal and petal measurements.

Dataset Overview

• Source: Iris dataset (150 samples, 5 columns)
• Input Features: sepal_length, sepal_width, petal_length, petal_width
• Target Variable: species (3 classes)

Tech Stack

• Language: Python
• Libraries: NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn

Workflow & Methodology

1. Data Exploration & Visualization: Loaded and inspected the dataset using Pandas, Matplotlib, and Seaborn.
2. Target Encoding: Converted the categorical species column into numerical format using one-hot encoding (pd.get_dummies).
3. Train-Test Split: Split the dataset into 80% training data (120 samples) and 20% testing data (30 samples) with random_state=42.
4. Model Training: Trained a K-Nearest Neighbors (KNeighborsClassifier) model with n_neighbors=3.
5. Evaluation: Evaluated model predictions on the unseen test set using accuracy_score.

Results

• Test Accuracy: 1.0 (100% accuracy on the 30 test samples)

How to Run

1. Clone this repository:bash
git clone https://github.com/Lina-Khairnar9/iris-classification.git
Use code with caution.
2. Install dependencies:bash
pip install numpy pandas matplotlib seaborn scikit-learn
Use code with caution.
3. Open and run the Jupyter Notebook (iris_classification.ipynb).
