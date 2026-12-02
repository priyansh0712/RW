<p align="center">
  <img src="assets/header.svg" alt="Unsupervised Machine Learning PR-1 Banner" width="100%">
</p>

<br>

<img src="assets/title_overview.svg" alt="Project Overview" width="100%">

<br>

<img src="assets/q1_unsupervised_clustering.svg" alt="Unsupervised Customer Segmentation Workflow" width="100%">

<br>

| 📁 Dataset | 🎯 Paradigm | 🧬 Features | 🏆 Best Model | 📊 Clusters | 📈 Silhouette |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **[Mall_Customers.csv](Mall_Customers.csv)** | Unsupervised | `Annual_Income` & `Spending_Score` | **K-Means** | **$k = 5$** | **0.555** |

> 📓 **Notebook**: **[PR1_Mall_Customer_Clustering.ipynb](PR1_Mall_Customer_Clustering.ipynb)** · **[HTML Report](PR1_Mall_Customer_Clustering.html)**

<br>

---

<img src="assets/title_tools.svg" alt="Tools & Libraries Used" width="100%">

<br>

<p align="left">
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54">
  <img src="https://img.shields.io/badge/Jupyter-3F3F3F?style=for-the-badge&logo=jupyter&logoColor=F37626">
  <img src="https://img.shields.io/badge/Pandas-%23150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/NumPy-%23013243?style=for-the-badge&logo=numpy&logoColor=white">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white">
  <img src="https://img.shields.io/badge/SciPy-%230C55A5?style=for-the-badge&logo=scipy&logoColor=white">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white">
  <img src="https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white">
</p>

> 📦 Dependencies: **[requirements.txt](requirements.txt)**

<br>

---

<img src="assets/title_task_1.svg" alt="Task 1 — Data Loading & Exploratory Analysis" width="100%">

<br>

**200 rows × 5 columns** · `0` missing values · `0` duplicates:

| Column | Type | Range | Stats | Action |
| :--- | :---: | :---: | :---: | :--- |
| `CustomerID` | `int64` | 1 – 200 | Unique ID | Dropped |
| `Gender` | `object` → `int64` | 0 / 1 | 56% Female, 44% Male | `LabelEncoder` (`0`/`1`) |
| `Age` | `int64` | 18 – 70 | Mean `38.85` | Scaled (`df_scaled`) |
| `Annual_Income` | `int64` | 15 – 137 k\$ | Mean `60.56` k\$ | Renamed & Scaled |
| `Spending_Score` | `int64` | 1 – 99 | Mean `50.20` | Renamed & Scaled |

<br>

<img src="PR1_Screenshots/PR1_Screenshots/01_Task1.4_Univariate_Distributions.png" alt="Univariate Distributions" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/02_Task1.5_Pairplot.png" alt="Pairplot of All Features" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/03_Task1.5_Correlation_Heatmap.png" alt="Correlation Heatmap" width="100%">

<br>

* **Weak Correlations**: Strongest is `Age` vs `Spending_Score` ($r \approx -0.33$).
* **Best Pair**: `Annual_Income` vs `Spending_Score` clearly separates into **5 groups**.

<br>

---

<img src="assets/title_task_2.svg" alt="Task 2 — Feature Scaling & Feature Selection" width="100%">

<br>

$$z = \frac{x - \mu}{\sigma}$$

```python
scaler = StandardScaler()
df_scaled = pd.DataFrame(
    scaler.fit_transform(df[["Age", "Annual_Income", "Spending_Score"]]),
    columns=["Age", "Annual_Income", "Spending_Score"]
)
df_scaled["Gender"] = df["Gender"]  # unscaled
df_2f = df_scaled[["Annual_Income", "Spending_Score"]]
```

* Equalizes feature scale ($\mu = 0, \sigma = 1$) so distance-based clustering isn't dominated by `Annual_Income`.

<br>

---

<img src="assets/title_task_3.svg" alt="Task 3 — K-Means Clustering" width="100%">

<br>

$$J = \sum_{j=1}^{k} \sum_{x_i \in C_j} \|x_i - \mu_j\|^2$$

<img src="PR1_Screenshots/PR1_Screenshots/04_Task3.1_Elbow_Method.png" alt="K-Means Elbow Method" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/05_Task3.2_Silhouette_Score.png" alt="K-Means Silhouette Score" width="100%">

<br>

* Both **Elbow** and **Silhouette (`0.5547`)** agree on **$k = 5$**.

<br>

<img src="PR1_Screenshots/PR1_Screenshots/06_Task3.4_KMeans_Clusters.png" alt="K-Means Clusters with Centroids" width="100%">

<br>

| Cluster | Count | Age | Income (k\$) | Spending | Segment |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **0** | 81 | 42.7 | 55.3 | 49.5 | Average Income, Average Spenders |
| **1** | 39 | 32.7 | 86.5 | 82.1 | High Income, High Spenders |
| **2** | 22 | 25.3 | 25.7 | 79.4 | Low Income, High Spenders |
| **3** | 35 | 41.1 | 88.2 | 17.1 | High Income, Low Spenders |
| **4** | 23 | 45.2 | 26.3 | 20.9 | Low Income, Low Spenders |

<br>

---

<img src="assets/title_task_4.svg" alt="Task 4 — Agglomerative Hierarchical Clustering" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/07_Task4.1_Dendrogram.png" alt="Ward Linkage Dendrogram" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/08_Task4.3_Hierarchical_Clusters.png" alt="Hierarchical Clusters" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/09_Task4.4_KMeans_vs_Hierarchical.png" alt="K-Means vs Hierarchical" width="100%">

