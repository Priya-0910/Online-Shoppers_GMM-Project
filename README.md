# Online Shoppers Segmentation using GMM

## Objective
To group online shopping sessions into clusters based on browsing behaviour, using a Gaussian Mixture Model.

## Steps
1. Imported libraries and loaded the data
2. Explored the data: `head()`, `shape`, `info()`, `columns`
3. Encoded text columns into numbers
4. Removed the target column `Revenue` (clustering is unsupervised)
5. Scaled the features
6. Tuned the number of clusters (k = 2 to 6)
7. Assigned a cluster to each session
8. Counted visitor types in each cluster
9. Compared cluster means using `groupby()`
10. Evaluated clustering with the Silhouette Score

## Tools
Python, Pandas, Scikit-learn, Google Colab

## Results
- Best number of clusters: **[apna k likho]**
- Silhouette Score: **[apna score likho]**
- Cluster insights: **[har cluster ke baare mein 1 line]**

## How to Run
Open `online_shoppers_GMM.ipynb` in Google Colab, upload the dataset and run all cells.
