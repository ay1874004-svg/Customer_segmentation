# 🛍️ Customer Segmentation using K-Means Clustering

## 📌 Project Overview

This project performs **Customer Segmentation** using the **K-Means Clustering** algorithm to group customers based on their purchasing behavior and demographic information. Customer segmentation helps businesses understand different customer groups and create targeted marketing strategies, improve customer satisfaction, and increase sales.

The project includes data preprocessing, exploratory data analysis (EDA), clustering, visualization, and business insights.

---

## 🎯 Objectives

* Clean and preprocess customer data.
* Explore customer demographics and spending behavior.
* Determine the optimal number of customer segments using the Elbow Method.
* Apply K-Means clustering to group similar customers.
* Visualize customer segments.
* Generate business insights for targeted marketing.

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook / Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* Power BI (Dashboard)

---

## 📂 Project Structure

```text
Customer-Segmentation/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebook/
│   └── Customer_Segmentation.ipynb
│
├── images/
│   ├── elbow_method.png
│   ├── customer_clusters.png
│   └── pairplot.png
│
├── models/
│   ├── kmeans.pkl
│   └── scaler.pkl
│
├── dashboard/
│   └── Customer Dashboard.pbix
│
├── README.md
└── LICENSE
```

---

## 📊 Dataset

The dataset contains customer demographic and spending information.

### Features

| Feature                | Description                                  |
| ---------------------- | -------------------------------------------- |
| CustomerID             | Unique customer identifier                   |
| Gender                 | Male or Female                               |
| Age                    | Customer age                                 |
| Annual Income (k$)     | Annual income in thousands of dollars        |
| Spending Score (1-100) | Spending behavior score assigned by the mall |

---

## 🔄 Project Workflow

1. Import required libraries
2. Load the dataset
3. Data cleaning and preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature scaling
6. Determine the optimal number of clusters using the Elbow Method
7. Train the K-Means clustering model
8. Visualize customer segments
9. Interpret cluster characteristics
10. Save the trained model
11. Predict the segment for new customers

---

## 📈 Exploratory Data Analysis

The following visualizations were created:

* Gender Distribution
* Age Distribution
* Annual Income Distribution
* Spending Score Distribution
* Pair Plot
* Correlation Analysis

---

## 🤖 Machine Learning Model

### Algorithm

**K-Means Clustering**

### Steps

* Feature Selection
* Standardization using StandardScaler
* Elbow Method
* Model Training
* Cluster Prediction

---

## 📉 Visualizations

The project includes:

* Elbow Method Graph
* Customer Cluster Scatter Plot
* Pair Plot
* Distribution Charts
* Cluster Summary

---

## 📊 Power BI Dashboard

The Power BI dashboard contains:

* Total Customers KPI
* Average Annual Income
* Average Spending Score
* Customers by Cluster
* Income vs Spending Scatter Plot
* Gender Distribution
* Average Spending by Cluster
* Interactive Filters (Gender & Cluster)

---

## 💼 Business Insights

The customer segments help businesses identify different customer groups such as:

* High Income – High Spending (VIP Customers)
* High Income – Low Spending
* Low Income – High Spending
* Low Income – Low Spending
* Average Income – Average Spending

These insights can be used to:

* Design personalized marketing campaigns
* Improve customer retention
* Increase sales through targeted promotions
* Optimize loyalty programs
* Enhance customer experience

---

## 🚀 How to Run the Project

### Clone the Repository

```bash
git clone repository
```

### Navigate to the Project

```bash
cd customer-segmentation
```

### Run the Notebook

Open the Jupyter Notebook or Google Colab notebook and execute all cells.

---

## 📦 Requirements

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
joblib
```

Install using:

```bash
pip install -r requirements.txt
```

---

## 📌 Project Outcomes

* Customer Data Analysis
* Data Visualization
* Customer Segmentation using Machine Learning
* Business Intelligence
* Predictive Customer Grouping
* Power BI Dashboard Development

---

## 📸 Sample Outputs

* Elbow Method Plot
* Cluster Visualization
* Customer Distribution Charts
* Interactive Power BI Dashboard

---

## 🔮 Future Improvements

* Use Hierarchical Clustering and DBSCAN for comparison.
* Deploy the model using Streamlit or Flask.
* Integrate real-world retail transaction data.
* Automate customer segment predictions through a web application.
* Build a real-time dashboard using Power BI Service.

---

## 👨‍💻 Author

**Adarsh Yadav**

Engineering Student | Data Analytics & Machine Learning Enthusiast

GitHub: https://github.com/ay1874004-svg

LinkedIn: https://www.linkedin.com/in/adarsh-yadav-1a4766328/

---

## ⭐ If you found this project helpful

If you like this project, consider giving it a ⭐ on GitHub and feel free to fork it for learning and experimentation.
