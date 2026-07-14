# 🌾 RuralPulse
### AI-Driven Cash Flow Prediction & Risk Flagging for Rural Micro Enterprises

**Built for:** NABARD Hackathon @ Global Fintech Fest (GFF) 2026  
**Team:** 404 Brain Found · RV College of Engineering, Bengaluru

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![Status](https://img.shields.io/badge/Status-Under%20Development-orange)

---

## 📌 Overview

**RuralPulse** is an AI-powered cash flow forecasting and early warning platform designed for rural micro-enterprises. By combining simulated financial records, anonymized UPI transaction patterns, commodity prices, and climate data, the system predicts cash flow **3–6 months in advance**, identifies financial risks, and provides actionable insights for both enterprises and field officers.

---

## 🧩 Problem Statement

Millions of rural micro-enterprises, including SHGs, FPOs, and individual entrepreneurs, struggle to access formal credit due to the lack of reliable financial histories. Existing monitoring systems are manual and reactive, making it difficult to identify financial stress before repayment issues occur.

RuralPulse enables **proactive credit assessment** by forecasting future cash flow and generating explainable early-warning risk alerts.

---

## ✨ Key Features

- 📈 AI-powered **3–6 month cash flow forecasting**
- 🚨 Early warning system with **Green / Amber / Red** risk alerts
- 🔀 Data fusion using financial records, anonymized UPI patterns, commodity prices, and climate data
- 💳 Repayment Capacity Score for improved credit assessment
- 👥 Enterprise and Field Officer dashboards
- 🌐 Offline support with SMS fallback and multilingual alerts

---

## 🏗️ System Architecture

```
Financial Records + UPI Patterns + Market & Climate Data
                        │
                        ▼
              Feature Engineering
                        │
                        ▼
          LightGBM / XGBoost Forecasting
                        │
                        ▼
        Rule-Based + ML Risk Assessment
                        │
                        ▼
   Enterprise Dashboard │ Field Officer Dashboard
                        │
                        ▼
          SMS & Multilingual Alerts
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
|--------|--------------|
| Machine Learning | Python, Pandas, NumPy, Scikit-learn, LightGBM/XGBoost |
| Backend | FastAPI (or Flask) |
| Frontend | React, Tailwind CSS |
| Data Sources | Agmarknet, IMD, Simulated Financial & UPI Data |

---

## 📂 Repository Structure

```
ruralpulse/
│
├── data/
│   ├── raw/
│   ├── simulated/
│   └── generator.py
│
├── model/
│   ├── features.py
│   ├── train.py
│   └── risk_engine.py
│
├── backend/
│
├── frontend/
│
├── docs/
│
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/ruralpulse.git

cd ruralpulse

python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate

pip install -r requirements.txt
```

---

## 📊 Data Sources

- Simulated Financial & UPI datasets
- Agmarknet Commodity Price Data
- IMD Rainfall & Climate Data
- NABARD & RBI Public Reports

---

## 🎯 Impact

- Improve access to formal credit for rural enterprises
- Enable proactive financial risk monitoring
- Support field officers with explainable AI insights
- Build scalable digital infrastructure for rural finance

---

## 🗺️ Roadmap

- [ ] Synthetic data generation
- [ ] Public data integration (Agmarknet & IMD)
- [ ] Cash flow forecasting model
- [ ] Risk scoring engine
- [ ] Enterprise Dashboard
- [ ] Field Officer Dashboard
- [ ] Offline & SMS support
- [ ] Explainability layer
- [ ] Demo deployment

---

## 🚧 Project Status

This project is currently under development as part of the **NABARD Hackathon @ Global Fintech Fest 2026**.

---

## 👥 Team

**Team:** 404 Brain Found  
**Institution:** RV College of Engineering, Bengaluru

| Name | Primary Role 
|------|--------------|------------------|
| Jeevith R Chavan | **Project Lead & ML Engineer** 
| Harish Sudhakar Matake | **Backend Developer** 
| Jeevan R Chavan | **Frontend Developer** 
| Abhishek Y S | **Data Engineer & Research** 
| Shiva | **UI/UX & Presentation Lead** 
---

## ⭐ Support

If you find this project interesting, consider giving it a **⭐ Star** to support our work.
