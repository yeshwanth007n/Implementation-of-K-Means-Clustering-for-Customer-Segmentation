# Implementation-of-K-Means-Clustering-for-Customer-Segmentation

## AIM:
To write a program to implement the K Means Clustering for Customer Segmentation.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm.
1. **Start** the program.
2. **Import** the required libraries (`numpy`, `pandas`, `matplotlib.pyplot`, and `KMeans`).
3. **Load** the `Mall_Customers.csv` dataset and select `Annual Income (k$)` and `Spending Score (1-100)` as features.
4. **Find the optimal $K$** by plotting WCSS values for $K = 1$ to $10$ using the Elbow Method (optimal $K = 5$).
5. **Train** the K-Means model with $K = 5$ and predict the cluster labels for each customer.
6. **Plot** the 5 customer clusters along with their centroids on a scatter plot.
7. **Stop** the program.

## Program:
```
/*
Program to implement the K Means Clustering for Customer Segmentation.
Developed by: Yeshwanth S 
RegisterNumber: 212225060310

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans

df = pd.read_csv('Mall_Customers.csv')

X = df[['Annual Income (k$)', 'Spending Score (1-100)']].values

wcss = []
for i in range(1, 11):
    kmeans = KMeans(n_clusters=i, init='k-means++', random_state=42, n_init=10)
    kmeans.fit(X)
    wcss.append(kmeans.inertia_)

plt.figure(figsize=(8, 4))
plt.plot(range(1, 11), wcss, marker='o', linestyle='--')
plt.title('The Elbow Method')
plt.xlabel('Number of clusters (K)')
plt.ylabel('WCSS')
plt.grid(True)
plt.tight_layout()
plt.show()

kmeans = KMeans(n_clusters=5, init='k-means++', random_state=42, n_init=10)
y_kmeans = kmeans.fit_predict(X)

df['Cluster'] = y_kmeans
print("First 10 rows of Clustered Customer Data:\n")
print(df[['CustomerID', 'Gender', 'Age', 'Annual Income (k$)', 'Spending Score (1-100)', 'Cluster']].head(10))

print("\nCluster Summary (Count & Mean Values):")
print(df.groupby('Cluster')[['Annual Income (k$)', 'Spending Score (1-100)']].agg(['count', 'mean']).round(2))

plt.figure(figsize=(9, 5))
colors = ['red', 'blue', 'green', 'cyan', 'magenta']
labels = [
    'Cluster 1 (Standard)',
    'Cluster 2 (Target / High Income - High Spend)',
    'Cluster 3 (Careless / Low Income - High Spend)',
    'Cluster 4 (Careful / High Income - Low Spend)',
    'Cluster 5 (Sensible / Low Income - Low Spend)'
]

for i in range(5):
    plt.scatter(X[y_kmeans == i, 0], X[y_kmeans == i, 1],
                s=80, c=colors[i], label=labels[i])

plt.scatter(kmeans.cluster_centers_[:, 0], kmeans.cluster_centers_[:, 1],
            s=250, c='yellow', edgecolor='black', marker='*', label='Centroids')

plt.title('K Means Clustering for Customer Segmentation')
plt.xlabel('Annual Income (k$)')
plt.ylabel('Spending Score (1-100)')
plt.legend(bbox_to_anchor=(1.02, 1), loc='upper left')
plt.tight_layout()
plt.show()  
*/
```

## Output:
<img width="997" height="1041" alt="Screenshot 2026-11-30 083945" src="https://github.com/user-attachments/assets/eff9831f-012c-4e47-ad9f-a4d280763ac7" />
<img width="1115" height="815" alt="Screenshot 2026-11-30 084006" src="https://github.com/user-attachments/assets/6ecfb8f8-9c8b-423e-8f0b-4d2fa0cf1480" />



## Result:
Thus the program to implement the K Means Clustering for Customer Segmentation is written and verified using python programming.