<br>

| Hier Cluster | Count | Age | Income (k\$) | Spending | Match w/ K-Means |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **0** | 32 | 41.0 | 89.4 | 15.6 | Cluster 3 |
| **1** | 39 | 32.7 | 86.5 | 82.1 | Cluster 1 (100%) |
| **2** | 85 | 42.5 | 55.8 | 49.1 | Cluster 0 |
| **3** | 21 | 25.3 | 25.1 | 80.0 | Cluster 2 |
| **4** | 23 | 45.2 | 26.3 | 20.9 | Cluster 4 (100%) |

* **98.0% Agreement**: `196 / 200` customers match (`4` border points differ).

<br>

---

<img src="assets/title_task_5.svg" alt="Task 5 — DBSCAN Clustering" width="100%">

<br>

<img src="assets/q3_dbscan_core_border_noise.svg" alt="DBSCAN Core, Border, and Noise Geometry" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/10_Task5.1_4NN_Distance_Plot.png" alt="4-NN Distance Plot" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/11_Task5.4_DBSCAN_Clusters.png" alt="DBSCAN Clusters and Noise" width="100%">

<br>

| `eps` | `min_samples` | Clusters | Noise | Silhouette | Note |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 0.2 | 3 – 6 | 4 – 13 | 44 – 95 | 0.470 – 0.617 | Too fragmented |
| 0.3 | 3 – 6 | 6 – 9 | 14 – 48 | 0.472 – 0.530 | Over-split |
| **0.4** | **5** | **4** | **15 (7.5%)** | **0.478** | 🏆 **Chosen Optimum** |
| 0.5 | 3 – 6 | 2 | 7 – 11 | 0.388 – 0.401 | Over-merged |
| 0.6 | 3 – 6 | 1 | 0 – 6 | `NaN` | Collapsed |

| DBSCAN Label | Count | Income / Spend | Role |
| :---: | :---: | :---: | :--- |
| **`-1`** | 15 (7.5%) | \$96.1k / 61.8 | Noise / Outliers |
| **`0`** | 115 (57.5%) | \$48.3k / 51.7 | Average + Low-Income High-Spend continuum |
| **`1`** | 11 (5.5%) | \$23.7k / 8.9 | Low Income, Low Spenders |
| **`2`** | 32 (16.0%) | \$80.9k / 83.6 | High Income, High Spenders |
| **`3`** | 27 (13.5%) | \$83.9k / 14.4 | High Income, Low Spenders |

<br>

---

<img src="assets/title_task_6.svg" alt="Task 6 — Algorithm Comparison & Business Insights" width="100%">

<br>

<img src="assets/q2_clustering_paradigms.svg" alt="Clustering Paradigms Comparison" width="100%">

<br>

<img src="PR1_Screenshots/PR1_Screenshots/12_Task6.1_Three_Algorithm_Comparison.png" alt="Three-Panel Clustering Comparison" width="100%">

<br>

### 🏆 Algorithm Leaderboard

| Rank | Algorithm | Clusters | Noise | Silhouette | Verdict |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 🥇 | **K-Means** | **5** | 0 | **0.555** | 🏆 **Recommended Champion** |
| 🥈 | **Hierarchical (Ward)** | **5** | 0 | **0.554** | Best for dendrogram hierarchy |
| 🥉 | **DBSCAN** ($\varepsilon=0.4, ms=5$) | **4** | 15 | **0.478** *(no noise)* | Best for outlier detection |

### 🎯 Marketing Action Plan

| Segment | Size | Marketing Action |
| :--- | :---: | :--- |
| **High Income, High Spenders** | 39 | **VIP Loyalty** — Exclusive rewards & early access |
| **High Income, Low Spenders** | 35 | **Premium Campaigns** — Personalized luxury offers |
| **Low Income, High Spenders** | 22 | **Youth & Social Deals** — Student discounts & EMI |
| **Low Income, Low Spenders** | 23 | **Budget Promos** — Combo packs & coupons |
| **Average Income, Average Spenders** | 81 | **Points Card** — Repeat-visit loyalty rewards |

<br>

---

<img src="assets/title_insights.svg" alt="Key Insights" width="100%">

<br>

* ✔ **2D Feature Clarity**: Standardized `Annual_Income` & `Spending_Score` reveal 5 distinct clusters.
* ✔ **Strong Consensus**: Elbow, Silhouette (`0.555`), and Ward Dendrogram all select **$k = 5$** (`98%` match).
* ✔ **DBSCAN Trade-off**: Detects `15` outliers (`-1`) but merges dense middle clusters (`0.478` Silhouette).

<br>

---

<img src="assets/title_results.svg" alt="Key Results & Conclusion" width="100%">

<br>

```
========================================================================
🏆 RECOMMENDED MODEL: K-Means Clustering (k = 5)
========================================================================
  • Silhouette Score   : 0.555 (Best compactness & separation)
  • Ward Agreement     : 98.0% (196 / 200 customers)
  • Deployment         : Instant prediction via kmeans.predict()
========================================================================
```

<br>

---

### 👤 Priyansh Vekariya

* 📍 Ahmedabad, Gujarat, India
* ⭐ If you found this project useful, feel free to star and fork the repository!
* 📐 **Unsupervised Learning · K-Means · Hierarchical · DBSCAN · Customer Segmentation**
