# mall-shopper-segmentation-unsupervised-learning

Practical exam (Unsupervised Learning, Set B): Mall Shopper Profiling

The goal of this project is to divide mall customers into groups based on their income and spending, using K-Means, Agglomerative Clustering and DBSCAN, and then suggest what the mall can do for each group.

## Dataset
Mall Customer Segmentation Data (Kaggle)
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

200 rows, columns: CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100)

## How to run
1. Clone the repo
```
git clone https://github.com/<username>/mall-shopper-segmentation-unsupervised-learning.git
cd mall-shopper-segmentation-unsupervised-learning
```
2. Install libraries
```
pip install -r requirements.txt
```
3. Open `MallShopperSegmentation_UnsupervisedLearning.ipynb` in Jupyter and run all cells (Mall_Customers.csv should be in the same folder)

## Files in this repo
- MallShopperSegmentation_UnsupervisedLearning.ipynb - main notebook
- Mall_Customers.csv - dataset
- mall_scaler.pkl - StandardScaler fitted on income and spending score
- mall_segmentation_model.pkl - final K-Means model
- summary_report.md - short report
- requirements.txt
- images/ - plots used below

## Results
K-Means with k = 5 gave the best result:

- K-Means: silhouette 0.555, DB index 0.572, CH index 248.6
- Agglomerative (ward): silhouette 0.554, DB index 0.578, CH index 244.4
- DBSCAN (eps 0.4, min_samples 7): silhouette 0.495, DB index 0.579, CH index 155.0, 10% noise

## Shopper personas
- **Luxury Lovers** - high income and high spending, should be targeted with premium brands and VIP events
- **Trend Chasers** - young customers with low income but high spending, like fast fashion, EMI and cashback offers
- **Regular Customers** - average income and average spending, biggest group, festival offers and loyalty points work for them
- **Bargain Hunters** - low income and low spending, they look for discounts and BOGO offers
- **Wealthy Savers** - high income but low spending, need personal shopping service and quality focused offers to spend more

## Screenshots
Income vs spending score (raw data)

![](images/income_spending.png)

Elbow curve

![](images/elbow.png)

Silhouette score

![](images/silhouette.png)

K-Means clusters

![](images/kmeans.png)

Dendrogram

![](images/dendrogram_cut.png)

Agglomerative clusters

![](images/hierarchical.png)

k-NN distance plot for eps

![](images/knn.png)

DBSCAN tuning heatmap

![](images/dbscan_heatmap.png)

DBSCAN clusters

![](images/dbscan.png)

## Video
Video link: (paste link here)
