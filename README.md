# lastLabMLwasan

WASAN SAEED ALDOSSARY

2240007802

# Credit Card Customer Segmentation using K-Means Clustering

## Lab Overview
In this lab, K-Means Clustering was used to segment credit card customers into different groups based on their financial behavior and credit card usage patterns.

The main goal of this lab is to discover hidden patterns in the dataset and better understand customer behavior. This can help companies improve marketing strategies, customer services, and financial decision-making.



# Dataset Information
The dataset contains several financial features related to credit card customers, including:

- BALANCE
- PURCHASES
- CASH_ADVANCE
- CREDIT_LIMIT
- MINIMUM_PAYMENTS
- PURCHASE_FREQUENCY
- PAYMENTS
- and other customer behavior features.



# Lab Steps

## 1. Importing Libraries
The required Python libraries for data analysis, visualization, and machine learning were imported, including:

- Pandas
- NumPy
- Matplotlib
- Scikit-learn



## 2. Loading and Exploring the Dataset
The dataset was loaded using Pandas, and several exploratory steps were performed such as:

- Viewing the first rows of the dataset
- Checking dataset dimensions
- Inspecting data types
- Generating descriptive statistics

This helped in understanding the structure and quality of the data before processing.



## 3. Data Cleaning

### Removing the CUST_ID Column
The CUST_ID column was removed because it is only a unique identifier and does not contribute meaningful information for clustering.

### Handling Missing Values
Some columns contained missing values, including:

- MINIMUM_PAYMENTS
- CREDIT_LIMIT

The missing values were handled by replacing them with the mean value of each column.



## 4. Data Visualization
Several visualizations were created to better understand the dataset, including:

- Histograms
- Correlation Heatmap
- Scatter Plots

These visualizations helped identify relationships and patterns between customer features.



## 5. Feature Scaling
StandardScaler was used to standardize the dataset before applying K-Means.

Scaling is important because K-Means relies on distance calculations, and features with larger values could dominate the clustering process.



# Applying K-Means Clustering

## 6. Using the Elbow Method
The Elbow Method was used to determine a suitable number of clusters (K) by analyzing inertia values.



## 7. Using the Silhouette Score
Silhouette Score was calculated for K values from 2 to 10 to evaluate cluster quality and separation.

Based on both the Elbow Method and Silhouette Score, the final K value was selected.



## 8. Building the Final Model
The final K-Means model was trained using the selected K value.

Cluster labels were then added to the original dataset to identify the customer group for each record.



## 9. Cluster Analysis
A summary table was created using groupby() to calculate the average values of features within each cluster.

This helped in understanding the characteristics of each customer segment.



## 10. PCA Visualization
PCA (Principal Component Analysis) was used to reduce the dataset into two dimensions for visualization purposes.

The clusters were plotted in a 2D graph to visually examine the separation between customer groups.



# Conclusion
This lab demonstrated how unsupervised learning techniques such as K-Means Clustering can be used to analyze customer behavior and create meaningful customer segments.

The clustering results can help businesses:
- Improve customer targeting
- Personalize marketing campaigns
- Identify high-value customers
- Understand customer financial behavior



# Acknowledgment

Finally, I would like to sincerely thank my doctor HIND for all the effort, guidance, and support throughout this course
I truly learned many valuable concepts and practical skills that will help me in future projects and my career journey
Thank you for making this learning experience meaningful and enjoyable.<3