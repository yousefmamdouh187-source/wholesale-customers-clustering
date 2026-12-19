# Wholesale Customers Clustering: K-means vs DBSCAN

## Dataset
UCI Wholesale Customers: 440 customers, annual spending on 6 product categories: Fresh, Milk, Grocery, Frozen, Detergents_Paper, Delicassen.

## Preprocessing
1. Dropped `Channel` (and `Region` if present) because they are categorical, not spending features.
2. Applied `log1p` because the data is heavily right-skewed.
3. Standardized features with `StandardScaler`.

## K-means
- Chose K using the Elbow method and Silhouette score.
- Best K = 2, Silhouette = 0.29.
- Cluster sizes: 252 and 188.

| Cluster | Fresh | Milk | Grocery | Frozen | Detergents_Paper | Delicassen |
|---|---|---|---|---|---|---|
| 0 (252) | 13973 | 2402 | 2919 | 3706 | 492 | 1038 |
| 1 (188) | 9356 | 10346 | 14697 | 2222 | 6085 | 2177 |

Interpretation: Cluster 0 spends mainly on Fresh and Frozen (restaurant/hotel-like). Cluster 1 spends mainly on Milk, Grocery and Detergents_Paper (retail-like).

![K-means k selection](kmeans_k_selection.png)

## DBSCAN
- `min_samples = 12`, `eps` chosen from the k-distance plot knee (about 1.5).
- Result: 1 cluster + 51 noise points.

![k-distance plot](dbscan_kdist.png)

## Comparison

| Metric | K-means | DBSCAN |
|---|---|---|
| Clusters | 2 | 1 |
| Noise points | 0 | 51 |
| Silhouette | 0.29 | not defined (1 cluster) |
| Interpretability | High | Low |

![Comparison](comparison.png)

## Conclusion
K-means is more suitable for this dataset. The goal is customer segmentation, and after log transform and scaling the data forms one connected cloud with no clear density gaps. DBSCAN therefore merges almost everything into one cluster and labels extreme customers as noise, and it is very sensitive to `eps`. K-means gives balanced, interpretable segments. DBSCAN is still useful for detecting outliers (customers with unusually large spending).
