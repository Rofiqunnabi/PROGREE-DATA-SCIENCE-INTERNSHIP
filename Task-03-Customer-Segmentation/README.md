# Task 03 — Customer Segmentation

This project explores customer purchasing behavior in the UCI Online Retail dataset and applies unsupervised learning to group customers with similar characteristics.

The workflow converts transaction-level records into customer-level features, standardizes the data, applies Principal Component Analysis (PCA), and uses K-Means clustering to identify customer segments.

## Project workflow

1. Load the UCI Online Retail dataset and inspect its available columns.
2. Clean missing, invalid, and duplicate records.
3. Aggregate transaction records by customer.
4. Engineer behavioral features: Recency, Frequency, Monetary, Total Quantity, Unique Products, and an Average Order Value proxy.
5. Standardize numerical features with `StandardScaler`.
6. Apply PCA while retaining at least 95% of the variance.
7. Compare candidate cluster counts using the Elbow Method and Silhouette Score.
8. Fit K-Means and examine the resulting customer segments.
9. Export customer-level results, cluster summaries, evaluation scores, and visualizations.

## Dataset

**Source:** [UCI Machine Learning Repository — Online Retail (Dataset 352)](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset version used in the executed notebook contained six columns:

- `Description`
- `Quantity`
- `InvoiceDate`
- `UnitPrice`
- `CustomerID`
- `Country`

The analysis retained **392,617 cleaned transaction rows** and produced customer-level records for **4,338 customers**.

## Results

| Measure | Result |
|---|---:|
| Cleaned transaction rows | 392,617 |
| Customers segmented | 4,338 |
| PCA components retained | 4 |
| Explained variance retained | 98.18% |
| Selected number of clusters | 2 |
| Silhouette Score at K = 2 | 0.3650 |

### Segment overview

| Measure | Cluster 0 | Cluster 1 |
|---|---:|---:|
| Customers | 1,892 | 2,446 |
| Average Recency (days) | 36.81 | 135.64 |
| Average Frequency (timestamps) | 7.60 | 1.66 |
| Average Monetary | 4,185.52 | 395.17 |
| Average Total Quantity | 2,420.32 | 233.85 |
| Average Unique Products | 110.32 | 24.35 |

Cluster 0 represents the more recently active and higher-spending group in this analysis. Cluster 1 is comparatively less active and lower-spending. These are interpretations of the observed averages, not labels supplied by the dataset.

## Important data limitations

The available dataset variant did **not** include `InvoiceNo` or `StockCode`. The notebook therefore uses documented proxy measures:

- **Frequency** counts distinct `InvoiceDate` timestamps per customer, not verified invoice numbers.
- **Unique Products** counts distinct `Description` values, not stock codes.
- **Average Order Value** is Monetary divided by timestamp-based Frequency, so it is approximate.
- Cancellation invoices cannot be identified reliably without invoice numbers.
- Rows with non-positive quantity or unit price were excluded during preprocessing.

These limitations matter when interpreting the segment profiles. The clustering is exploratory and does not predict future customer behavior.

## Project files and deliverables

All generated outputs and both report formats are committed in this folder.

| File | Description |
|---|---|
| [Notebook](./PROGREE_Task_03_Customer_Segmentation.ipynb) | Executed analysis, code, outputs, and explanations |
| [PDF report](./PROGREE_Task_03_Customer_Segmentation_Report.pdf) | Final report for viewing and submission |
| [DOCX report](./PROGREE_Task_03_Customer_Segmentation_Report.docx) | Editable report |
| [customer_segments.csv](./customer_segments.csv) | Customer-level features and assigned cluster |
| [cluster_summary.csv](./cluster_summary.csv) | Summary statistics for each cluster |
| [silhouette_comparison.csv](./silhouette_comparison.csv) | Silhouette scores for tested cluster counts |
| [run_summary.txt](./run_summary.txt) | Execution summary, selected model, and feature limitations |
| [visualizations/](./visualizations/) | Seven generated charts |

### Visualizations

- [Customer segmentation PCA plot](./visualizations/customer_segmentation_pca_2d.png)
- [Cluster distribution](./visualizations/cluster_distribution.png)
- [Cluster profile heatmap](./visualizations/cluster_profile_heatmap.png)
- [Elbow method](./visualizations/elbow_method.png)
- [Silhouette scores](./visualizations/silhouette_scores.png)
- [PCA explained variance](./visualizations/pca_explained_variance.png)
- [Feature distributions](./visualizations/feature_distributions.png)

## Run the notebook

Open the [Task 03 notebook in Google Colab](https://colab.research.google.com/github/Rofiqunnabi/PROGREE-DATA-SCIENCE-INTERNSHIP/blob/main/Task-03-Customer-Segmentation/PROGREE_Task_03_Customer_Segmentation.ipynb).

1. Run the cells in order. The notebook installs/imports the required packages and retrieves the dataset.
2. Review the Elbow and Silhouette plots along with the final cluster profiles.
3. The notebook creates a `Task-03-Outputs` folder containing the CSV results, run summary, and visualizations.

## Tools used

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · UCI Machine Learning Repository · Google Colab
