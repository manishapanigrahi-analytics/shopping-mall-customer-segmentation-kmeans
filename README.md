# Shopping Mall Customer Segmentation with K-Means

This project performs customer segmentation for a shopping mall using K-Means clustering on the popular Mall Customers dataset. The goal is to identify distinct customer groups so the marketing team can design targeted campaigns.

## Project Overview

The analysis segments customers based on:
- Annual income
- Spending score
- Age
- Gender (encoded for modeling)

Multiple clustering levels are explored: univariate (income only), bivariate (income + spending score), and multivariate (age, income, spending, gender).

## Business Problem

The mall wants to understand:
- Which customer groups are most valuable
- How to personalize offers instead of using a one-size-fits-all strategy
- Which segments deserve premium treatment, discounts, or engagement campaigns

Customer segmentation helps reduce wasted marketing spend and improve sales and customer satisfaction.

## Approach

1. Exploratory Data Analysis (EDA)
2. Feature engineering (clusters for income, income + spending score, and full feature set)
3. K-Means clustering with optimal number of clusters selected using the elbow method
4. Visualization of clusters (2D plots, count plots, and summaries)
5. Business interpretation of each cluster

## Key Insights

- Income alone is not enough: customers with similar income can have very different spending behaviors.
- Bivariate clustering on income and spending score reveals clear personas such as:
  - High income + high spending (top priority, premium offers)
  - Low income + high spending (discount seekers)
  - High income + low spending (need engagement / loyalty campaigns)
  - Low income + low spending (lowest marketing priority)
- Multivariate clustering using age, income, spending score, and gender gives a more realistic view of customer behavior for real-world marketing.

## Tech Stack

- Python, pandas, NumPy
- scikit-learn (KMeans, StandardScaler)
- Matplotlib, Seaborn
- Google Colab Notebook

## Files in this Repository

- `Portfolio_Project_2_Shopping_Mall.ipynb` – full analysis notebook
- `clustering_bivaraiate.jpg` – example bivariate clustering visualization
- `Clustering_Mall Customers.csv` – data set
- `README.md` – project documentation

## Learning Outcomes

This project demonstrates:
- Applying K-Means clustering for customer segmentation
- Working with demographic and behavioral features
- Interpreting clusters into meaningful business personas
- Communicating results visually for non-technical stakeholders


