# Farmer-AI-Detection
An AI-powered dashboard for farmers that uses NASA open data to predict climate risks like droughts, floods, and heatwaves. Features real-time risk maps, AI forecasts, and farmer-friendly alerts via WhatsApp/SMS, helping farmers make smarter, climate-resilient decisions.

Farmers are highly vulnerable to climate risks like irregular rainfall, rising temperatures, and soil moisture loss. This project provides a web-based dashboard that combines NASA satellite data + AI predictions to:

✅ Fetch real-time weather & climate data from NASA APIs

✅ Predict climate risks (Low / Medium / High) using Machine Learning

✅ Visualize temperature, rainfall, and soil moisture on an interactive dashboard

✅ Send alerts via WhatsApp/SMS in farmer-friendly language

✅ Enable better crop planning & disaster preparedness

⚙️ Tech Stack

Backend: Python (FastAPI/Flask)

Frontend: React.js + Chart.js / Plotly.js + Leaflet.js (for maps)

AI/ML: Scikit-learn / TensorFlow (risk prediction model)

APIs/Datasets:

NASA POWER (weather, solar, rainfall)

NASA GPM (precipitation anomalies)

NASA NEO (soil moisture, vegetation index)

Alerts: Twilio API (WhatsApp/SMS)

🌍 Workflow (System Architecture)

NASA APIs → Data Processing → AI Risk Prediction → Backend → Dashboard + Alerts

🎯 Features

Farmer-friendly dashboard with traffic-light risk indicators

Climate predictions for next 7 days

Interactive maps and graphs

Instant WhatsApp/SMS alerts

Support for local languages (customizable)

🚜 Impact

This project helps farmers adapt to climate change, minimize crop loss, and make smarter farming decisions with AI-driven insights.
