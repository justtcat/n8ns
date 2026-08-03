# 📚 Book Web Scraper

A simple n8n workflow that scrapes book data from **Books to Scrape**.

## Features

- Scrapes book titles
- Scrapes prices
- Scrapes ratings
- Outputs clean JSON data

## Tools Used

- n8n
- HTTP Request
- HTML Extract
- JavaScript
- Set Node

## Workflow

```
Start
↓
HTTP Request
↓
HTML Extract
↓
JavaScript
↓
Output
```

## Output

Each item contains:

- Book
- Price
- Rating

## How to Use

1. Import `.json` file into n8n.
2. Run the workflow.
3. View the extracted data.

## Future Improvements

- Scrape all pages
- Save to Google Sheets
- Export to CSV
- Run on a schedule
