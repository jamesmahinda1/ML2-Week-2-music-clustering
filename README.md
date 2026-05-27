# Music Clustering on Spotify Songs

Clustering ~10,000 Spotify songs by their audio features to find natural music vibe groupings without using genre labels. Compares K-Means, Hierarchical Clustering, DBSCAN, and Gaussian Mixture Models.

Capstone project for Advanced Machine Learning II (Week 2).

## What is in here

- `notebooks/music_clustering.ipynb` - the main notebook (load, EDA, preprocessing, four clustering methods, comparison, conclusion)
- `notebooks/07_Week_2_project.ipynb` - original Zindua starter brief
- `data/spotify_data.csv` - the dataset (10000 songs with audio features)

## Methods covered

- K-Means with elbow method and silhouette score for picking K
- Hierarchical clustering with dendrogram (on a 2000 song subsample due to memory limits)
- DBSCAN with k-distance plot for picking eps
- Gaussian Mixture Models
- PCA and t-SNE for visualizing clusters in 2D

## Main finding

K-Means with K=5 split songs into recognizable music vibes (happy pop, ballads, live recordings, hip-hop, rock/electronic) without ever using a genre label. The t-SNE plot showed the five clusters as clearly separate regions, while PCA looked more mashed up because it can only show linear separations.

## Author

James Mahinda
