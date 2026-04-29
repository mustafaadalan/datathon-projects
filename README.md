# 🌊 Hacettepe Datathon – Time Series Water Level Prediction

## 🚀 Overview
Ranked **14th** in Hacettepe Datathon.

The objective of this competition was to predict the water level in an industrial tank using time-series data collected from valve sensors.

---

## 🧠 Problem
This is a time-series regression problem where the goal is to estimate water level based on sensor signals over time.

Understanding temporal patterns and system behavior is critical for accurate predictions.

---

## ⚙️ Approach

### 🛠️ Core Model
- LightGBM
- Feature engineering:
  - Lag features
  - Differences (diff)
  - Cumulative features

### 🌊 Time Series Strategy
- Focused on capturing temporal dependencies
- Avoided overfitting with proper validation strategy

### ⚖️ Model Design
- Built a stable prediction pipeline combining statistical learning and time-based features

---

## 📊 Results
- Public Score: **22.04**
- Private Score: **24.08**
- Final Rank: **14th**

---

## 🎯 Key Insights
- Avoided overfitting in time-series modeling
- Applied domain knowledge (sensor & system behavior)
- Built a stable and generalizable model

---

## 🛠️ Tech Stack
- Python  
- LightGBM  
- Time Series Analysis  
- Feature Engineering  

---

## 📌 Note
This project was developed during a datathon with a focus on rapid experimentation and model stability.
