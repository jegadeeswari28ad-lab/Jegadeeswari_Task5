# Customer Segmentation Analysis (iFood Dataset)

## Project Overview
This project focuses on customer segmentation analysis using the iFood marketing dataset. The goal is to group customers based on their purchasing behavior, income, and engagement patterns using clustering techniques. This helps in understanding different customer types and improving targeted marketing strategies.

---

## Dataset
The dataset used is the iFood marketing campaign dataset containing customer demographics, purchase history, and campaign response data.

### Features include:
- Income, Age, Education, Marital Status
- Purchase amounts (Wines, Fruits, Meat, Fish, Sweet, Gold)
- Purchase channels (Web, Store, Catalog)
- Website visits and campaign responses

---

## Objectives
- Clean and preprocess data
- Perform exploratory data analysis (EDA)
- Create meaningful features
- Apply clustering (K-Means)
- Visualize customer segments
- Generate business insights

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Workflow

### 1. Data Loading
Loaded dataset from Excel file (`ifood_df.xlsx`)

### 2. Data Cleaning
- Removed duplicates
- Handled missing values

### 3. Feature Engineering
Created new features:
- TotalSpent = sum of all product purchases
- TotalPurchases = total purchases across channels
- EngagementScore = customer activity level

### 4. Exploratory Data Analysis
- Income distribution
- Spending patterns
- Income vs Spending relationship

### 5. Clustering
- Applied StandardScaler for normalization
- Used Elbow Method to find optimal clusters
- Applied K-Means clustering

### 6. Visualization
- Scatter plot of Income vs Total Spending
- Cluster-based segmentation visualization

---

## Customer Segments

- High Value Customers: High income, high spending
- Potential Customers: High income, low spending
- Regular Customers: Moderate income and spending
- Low Engagement Customers: Low activity and spending

---

## Results
- Successfully segmented customers into meaningful groups
- Identified purchasing behavior patterns
- Generated actionable business insights

---

## Conclusion
This project demonstrates how clustering can be used to understand customer behavior and support data-driven marketing strategies.
