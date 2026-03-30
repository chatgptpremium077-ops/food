Project Name: Food Consumption Predictor

Description:
This is a cloud-based application that predicts food usage, budget status, and spoilage risk using multiple APIs.

Requirements:
- Python 3.11
- FastAPI
- Uvicorn

Installation:
1. Install dependencies:
   pip install -r requirements.txt

2. Run the backend server: (Local)
   uvicorn application:app --reload

2.1 Only run html file if this project is deploye succesfully
3. Open the frontend:
   Open index.html in browser

Usage:
- Enter household size
- Add grocery items
- Enter budget
- Click Predict

APIs Used:
- Weather API (Open-Meteo)
- Classmate API
- Custom Budget API

Deployment:
- deployed on Render

Author:
Your Name