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

## 🪴 Dashboard Previews
| Soil Monitoring | Feature Importance |
|------------------|-------------------|
| ![Scatter Plot](assets/screenshots/dashboard.png) | ![Feature Importance](assets/screenshots/feature_importance.png) |

## 🚀 Run Locally
```bash
git clone https://github.com/<your-username>/agritech-ai-dashboard.git
cd agritech-ai-dashboard
pip install -r requirements.txt
jupyter notebook
