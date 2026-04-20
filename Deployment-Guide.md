# 🚀 Deployment Guide

Ready to take the application live? Here is how to deploy the crop recommendation system to the cloud.

## ☁️ Option A: Streamlit Community Cloud / Render (Easiest)
If you are using Streamlit or Flask, PaaS (Platform as a Service) providers are the fastest route.

1. Create an account on [Render](https://render.com/) or [Streamlit Cloud](https://share.streamlit.io/).
2. Connect your GitHub account and select the `Al-Based-Crop-Recommendation-for-Farmers` repository.
3. Set the build command to `pip install -r requirements.txt`.
4. Set the start command to `python app.py` (or `streamlit run app.py`).
5. Click **Deploy**.

## 🐳 Option B: Docker Deployment
For scalable, environment-agnostic deployment, use Docker.

**1. Build the Docker Image:**
```bash
docker build -t crop-recommender:latest 

docker run -d -p 5000:5000 crop-recommender:latest


--

### 6. Page: `API-Reference`

```markdown
# 🔌 API Reference

If you want to integrate our predictive model into your own mobile app or website, you can interact with our REST API.

## `POST /predict`
Returns the recommended crop based on soil and weather parameters.

### Request Headers
* `Content-Type: application/json`

### Request Body (JSON)
```json
{
  "N": 90,
  "P": 42,
  "K": 43,
  "temperature": 20.87,
  "humidity": 82.00,
  "ph": 6.5,
  "rainfall": 202.93
}


{
  "status": "success",
  "prediction": "rice",
  "confidence_score": 0.96
}


{
  "status": "error",
  "message": "Missing required parameter: 'ph'"
}


---

### 7. Page: `Frontend-Architecture`

```markdown
# 🖥️ Frontend Architecture

Our user interface is designed to be lightweight, responsive, and easy for non-technical users to navigate.

## 🏗️ Technology Stack
* **HTML5 / CSS3:** For the core structure and styling.
* **Bootstrap 5:** Used for responsive grid layouts, ensuring the app looks great on both desktop monitors and mobile devices (crucial for farmers in the field).
* **JavaScript (Vanilla / Fetch API):** Handles form submission asynchronously and communicates with our backend ML API without requiring a page reload.

## 📁 Directory Structure
```text
├── static/
│   ├── css/
│   │   └── style.css       # Custom styling overrides
│   ├── js/
│   │   └── main.js         # API integration and form handling
│   └── images/             # Backgrounds and crop icons
├── templates/
│   └── index.html          # Main application interface


---

### 8. Page: `Usage`

```markdown
# 💡 Usage Guide

Using the Crop Recommendation System is incredibly straightforward.

## 📝 Step-by-Step Instructions

1. **Open the Application:** Navigate to the live web app link (or `localhost:5000` if running locally).
2. **Gather Your Data:** You will need recent soil test results and general weather data for your region.
3. **Enter Soil Metrics:**
   * Input the Nitrogen (N), Phosphorous (P), and Potassium (K) values in the designated fields.
   * Enter the soil's pH level.
4. **Enter Environmental Metrics:**
   * Input the average Temperature (°C).
   * Input the average Humidity (%).
   * Input the average yearly Rainfall (mm).
5. **Get Recommendation:** Click the **"Predict Crop"** button.
6. **Review Results:** The system will display the most suitable crop for your specific conditions, helping you make an informed agricultural decision.

*(Note: Adding screenshots to this wiki page via drag-and-drop will heavily improve this guide!)*