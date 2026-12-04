
# Customer Churn Prediction Using Keras

## Project Overview
This project focuses on predicting customer churn for a telecom company using Artificial Neural Networks (ANN). The goal is to identify customers who are likely to leave the company and help improve customer retention strategies.

## Dataset
- Domain: Telecom
- Total Records: 7,043
- Total Columns: 21
- Target Variable: Churn

### Key Features
- Gender
- SeniorCitizen
- Tenure
- InternetService
- PaymentMethod
- MonthlyCharges
- TotalCharges

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

## Project Workflow

### 1. Data Manipulation
- Counted male customers.
- Identified customers using DSL Internet Service.
- Extracted female senior citizens using Mailed Check.
- Filtered customers based on tenure and total charges.

### 2. Data Visualization
- Pie chart showing customer churn distribution.
- Bar plot showing Internet Service distribution.

### 3. Model Building

Three ANN models were developed:

**Model 1: Tenure-Based Model**
- Input layer: 12 neurons, ReLU
- Hidden layer: 8 neurons, ReLU
- Output layer: 1 neuron, Sigmoid
- Optimizer: Adam
- Epochs: 150

**Model 2: Model with Dropout**
- Input layer: 12 neurons, ReLU
- Dropout: 0.3
- Hidden layer: 8 neurons, ReLU
- Dropout: 0.2
- Optimizer: Adam
- Epochs: 150

**Model 3: Multiple Feature Model**
- Features: Tenure, MonthlyCharges, TotalCharges
- Input layer: 12 neurons, ReLU
- Hidden layer: 8 neurons, ReLU
- Output layer: 1 neuron, Sigmoid
- Optimizer: Adam
- Epochs: 150

## Model Performance

| Model | Best Validation Accuracy |
|---|---:|
| Model 1 - Tenure | 74.18% |
| Model 2 - Dropout | 74.53% |
| Model 3 - Three Features | **78.67%** |

## Evaluation Metrics
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-Score
- Accuracy vs Epochs Graph

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Customer-Churn-Prediction-Keras.git
```

Navigate to the project directory:

```bash
cd Customer-Churn-Prediction-Keras
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## How to Run
1. Open Jupyter Notebook or Google Colab.
2. Load the customer churn dataset.
3. Run the notebook cells sequentially.
4. Review the visualizations and model evaluation results.

## Conclusion
The project demonstrates how Artificial Neural Networks can be used to predict customer churn. Among the three models, the third model achieved the highest validation accuracy of 78.67% using three customer-related features.

---
**Project:** Customer Churn Prediction  
**Domain:** Telecom  
**Task:** Binary Classification  
**Framework:** TensorFlow & Keras
