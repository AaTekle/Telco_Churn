# Logistic Regression - Customer Churn Prediction

## Project Overview
In this project, I applied a **Logistic Regression Model** to predict customer churn using the [**Telco Customer Churn dataset**](https://www.ibm.com/docs/en/cognos-analytics/11.1.0?topic=samples-data-module). The goal was to develop a binary classification model to identify customers likely to leave the service provider. 

### Components of the Project:
- **Dataset:** Telco Customer Churn dataset.
- **Algorithm:** Logistic Regression (binary classification).
- **Workflow:** Data preprocessing, handling class imbalance (SMOTE), training the model, and evaluation.

---

## Workflow Breakdown

### 1. **Data Preprocessing**
- **Missing Values Handling:** Missing values in the `TotalCharges` column were converted to numeric and removed.
- **Categorical Encoding:** Categorical variables were one-hot encoded for model compatibility.

### 2. **Train-Test Split**
- The data was split into training and testing sets with a **70-30 split**.

### 3. **Feature Scaling**
- Standardized the features using `StandardScaler` to improve model performance.
- Ensures all features are on the same scale, preventing features with larger values from dominating the model's calculations

### 4. **Handling Class Imbalance**
- Used **SMOTE (Synthetic Minority Oversampling Technique)** to generate synthetic data to balance the classes in the training set.

### 5. **Model Training**
- A **Logistic Regression** model was trained on the resampled data with the following parameters:
  - `random_state=42`
  - `max_iter=1000`

### 6. **Predictions**
- Predictions and probabilities were generated for the test set:
  - `y_pred`: Binary class predictions.
  - `y_proba`: Probabilities for the positive class.

### 7. **Model Evaluation**
- **Accuracy:** 79.1%
- **ROC-AUC Score:** 83.1%
- **Classification Report:**
  - Precision, recall, and F1-score were calculated for both classes.

| Metric        | False (No Churn) | True (Churn) |
|---------------|------------------|--------------|
| Precision     | 81%             | 69%          |
| Recall        | 94%             | 39%          |
| F1-Score      | 87%             | 50%          |

**Weighted Accuracy:** The model achieved an overall accuracy of **79%**.

### 8. **ROC Curve**
- The **Receiver Operating Characteristic (ROC) Curve** was plotted to visualize the trade-off between true positive and false positive rates.

---

## Results
The Logistic Regression model performed moderately well, with average accuracy. Recall for the churn class was relatively low, indicating room for improvement. Feature Engineering and Hyperparamer Tuning algorithms could be used to improve accuracy.