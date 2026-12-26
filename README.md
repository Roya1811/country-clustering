# Country Clustering with K-Means and PCA
Grouping countries by socio-economic and health indicators to identify those most in need of aid.

## Data
Country-data.csv (Kaggle): 167 countries, 10 columns.

## Methods
- EDA and correlation analysis
- Converting exports, imports and health from % of GDP per capita to USD
- Feature scaling with StandardScaler
- K-Means (k = 3), chosen using the Elbow method, Silhouette score and interpretability
- PCA for 2D visualization

## Results
| Group | Countries |
|---|---|
| Least developed (priority for aid) | 48 |
| Developing | 91 |
| Developed | 28 |

The first two principal components explain 77.38% of the variance.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn

## How to run
Open the notebook in Jupyter and run all cells. Keep `Country-data.csv` in the same folder.
