# ⚡ Agentic AI-Based Dynamic Tariff Optimization for EV Charging Networks

## 📌 Project Overview

This project develops an AI-driven dynamic pricing system for EV charging stations using real-world charging session data. The system analyzes charging demand patterns, predicts future energy demand using Machine Learning, and dynamically adjusts charging tariffs to reduce congestion and improve revenue.

The project was developed as part of **Open Project 2026 – Society of Business**.

---

## 🎯 Objectives

- Analyze EV charging demand patterns
- Identify peak usage periods
- Predict future energy demand using Machine Learning
- Develop a dynamic pricing engine
- Compare dynamic pricing against a flat-rate pricing strategy
- Improve charging station utilization and revenue

---

## 📊 Dataset

This project uses:

1. **ACN Charging Session Dataset**
   - Real-world EV charging session data
   - Charging duration
   - Energy delivered
   - Arrival and departure times

2. **UrbanEV Dataset**
   - EV charging demand and utilization data
   - Used for additional analysis and validation

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🤖 Machine Learning Model

A **Random Forest Regressor** is used to predict charging demand based on:

- Hour of the day
- Charging duration
- Parking duration

### Evaluation Metrics

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

---

## 📈 Key Analyses

- Charging demand by hour
- Energy delivered distribution
- Weekend vs weekday charging behavior
- Demand heatmaps
- Congestion probability estimation
- Dynamic pricing simulation
- Revenue comparison

---

## 🚦 Dynamic Pricing Strategy

The pricing engine adjusts tariffs according to predicted demand:

### Low Demand
- Discount pricing
- Encourages station usage

### Medium Demand
- Standard pricing

### High Demand
- Surge pricing
- Reduces congestion and balances load

---

## 📂 Project Structure

```text
EV-Dynamic-Pricing/
│
├── DATA_SET/
│
├── images/
│
├── Presentation/
│   └── EV_Dynamic_Pricing_Final_Deck.pdf
│
├── EV_Dynamic_Pricing.ipynb
│
├── requirements.txt
│
└── README.md
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone <repository-link>
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

---

## 📋 Results

The proposed dynamic pricing framework:

- Identifies congestion-prone periods
- Predicts charging demand
- Adjusts tariffs automatically
- Improves revenue compared to flat pricing
- Demonstrates the potential of AI-driven EV charging management

---

## ⚠️ Limitations

- Fixed baseline electricity price assumed
- Price elasticity of demand not modeled
- Results depend on available historical data
- Demand patterns may vary across locations

---

## 👨‍💻 Author

**Ayush Girhay**  
B.Tech, IIT Roorkee

Open Project 2026 – Society of Business

---

## 📜 License

This project is intended for educational and research purposes.