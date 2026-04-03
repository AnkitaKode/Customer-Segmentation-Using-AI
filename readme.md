# 🚀 AI-Powered Customer Segmentation System

## 📌 Overview

This project builds an **AI-driven customer segmentation system** using unsupervised machine learning to group customers based on behavioral and financial attributes.

By leveraging clustering techniques, the system identifies hidden patterns in customer data, enabling businesses to make **data-driven marketing decisions**, improve customer targeting, and optimize revenue strategies.

---

## 🎯 Key Objectives

- Segment customers into meaningful behavioral groups
- Identify high-value vs low-value customer segments
- Enable data-driven marketing strategies
- Visualize customer patterns for better decision-making

---

## 🧠 ML Techniques Used

### 🔹 K-Means Clustering
- Groups customers based on similarity
- Optimized using the **Elbow Method**

### 🔹 Feature Scaling
- Ensures fair clustering using StandardScaler

### 🔹 PCA (Optional)
- Used for 2D visualization of clusters

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib  

---

## 📂 Project Structure
customer-segmentation/
│── customers.csv
│── segmentation.py
│── README.md


---

## 📊 Dataset Features

| Feature         | Description |
|----------------|------------|
| CustomerID     | Unique ID |
| Age            | Customer age |
| AnnualIncome   | Income (k$) |
| SpendingScore  | Score (1–100) |

---

## ⚙️ How It Works

1. Load dataset  
2. Preprocess data  
3. Scale features  
4. Apply K-Means  
5. Visualize clusters  

---

## 📈 Visualizations

- 📊 Customer Segmentation Scatter Plot  
- 📉 Income Distribution  
- 📊 Spending Score Distribution  
- 📊 Cluster Count Bar Chart  

---

## 🧩 Customer Segments

- 💎 High-Value Customers  
- 🟡 Mid-Level Customers  
- 📉 Low-Value Customers  

---

## 💡 Business Insights

- High-value customers → premium targeting  
- Mid-level → upselling opportunities  
- Low-value → discount campaigns  

---

## 🚀 How to Run

```bash
pip install pandas numpy matplotlib scikit-learn
python segmentation.py
