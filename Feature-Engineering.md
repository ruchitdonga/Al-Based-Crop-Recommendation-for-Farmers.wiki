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