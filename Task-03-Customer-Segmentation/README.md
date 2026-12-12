# Task 03 — Customer Segmentation

This project explores customer purchasing behavior in the UCI Online Retail dataset and uses unsupervised learning to group customers with similar characteristics.

The goal is to turn transaction-level records into a customer-level view, prepare meaningful behavioral features, and compare customer groups using PCA and K-Means clustering.

## Project workflow

1. Load the UCI Online Retail dataset and inspect its available columns.
2. Clean missing, invalid, and duplicate records.
3. Aggregate transaction records by customer.
4. Create behavioral features: Recency, Frequency, Monetary, Total Quantity, Unique Products, and an Average Order Value proxy.
5. Standardize the numerical features with `StandardScaler`.
6. Apply PCA to reduce dimensionality while retaining at least 95% of the variance.
7. Compare candidate cluster counts using the Elbow Method and Silhouette Score.
8. Fit K-Means and examine the resulting customer segments.
9. Export the customer-level results, cluster summary, evaluation scores, and visualizations.

## Dataset

**Source:** [UCI Machine Learning Repository — Online Retail (Dataset 352)](https://archive.ics.uci.edu/dataset/352/online+retail)

The version used in the executed Colab session contained these six columns:

- `Description`
- `Quantity`
- `InvoiceDate`
- `UnitPrice`
- `CustomerID`
- `Country`

The analysis retained **392,617 transaction rows** and produced customer-level records for **4,338 customers**.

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

Cluster 0 represents the more recently active and higher-spending group in this analysis. Cluster 1 is comparatively less active and lower-spending. These descriptions are interpretations of the observed averages, not labels supplied by the dataset.

## Important data limitations

The available dataset variant did **not** include `InvoiceNo` or `StockCode`. The notebook therefore uses clearly identified proxy measures:

- **Frequency** is the number of distinct `InvoiceDate` timestamps per customer, not a verified invoice count.
- **Unique Products** counts distinct `Description` values, not product stock codes.
- **Average Order Value** is calculated as Monetary divided by timestamp-based Frequency, so it is approximate.
- Cancellation invoices cannot be reliably identified without invoice numbers. The preprocessing instead excludes rows with non-positive quantity or unit price.

These limitations matter when interpreting the segment profiles. The clustering is exploratory and does not predict future customer behavior.

## Files

- `PROGREE_Task_03_Customer_Segmentation.ipynb` — complete notebook with code, outputs, and explanations.
- `customer_segments.csv` — customer-level features and assigned cluster.
- `cluster_summary.csv` — average feature profile by cluster.
- `silhouette_comparison.csv` — silhouette scores for tested cluster counts.
- `run_summary.txt` — concise execution summary.
- `visualizations/` — plots generated during the analysis.
- `PROGREE_Task_03_Customer_Segmentation_Report.docx` — editable technical report.
- `PROGREE_Task_03_Customer_Segmentation_Report.pdf` — report in PDF format.

## Run the notebook

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Run the cells in order. The notebook installs/imports the required packages and retrieves the dataset.
3. Review the Elbow and Silhouette plots along with the final cluster profiles.
4. The notebook creates a `Task-03-Outputs` folder containing the CSV results, summary, and visualization files.

## Tools used

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · UCI Machine Learning Repository · Google Colab
