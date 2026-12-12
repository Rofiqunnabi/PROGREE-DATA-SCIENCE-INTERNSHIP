# PROGREE Data Science Internship

This repository documents the practical work I completed during the **PROGREE Remote Data Science Internship**. Each task is kept in its own folder so the notebooks, datasets, visual results, and reports are easy to review.

The projects focus on working with real datasets, building Python-based workflows, and explaining what the results mean—not just producing code.

## Internship progress

| Task | Project | Status |
|---|---|---|
| 01 | Professional LinkedIn Announcement | Completed |
| 02 | Automated Web Scraping & Data Extraction | Completed |
| 03 | Customer Segmentation with Clustering | Completed |
| 04 | Time-Series Forecasting & Interpretability | Upcoming |

## Repository layout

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
```

## Task 02 — Automated Web Scraping

The second task involved building a small web-scraping pipeline using the Books to Scrape practice website. The notebook collects book information across catalogue pages and stores the extracted records in a CSV file.

The dataset contains **1,000 book records**, including titles, prices, numeric ratings, availability status, and product URLs.

**Main tools:** Python, Requests, BeautifulSoup, lxml, Pandas, and Google Colab.

[Open Task 02](./Task-02-Web-Scraping/)

## Task 03 — Customer Segmentation

The third task applies unsupervised machine learning to retail transaction data. Customer-level behavioral features are created from the available UCI Online Retail dataset, standardized, reduced with PCA, and grouped using K-Means. The notebook and task README are currently in the repository; generated CSV outputs, plots, and the formal report are prepared separately and still need to be uploaded.

The executed analysis retained **4,338 customers** from **392,617 cleaned transaction rows**. The selected model used **two clusters**, with a Silhouette Score of **0.3650**. The notebook and task README explain the workflow, results, and dataset-specific limitations.

**Main tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

[Open Task 03](./Task-03-Customer-Segmentation/)

## Reproducing the projects

1. Open the relevant `.ipynb` notebook in Google Colab or Jupyter Notebook.
2. Read the notes at the beginning of the notebook, especially the dataset requirements.
3. Run the notebook cells from top to bottom.
4. Check the generated CSV files and visualizations against the results described in the task README.

The notebooks download or load their source datasets as described in the code. Large raw datasets are not committed to this repository when they can be retrieved from their original source.

## Notes

- Results are based on the data and execution environment available when each notebook was run.
- Task 03 includes explicit notes about proxy metrics caused by missing source columns; these should be considered when interpreting the segments.
- Task 01's LinkedIn post URL/screenshot has not yet been added as evidence. Task 04 materials will be added when that task is completed.

---

*Maintained as a learning and project portfolio for the PROGREE Data Science Internship.*
