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
docker build -t crop-recommender:latest .