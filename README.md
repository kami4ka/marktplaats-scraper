# Marktplaats Scraper

A Python scraper for extracting product listings from [Marktplaats](https://www.marktplaats.nl/) using the [ScrapingAnt API](https://scrapingant.com/).

## Features

- Scrapes product listings from Marktplaats category pages
- Extracts: title, price, description, location, condition, shipping info, seller name
- Supports URL-based pagination (multiple pages per category)
- Supports multiple categories (electronics, phones, gaming, fashion, etc.)
- Exports results to CSV and JSON formats
- Automatic deduplication of listings

## Prerequisites

- Python 3.10+
- ScrapingAnt API key ([Get one here](https://scrapingant.com/))

> **Note:** The ScrapingAnt free plan has a concurrency limit of 1 thread. For faster scraping with multiple concurrent requests, consider upgrading to a paid plan.

## Installation

1. Clone the repository:
```bash
git clone https://github.com/kami4ka/marktplaats-scraper.git
cd marktplaats-scraper
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set your ScrapingAnt API key:
```bash
export SCRAPINGANT_API_KEY="your-api-key-here"
```

## Usage

### Basic Usage

Scrape default categories (Windows Laptops + iPhone):
```bash
python main.py -v
```

### Scrape Specific Categories

```bash
python main.py --categories "computers-en-software/windows-laptops" -v
```

### Scrape Multiple Pages

```bash
python main.py --pages 3 -v
```

### Scrape All Categories

```bash
python main.py --all-categories -v
```

### List Available Categories

```bash
python main.py --list-categories
```

### Custom Output Paths

```bash
python main.py --output-csv my_listings.csv --output-json my_listings.json -v
```

## Available Categories

### Electronics
- Computers en Software: `computers-en-software`
- Windows Laptops: `computers-en-software/windows-laptops`
- Apple MacBook: `computers-en-software/apple-macbook`
- Monitoren: `computers-en-software/monitoren`
- Tablets: `computers-en-software/tablets`

### Audio & TV
- Audio, TV en Foto: `audio-tv-en-foto`
- Televisies: `audio-tv-en-foto/televisies`
- Luidsprekers: `audio-tv-en-foto/luidsprekers`
- Koptelefoons: `audio-tv-en-foto/koptelefoons`

### Phones
- Mobiele Telefoons: `telecommunicatie/mobiele-telefoons`
- Apple iPhone: `telecommunicatie/mobiele-telefoons-apple-iphone`
- Samsung Phones: `telecommunicatie/mobiele-telefoons-samsung`

### Gaming
- Spelcomputers en Games: `spelcomputers-en-games`
- PlayStation: `spelcomputers-en-games/playstation`
- Xbox: `spelcomputers-en-games/xbox`
- Nintendo: `spelcomputers-en-games/nintendo`

### Home & Garden
- Huis en Inrichting: `huis-en-inrichting`
- Meubels: `huis-en-inrichting/meubels`
- Tuin en Terras: `tuin-en-terras`

### Vehicles
- Fietsen en Brommers: `fietsen-en-brommers`
- Heren Fietsen: `fietsen-en-brommers/fietsen-heren`
- Dames Fietsen: `fietsen-en-brommers/fietsen-dames`

### Fashion
- Kleding Dames: `kleding-dames`
- Kleding Heren: `kleding-heren`
- Sieraden, Tassen en Uiterlijk: `sieraden-tassen-en-uiterlijk`

## Output Format

### CSV Fields
- `title` - Product name
- `price` - Listed price (e.g., "€ 99,95", "Bieden", "Gratis")
- `description` - Product description
- `location` - Seller location (e.g., "Amsterdam", "Heel Nederland")
- `listing_url` - Direct link to the listing
- `category` - Category name
- `condition` - Item condition (Nieuw, Gebruikt, Zo goed als nieuw, Refurbished)
- `shipping` - Shipping options (Verzenden, Ophalen, Ophalen of Verzenden)
- `seller_name` - Seller name
- `date_posted` - Posting date (e.g., "Vandaag", "Gisteren", "12 jan")
- `scraped_at` - UTC timestamp of when data was scraped

### Sample Output

```csv
title,price,description,location,listing_url,category,condition,shipping,seller_name,date_posted,scraped_at
Office 2024 Professional Plus,€ 99,95,Binnen 1 minuut in je mailbox,Heel Nederland,https://www.marktplaats.nl/v/computers-en-software/office-software/a1506778875-office-2024-professional-plus,Windows Laptops,Nieuw,Verzenden,Licentie Wereld,Vandaag,2025-01-12T22:00:00+00:00
```

## Project Structure

```
MarktplaatsScraper/
├── main.py           # CLI entry point
├── scraper.py        # Main scraper class
├── models.py         # Data models (Listing, ListingCollection)
├── config.py         # Configuration settings
├── utils.py          # Utility functions
├── requirements.txt  # Python dependencies
├── output/           # Output directory for CSV/JSON files
└── README.md
```

## How It Works

1. **API Request**: Uses ScrapingAnt's browser rendering with Dutch residential proxy to access Marktplaats
2. **Wait for Content**: Waits for listing cards to load using CSS selector `.hz-Listing`
3. **Pagination**: Supports URL-based pagination (`/l/category/p/2/`, `/l/category/p/3/`, etc.)
4. **Parsing**: Extracts listing data from card elements using BeautifulSoup
5. **Deduplication**: Removes duplicate listings based on URL
6. **Export**: Saves results to CSV and JSON formats

## Rate Limiting

The scraper includes built-in delays between requests to respect rate limits. For the ScrapingAnt free tier with 1 thread concurrency, expect approximately 30-60 seconds per page.

## License

MIT License
