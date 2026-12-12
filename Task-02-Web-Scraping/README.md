# Task 02 — Automated Web Scraping & Data Extraction Pipeline

## Project overview

This project implements an automated web-scraping pipeline using Python. It collects book information from [Books to Scrape](https://books.toscrape.com/), a practice website designed for learning web scraping.

The pipeline retrieves catalogue pages, extracts selected book attributes, stores the records in a Pandas DataFrame, and exports the results to a CSV file.

## Data source

- **Website:** https://books.toscrape.com/
- **Target:** Public book catalogue pages
- **Pagination:** Follows the website's `Next` link, subject to the configured maximum page count.

## Data fields

| Field | Description |
|---|---|
| `Title` | Book title |
| `Price_GBP` | Book price in GBP |
| `Numeric_Rating` | Star rating converted to a number from 1 to 5 |
| `Availability_Status` | Availability text shown on the listing |
| `URL` | Absolute URL of the book detail page |

## Technologies

- Python
- Requests — sends HTTP requests
- BeautifulSoup with lxml — parses HTML
- Pandas — stores and exports structured records
- urllib.parse — resolves relative links
- time — adds a delay between page requests
- Google Colab — notebook execution environment

## Pipeline workflow

1. Send an HTTP GET request to a catalogue page.
2. Parse the returned HTML with BeautifulSoup.
3. Select product cards using the `article.product_pod` CSS selector.
4. Extract each book's title, price, rating, availability, and product URL.
5. Follow the pagination link to process subsequent pages.
6. Store the extracted records in a Pandas DataFrame.
7. Export the dataset as `extracted_books.csv`.

## How to run

1. Open the [notebook in Google Colab](https://colab.research.google.com/github/Rofiqunnabi/PROGREE-DATA-SCIENCE-INTERNSHIP/blob/main/Task-02-Web-Scraping/PROGREE_Task_02_Web_Scraping.ipynb).
2. Run the installation/import cells if included.
3. Run the scraping function cell.
4. Execute:

   ```python
   book_df = run_scraping_pipeline(max_pages=50)
   display(book_df.head(10))
   ```

5. Inspect the resulting DataFrame and save or download the generated CSV.

## Results and deliverables

The committed dataset contains **1,000 extracted book records**.

- [Executed Jupyter notebook](./PROGREE_Task_02_Web_Scraping.ipynb)
- [Extracted dataset (CSV)](./extracted_books.csv)
- [Task report (DOCX)](./PROGREE_Task_02_Report.docx)

## Limitations

- The pipeline depends on the source website's HTML structure and CSS selectors.
- Network failures or website changes may interrupt extraction.
- The maximum page count is configurable; the project run used a maximum of 50 pages.
- The project uses CSV storage rather than a database.

## Responsible use

This project uses the Books to Scrape practice website. Requests include a delay between pages. Review a website's terms and scraping policies before collecting data from other websites.

## Project structure

```text
Task-02-Web-Scraping/
├── README.md
├── PROGREE_Task_02_Web_Scraping.ipynb
├── extracted_books.csv
└── PROGREE_Task_02_Report.docx
```
