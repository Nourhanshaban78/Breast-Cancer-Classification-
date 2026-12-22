# Breast Cancer Tumor Classification

## Project Overview

This project aims to classify breast tumors as **Benign** or **Malignant** using machine learning and deep learning techniques.

The main goal is to build classification models, evaluate their performance, and compare the results of Logistic Regression and a Neural Network using the same dataset.

## Workflow

The project follows these steps:

1. **Dataset Collection:** Collected the breast cancer dataset containing tumor-related features and target labels.
2. **Data Preprocessing:** Prepared and organized the dataset for model training and evaluation.
3. **Train-Test Split:** Split the dataset into training and testing sets to evaluate model performance on unseen data.
4. **Feature Scaling:** Used `StandardScaler` to standardize numerical features, helping the Neural Network learn more effectively.
5. **Model Training:** Trained two different classification models.
6. **Model Evaluation:** Evaluated both models using accuracy and compared their results.

## Models Used

### 1. Logistic Regression

Used Logistic Regression as the first machine learning model to classify tumors into Benign and Malignant categories.

- Library: Scikit-learn
- Model: Logistic Regression
- Accuracy: **94%**

### 2. Neural Network

Built a Neural Network using TensorFlow and Keras to perform the same classification task.

**Model Architecture:**

| Layer | Configuration |
|---|---|
| Input Layer | 30 input features |
| Hidden Layer | 20 neurons, ReLU activation |
| Output Layer | 2 neurons, Sigmoid activation |

**Training Configuration:**

- Optimizer: Adam
- Epochs: 10
- Activation Function (Hidden Layer): ReLU
- Activation Function (Output Layer): Sigmoid
- Accuracy: **96%**

## Model Comparison

Both models were trained and evaluated using the same dataset to compare their classification performance.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 94% |
| Neural Network | 96% |

The Neural Network achieved a higher accuracy in this experiment. This comparison demonstrates how different learning algorithms can produce different results when solving the same classification problem.

## Technologies & Libraries

- **Python** – Main programming language.
- **NumPy** – Numerical operations and array manipulation.
- **Pandas** – Data loading and manipulation.
- **Scikit-learn** – Logistic Regression, train-test splitting, and StandardScaler.
- **TensorFlow** – Deep learning framework.
- **Keras** – Building and training the Neural Network.

## Reproducibility

Used random seeds to make experiments more reproducible and help obtain consistent results when repeating the data-splitting and model-training process.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Preparing and preprocessing datasets for classification.
- Splitting data into training and testing sets.
- Applying feature scaling using StandardScaler.
- Building and evaluating a Logistic Regression model.
- Designing and training a Neural Network using TensorFlow and Keras.
- Comparing Machine Learning and Deep Learning approaches.
- Understanding how different models can produce different predictions on the same input data.

## Conclusion

This project demonstrates the application of Machine Learning and Deep Learning techniques to breast cancer tumor classification. By comparing Logistic Regression and a Neural Network, I explored two different approaches to solving a binary classification problem and evaluated their performance using accuracy.
