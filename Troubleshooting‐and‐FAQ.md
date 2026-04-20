# 🔧 Troubleshooting & FAQ

Running into issues? Here are the solutions to the most common problems.

## ⚠️ Common Errors

**Error: `ModuleNotFoundError: No module named 'sklearn'`**
* **Cause:** You haven't installed the necessary Python packages.
* **Fix:** Ensure your virtual environment is activated and run: `pip install -r requirements.txt`

**Error: `Model file not found` or `FileNotFoundError: model.pkl`**
* **Cause:** The serialized `.pkl` or `.joblib` ML model file is missing from your directory.
* **Fix:** You may need to run the training script locally first. Check the repo for a `train_model.py` or `notebooks/` folder, run it, and it will generate the model file.

**Error: `Port 5000 is already in use`**
* **Cause:** Another application is using the default Flask port.
* **Fix:** Run the app on a different port using: `flask run --port 5001`.

## ❓ Frequently Asked Questions

**Q: Can I use this for crops not listed in the prediction output?**
*A:* Currently, the model only predicts classes it was trained on. To add new crops, we need to gather data for those crops and retrain the model.

**Q: How accurate is the rainfall metric?**
*A:* Rainfall should be an annual average or season-specific average depending on your planting cycle.