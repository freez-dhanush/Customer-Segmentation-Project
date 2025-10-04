# Customer Segmentation using RFM Analysis

## 📖 Project Overview
This project performs an in-depth analysis of a transactional e-commerce dataset to identify distinct customer segments. Using **RFM (Recency, Frequency, Monetary) analysis** and unsupervised machine learning (**K-Means clustering**), customers are grouped based on their purchasing behavior. The resulting segments provide actionable insights that can be used to develop targeted and effective marketing strategies, ultimately improving customer engagement and retention.

---

## 📊 Dataset
The project utilizes the **Online Retail Dataset** from the UCI Machine Learning Repository. This is a transnational dataset that contains all the transactions occurring between 01/12/2010 and 09/12/2011 for a UK-based and registered non-store online retail.

- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)
- **Size:** Approximately 540,000 records.

---

## ⚙️ Workflow
The analysis followed a structured data science workflow:

1.  **Data Cleaning & Preprocessing:** Handled missing values (especially `CustomerID`), removed duplicate entries, and filtered out returned orders (negative quantities).
2.  **Exploratory Data Analysis (EDA):** Investigated the data to uncover initial patterns, including identifying top-selling products, analyzing monthly sales trends, and finding the highest-spending customers.
3.  **Feature Engineering:** Calculated **Recency, Frequency, and Monetary (RFM)** values for each customer to transform the transactional data into a customer-centric view.
4.  **Data Transformation:** Applied a **logarithmic transformation** to the RFM features to normalize their distributions and handle skewness, making the data more suitable for clustering.
5.  **Model Training:** Implemented the **K-Means clustering** algorithm. The optimal number of clusters (`k=4`) was determined using the Elbow Method, which minimizes the Within-Cluster Sum of Squares (WCSS).
6.  **Segment Analysis & Interpretation:** Analyzed the characteristics of each cluster based on their average RFM values and created actionable customer personas.

---

## 💡 Key Findings: Customer Segment Personas
The analysis successfully identified 4 distinct customer segments, each with unique behaviors and needs.

### 🏆 Cluster 2: Champions / Loyal Customers
- **Characteristics:** Very low Recency, very high Frequency, and very high Monetary value. These are the most valuable customers who purchase recently, frequently, and spend the most.
- **Recommended Action:** Reward them with loyalty programs, exclusive access to new products, and personalized communication to maintain their loyalty.

### 🌱 Cluster 3: Potential Loyalists
- **Characteristics:** Low to medium Recency, medium Frequency, and medium Monetary value. These are active customers who have the potential to become Champions.
- **Recommended Action:** Engage them with membership programs, recommend related products, and offer loyalty points to increase their purchase frequency.

### ✨ Cluster 1: New / Promising Customers
- **Characteristics:** Low Recency, but very low Frequency and Monetary value. They are new to the platform and have made a recent purchase.
- **Recommended Action:** Nurture them with welcome offers, provide strong onboarding support, and encourage their next purchase through targeted promotions.

### 💔 Cluster 0: Lost Customers
- **Characteristics:** Very high Recency (have not purchased in a long time), low Frequency, and low Monetary value. They are inactive and at high risk of churning.
- **Recommended Action:** Attempt to re-engage them with personalized "we miss you" campaigns, special discounts, or feedback surveys to understand their reasons for inactivity.

---

## 🛠️ Tools and Libraries Used
- **Programming Language:** `Python`
- **Libraries:**
    - `Pandas` for data manipulation and analysis.
    - `NumPy` for numerical operations.
    - `Matplotlib` & `Seaborn` for data visualization.
    - `Scikit-learn` for K-Means clustering and data preprocessing.
- **Environment:** `Jupyter Notebook`