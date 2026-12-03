# Network Intrusion Detection Using MLP

## 📌 Project Overview

Network Intrusion Detection is an important application of machine learning in cybersecurity. This project uses a **Multi-Layer Perceptron (MLP)** neural network to identify suspicious network activities and classify network traffic into two categories: **Normal** and **Anomaly**.

The project uses Python and Scikit-learn to preprocess network traffic data, train an MLP classifier, evaluate model performance, and predict potential network intrusions.

## 🎯 Objectives

- To analyse network traffic data.
- To identify normal and anomalous network activities.
- To preprocess numerical and categorical features.
- To develop an MLP-based classification model.
- To evaluate the model using different performance metrics.
- To compare different MLP configurations.
- To predict normal and anomalous network traffic.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Multi-Layer Perceptron (MLP)

## 📂 Dataset

The project uses two CSV files:

- `Train_data.csv` – Used for training and validation.
- `Test_data.csv` – Used for making predictions.

The training dataset contains a target column named `class`, which represents two categories:

- Normal
- Anomaly

The target labels are encoded as:
- Normal → 0
- Anomaly → 1

## ⚙️ Project Workflow

### 1. Data Loading
Import the required Python libraries and load the training and testing datasets using Pandas.

### 2. Exploratory Data Analysis
- Display dataset information.
- Check missing values.
- Analyse class distribution.
- Identify duplicate records.
- Explore numerical and categorical features.

### 3. Data Preprocessing
- Separate input features and target labels.
- Encode categorical variables.
- Standardise numerical features using StandardScaler.
- Prepare the dataset for model training.

### 4. Train-Test Split
Split the training dataset into:
- 80% Training Data
- 20% Validation Data

Stratified splitting is used to maintain class distribution.

### 5. Model Development

A Multi-Layer Perceptron (MLP) classifier is implemented using Scikit-learn.

The model learns patterns from network traffic data and classifies activities as normal or anomalous.

### 6. Model Training

The MLP model is trained using different configurations by changing:
- Hidden layer sizes
- Learning rate
- Batch size

### 7. Model Evaluation

The model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

### 8. Experiment Comparison

Five different MLP configurations are compared to analyse their performance and identify an effective model configuration.

### 9. Visualisation

The project generates visualisations such as:
- Confusion Matrix
- Training Loss Curve
- Training and Validation Accuracy
- Model Performance Comparison

### 10. Prediction

The final trained model is used to predict network traffic categories from the test dataset.

The predictions are classified into:
- Normal Traffic
- Anomalous Traffic

## 🧠 MLP Model Configuration

The final experiment uses the following configuration:

| Parameter | Value |
|---|---|
| Algorithm | Multi-Layer Perceptron |
| Hidden Layers | (128, 64, 32) |
| Activation Function | ReLU |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Batch Size | 32 |
| Maximum Iterations | 150 |
| Random State | 42 |

## 📊 Evaluation Metrics

**Accuracy:** Measures the overall percentage of correctly classified network traffic.

**Precision:** Measures how many predicted anomalies are actually anomalous.

**Recall:** Measures how many actual anomalies are correctly identified.

**F1-Score:** Represents the balance between precision and recall.

**Confusion Matrix:** Displays the correct and incorrect classifications made by the model.

## 🚀 How to Run the Project

### Using Google Colab

1. Download the project notebook.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload `Network_Intrusion_Detection_using_MLP.ipynb`.
4. Upload the required CSV datasets when prompted.
5. Execute the notebook cells sequentially.
6. Observe the model training, evaluation metrics, graphs, and prediction results.

### Required Libraries

Install the required libraries using:

```bash
pip install pandas numpy matplotlib scikit-learn
```

## 📁 Project Structure

```text
Network-Intrusion-Detection-using-MLP/
│
├── Network_Intrusion_Detection_using_MLP.ipynb
├── Train_data.csv
├── Test_data.csv
└── README.md
```

## 📌 Expected Outcomes

- Successful preprocessing of network traffic data.
- Training an MLP classification model.
- Identification of normal and anomalous network traffic.
- Evaluation of model performance using standard metrics.
- Comparison of different MLP configurations.
- Prediction of potential network intrusions.

## 🔮 Future Enhancements

- Improve classification accuracy through hyperparameter tuning.
- Implement additional deep learning architectures.
- Integrate real-time network traffic monitoring.
- Develop a web-based intrusion detection interface.
- Extend the system to identify multiple types of network attacks.

## 👨‍💻 Conclusion

This project demonstrates how a Multi-Layer Perceptron neural network can be applied to network intrusion detection. By analysing network traffic patterns, the system classifies activities as normal or anomalous.

The project provides practical experience in data preprocessing, neural network training, model evaluation, and machine learning applications in cybersecurity.

---

**Project Domain:** Cybersecurity & Deep Learning

**Algorithm:** Multi-Layer Perceptron (MLP)
