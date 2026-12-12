# PROGREE Data Science Internship

This repository documents the practical work completed during the **PROGREE Remote Data Science Internship**. Each task is organized in a separate folder so the notebooks, datasets, generated outputs, visualizations, and reports are easy to review.

The projects focus on practical data collection, preprocessing, exploratory analysis, machine learning, and communicating results.

## Internship progress

| Task | Project | Status |
|---|---|---|
| 01 | Professional LinkedIn Announcement | Completed |
| 02 | Automated Web Scraping & Data Extraction | Completed |
| 03 | Customer Segmentation with Clustering | Completed |
| 04 | Time-Series Forecasting & Interpretability | Upcoming |

## Repository structure

```text
PROGREE-DATA-SCIENCE-INTERNSHIP/
├── README.md
├── Task-02-Web-Scraping/
│   ├── README.md
│   ├── PROGREE_Task_02_Web_Scraping.ipynb
│   ├── extracted_books.csv
│   └── PROGREE_Task_02_Report.docx
└── Task-03-Customer-Segmentation/
    ├── README.md
    ├── PROGREE_Task_03_Customer_Segmentation.ipynb
    ├── customer_segments.csv
    ├── cluster_summary.csv
    ├── silhouette_comparison.csv
    ├── run_summary.txt
    ├── PROGREE_Task_03_Customer_Segmentation_Report.docx
    ├── PROGREE_Task_03_Customer_Segmentation_Report.pdf
    └── visualizations/
        ├── cluster_distribution.png
        ├── cluster_profile_heatmap.png
        ├── customer_segmentation_pca_2d.png
        ├── elbow_method.png
        ├── feature_distributions.png
        ├── pca_explained_variance.png
        └── silhouette_scores.png
```

## Task 02 — Automated Web Scraping

Built a Python web-scraping pipeline using the [Books to Scrape](https://books.toscrape.com/) practice website. The notebook collects book information across catalogue pages and exports the extracted records to CSV.

The committed dataset contains **1,000 book records**, including titles, prices, numeric ratings, availability status, and product URLs.

**Tools:** Python, Requests, BeautifulSoup, lxml, Pandas, and Google Colab.

- [Task 02 project folder](./Task-02-Web-Scraping/)
- [Task 02 notebook](./Task-02-Web-Scraping/PROGREE_Task_02_Web_Scraping.ipynb)
- [Task 02 report (DOCX)](./Task-02-Web-Scraping/PROGREE_Task_02_Report.docx)
- [Extracted dataset (CSV)](./Task-02-Web-Scraping/extracted_books.csv)

## Task 03 — Customer Segmentation

Applied unsupervised machine learning to the UCI Online Retail dataset. Customer-level behavioral features were engineered, standardized, reduced with PCA, and grouped using K-Means clustering.

The completed analysis retained **4,338 customers** from **392,617 cleaned transaction rows**. The selected model used **two clusters**, with a Silhouette Score of **0.3650** and **98.18%** explained variance retained across four PCA components.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

- [Task 03 project folder](./Task-03-Customer-Segmentation/)
- [Task 03 notebook](./Task-03-Customer-Segmentation/PROGREE_Task_03_Customer_Segmentation.ipynb)
- [Task 03 report (PDF)](./Task-03-Customer-Segmentation/PROGREE_Task_03_Customer_Segmentation_Report.pdf)
- [Task 03 report (DOCX)](./Task-03-Customer-Segmentation/PROGREE_Task_03_Customer_Segmentation_Report.docx)
- [Customer-level results](./Task-03-Customer-Segmentation/customer_segments.csv)
- [Cluster summary](./Task-03-Customer-Segmentation/cluster_summary.csv)
- [Evaluation comparison](./Task-03-Customer-Segmentation/silhouette_comparison.csv)
- [Visualizations](./Task-03-Customer-Segmentation/visualizations/)

**Interpretation note:** The available dataset version does not include `InvoiceNo` or `StockCode`. Frequency, UniqueProducts, and AverageOrderValue therefore use documented proxy definitions. See the Task 03 README and report before interpreting the segments.

## Reproducing the projects

1. Open the relevant notebook in Google Colab or Jupyter Notebook.
2. Read the dataset and methodology notes at the beginning of the notebook.
3. Run the notebook cells in order.
4. Compare the generated outputs with the committed CSV files and visualizations.

Large raw source datasets are not committed when they can be retrieved from their original source. Results may vary if the source data or execution environment changes.

## Notes

- Task 01 LinkedIn evidence: [Professional LinkedIn Announcement](https://www.linkedin.com/feed/update/urn:li:activity:7531182836058349568/).
- Task 04 materials will be added after the task is completed.
- Task 03 includes explicit notes about proxy metrics caused by missing source columns.

---

*Maintained as a learning and project portfolio for the PROGREE Data Science Internship.*
