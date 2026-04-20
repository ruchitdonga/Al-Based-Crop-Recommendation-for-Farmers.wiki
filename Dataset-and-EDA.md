# 📊 Dataset & Exploratory Data Analysis (EDA)

The foundation of our recommendation system is built on robust agricultural data. This page outlines the features we use to make our predictions.

## 🗄️ Dataset Overview
The model is trained on a precision agriculture dataset (commonly sourced from Kaggle's Crop Recommendation datasets, augmented with Indian climatic data). 

### Input Features (Independent Variables)
Our model takes 7 key parameters to make a prediction:
1. **N (Nitrogen):** Ratio of Nitrogen content in soil (kg/ha)
2. **P (Phosphorous):** Ratio of Phosphorous content in soil (kg/ha)
3. **K (Potassium):** Ratio of Potassium content in soil (kg/ha)
4. **Temperature:** Ambient temperature in degrees Celsius
5. **Humidity:** Relative humidity in percentage (%)
6. **pH:** Soil acidity/alkalinity level (scale of 0-14)
7. **Rainfall:** Average rainfall in millimeters (mm)

### Target Variable (Dependent Variable)
* **Crop:** The recommended crop class (e.g., Rice, Maize, Chickpea, Kidney Beans, Pigeon Peas, Apple, Banana, Coffee, etc.).

## 🔍 Key EDA Insights
During our Exploratory Data Analysis, we identified several strong correlations:
* **High Rainfall:** Crops like Rice and Papaya require significantly higher rainfall compared to Muskmelon or Cotton.
* **Soil pH:** Most crops prefer a neutral pH (6.5 to 7.0), but certain crops like Moth Beans have higher tolerance ranges.
* **Nutrient Dependency:** Apples and Grapes show a heavy dependency on high Potassium (K) levels in the soil.