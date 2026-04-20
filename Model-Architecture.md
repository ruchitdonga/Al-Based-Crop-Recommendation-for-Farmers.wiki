# 🤖 Model Architecture

To ensure the highest accuracy for farmers, we tested multiple classification algorithms before settling on our final architecture.

## 🧪 Models Evaluated
We approached this as a multi-class classification problem. The following models were trained and tested:
* **Logistic Regression**
* **Naive Bayes (Gaussian)**
* **Support Vector Machine (SVM)**
* **Decision Trees**
* **Random Forest Classifier**

## 🏆 Final Chosen Model: Random Forest
We selected the **Random Forest Classifier** as our primary model for the production environment. 

### Why Random Forest?
1. **High Accuracy:** It consistently outperformed other models, often achieving 99%+ accuracy on the test set.
2. **Robustness to Overfitting:** By utilizing an ensemble of decision trees, it mitigates the risk of overfitting to our specific training data.
3. **Feature Importance:** Random Forest allows us to easily extract which features (e.g., Rainfall vs. pH) are mathematically driving the decisions, making the AI explainable.

## ⚙️ Data Preprocessing Pipeline
Before data hits the model, it goes through:
1. **Handling Missing Values:** Imputation or removal of null records.
2. **Standardization:** Scaling features using `StandardScaler` to ensure metrics like Rainfall (measured in hundreds) don't outweigh pH (measured up to 14).