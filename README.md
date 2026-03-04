# 🕷️ Web Scraping & Data Cleaning

A Python project that scrapes public quotes data and processes it into a clean, structured CSV dataset.

## 📌 What it does

- Scrapes quotes and author names from [quotes.toscrape.com](https://quotes.toscrape.com/) using **BeautifulSoup** and **Requests**
- Structures the raw data into a clean table using **Pandas**
- Exports the final dataset as a **CSV file** (`citations.csv`)

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-brightgreen?style=flat)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

## 📁 Project Structure

```
web-scraping-data-analysis/
│
├── scraper.py        # Main scraping & cleaning logic
├── citations.csv     # Output — scraped quotes dataset
└── README.md
```

## 🚀 How to Run

```bash
# Install dependencies
pip install beautifulsoup4 pandas requests

# Run the scraper
python scraper.py
```

## 📊 Output

The script produces `citations.csv` — a clean, structured dataset with two columns:

| citation | auteur |
|---|---|
| "The world as we have created it..." | Albert Einstein |
| "It is our choices that show..." | J.K. Rowling |
| ... | ... |

---

*Academic project — Esprit School of Business · Business Computing Programme*
