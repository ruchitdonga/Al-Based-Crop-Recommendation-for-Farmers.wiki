# 🛠️ Feature Engineering

Machine learning models are only as good as the data you feed them. Here is how we processed our raw agricultural data before training.

## 🧹 Data Cleaning
1. **Null Value Handling:** We verified the dataset for missing values. Any sparse rows were removed, or missing numerical values were imputed using the median of the respective crop class.
2. **Outlier Detection:** We used Box Plots to identify extreme outliers in Rainfall and pH, capping them at logical environmental limits to prevent model skewing.

## ⚖️ Scaling and Normalization
Because our features operate on vastly different scales (e.g., pH ranges from 0-14, while Rainfall can exceed 200mm), we applied **Standardization**.

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

---

### 4. Page: `Evaluation-Metrics`

```markdown
# 📈 Evaluation Metrics

We rigorously evaluated our Random Forest Classifier to ensure it provides reliable recommendations.

## 📊 Performance Summary
Our final model achieved an outstanding overall performance on the 20% holdout test set:

* **Accuracy:** ~99.3%
* **Precision:** 0.99
* **Recall:** 0.99
* **F1-Score:** 0.99

## 🎯 Confusion Matrix Insights
While overall accuracy is high, the confusion matrix helped us identify minor overlaps. 
* *Example:* Slight misclassifications occasionally occur between crops with highly similar environmental needs, such as `mothbeans` and `mungbean`. 
* Over 98% of classes, however, separate cleanly due to distinct water and nutrient requirements.

## ⚖️ Cross-Validation
To guarantee that our model wasn't overfitting to a specific train-test split, we performed **K-Fold Cross Validation (k=5)**. The mean accuracy across all 5 folds remained stable at ~99.1%, proving the model's robustness and generalizability to new soil data.