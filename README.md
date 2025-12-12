# 🕷️ Web Scraping with Scrapy

This project is designed to extract data from [books.toscrape.com](http://books.toscrape.com), clean it, and save it in structured and usable formats (Excel and JSON).  

It demonstrates a complete Scrapy workflow including:

- **Spiders**: for navigating categories and scraping book information.  
- **Items**: to define the structure of the scraped data (e.g., `BookItem`, `CategoryItem`).  
- **Pipelines**: to process, clean, deduplicate, and save data to Excel and JSON.  
- **Logging**: to track the spider's activity, errors, and pipeline operations in a log file.  

The project is designed to be modular and easy to extend for other scraping tasks or websites.


## Project structure

```
|   requirements.txt
|   scrapy.cfg
|
+---ecommerce
|   |   items.py           # Defines the data models (BookItem, CategoryItem)
|   |   middlewares.py     # Custom middlewares (if any)
|   |   pipelines.py       # Data processing pipelines (Excel, JSON, price conversion, deduplication)
|   |   settings.py        # Scrapy settings (logging, pipelines, logs, etc.)
|   |   __init__.py
|   |
|   +---spiders
|   |   |   book.py        # Main spider for scraping books and categories
|   |   |   __init__.py

+---log
|       rapport.log         # Scrapy log file capturing spider activity
|
\---outputs
    +---excel
    |       books.xlsx      # Excel file with scraped data
    |
    \---json
            archive_YYYYMMDDHHMMSS.json  # JSON archive of all scraped items

```

## Installation

Clone the repository :

```bash
git clone https://github.com/titibemo/scrapy-book-scraper
```

Create a virtual environment to isolate dependencies : Navigate to the project root, open a terminal and run the followinf commands:
```bash
# On windows
python3 -m venv venv 
venv\Scripts\activate         
```

Install the required packages :
```bash
pip install -r requirements.txt  
```

# Running the spider

To run the scraper, open in the terminal with the first file ecommerce ans execute :
```bash
scrapy crawl book # Our spider is called book
```

- The spider will automatically extract categories then visit each category to scrape the book inside.
- Data will be saved in:
```bash
outputs/excel/book.xlsx
```
Excel file with separate sheets for categories and books

```bash
outputs/json/archive_TIMESTAMP.json
```

JSON archive of all items

```bash
log/rapport.log 
```
for information and monitoring pruposes

### Scraping Configuration (Current Settings)

- The spider is currently set to scrape **one page every second**.
- For testing purposes, it only scrapes **the first 2 categories** and **the first 2 books in each category**.
- To modify these limits, open `spiders/book.py` and adjust or remove the `[:2]` slices on:
  - **Line 16** → limits the number of categories
  - **Line 31** → limits the number of books per category

  ### 📝 Logging Behavior

- During scraping, **logs are not printed to the terminal**.  
- All logging information (pipeline activity, spider progress, errors) is recorded in the file:





