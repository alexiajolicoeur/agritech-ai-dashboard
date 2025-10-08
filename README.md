# 🌱 AI and Dashboard for Agritech

This project applies **Machine Learning** to analyze soil health and provide actionable recommendations to farmers for better irrigation and soil management.

## 🧩 Overview
- Simulates soil datasets (moisture, temperature, pH, nutrients, organic matter)
- Uses a **Random Forest Classifier** to predict soil condition:
  - 🟢 Healthy → Keep current practices  
  - 🟠 At Risk → Consider irrigation or compost  
  - 🔴 Degraded → Add organic matter & rest the land
- Visualizes data with a **soil monitoring dashboard**

## 🧠 Tech Stack
- Python (NumPy, Pandas, Matplotlib)
- Scikit-learn
- Jupyter Notebook / VS Code


## 🚀 Run Locally
```bash
git clone https://github.com/<alexiajolicoeur>/agritech-ai-dashboard.git
cd agritech-ai-dashboard
pip install -r requirements.txt
jupyter notebook

## 🌾 Future Enhancements
- Integrate live IoT data (ESP32 + Firebase)
- Deploy a Streamlit web dashboard
- Add cloud data storage for large-scale farms


