# Summary Report

### Problem and Dataset
A mall chain like Phoenix Marketcity wants to know what type of shoppers come to the mall, so that they can plan store layout, events and loyalty rewards for each type. For this I used the Mall Customer Segmentation dataset from Kaggle. It has 200 customers and 5 columns: CustomerID, Gender, Age, Annual Income (k$) and Spending Score (1-100). There were no missing values in the data.

### Features used
I tried two feature sets:
- 2D - Annual Income and Spending Score
- 5D - Age, Annual Income, Spending Score and encoded Gender (actually 4 columns)

With K-Means (k=5) the 2D set gave silhouette 0.555 and the 5D set gave only 0.314. Gender is just 0 or 1 so it divides the data by gender and not by shopping habits, and age also adds overlap. Because of this I used the 2D features for all three algorithms. Both sets were scaled using StandardScaler.

### Which algorithm was best
- K-Means (k=5): silhouette 0.555, Davies-Bouldin 0.572, Calinski-Harabasz 248.6
- Agglomerative (ward, 5 clusters): 0.554, 0.578, 244.4
- DBSCAN (eps=0.4, min_samples=7): 0.495, 0.579, 155.0 with 10% noise

K-Means was the best on all three metrics. Agglomerative was very close and put 98% of customers in the same group as K-Means. DBSCAN found only 4 groups because it joined the young high spenders with the average group, and it left 20 customers as noise. The K-Means result also matched what I saw in the scatter plot before clustering (5 groups like a cross shape), so it matches business intuition too. I checked it with 5 different random seeds and the score did not change.

### Shopper segments
- **Luxury Lovers (39):** around 33 years old, high income and high spending. Best customers for premium brands.
- **Trend Chasers (22):** youngest group (~25), low income but high spending score. They buy trendy things even with less money.
- **Regular Customers (81):** largest group, middle income and middle spending, around 43 years.
- **Bargain Hunters (23):** low income and low spending, around 45 years. They mostly come for sales and discounts.
- **Wealthy Savers (35):** high income but very low spending. They can spend but are not spending at the mall right now.

### Next steps
- Collect more data like purchase category, number of visits per month and loyalty app activity, because income and spending score alone do not tell what people buy.
- Use semi-supervised learning if the marketing team can label some customers.
- Make a small API using the saved scaler and model, so the mall app can give a persona to a new member when they sign up and show offers for that persona.
