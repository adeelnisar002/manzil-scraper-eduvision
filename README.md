# EduVision Web Scraper

A Python web scraper to extract university institution data from eduvision.edu.pk.

## Features

- Extracts institution data (Institute, City, Degree, Duration, Fee, Deadline)
- Handles network errors with retry logic
- Cleans and processes data (removes numbering, parses fees, splits degree/duration)
- Exports to both CSV and JSON formats
- Robust error handling for malformed data

## Installation

1. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the scraper:
```bash
python scraper.py
```

The scraper will:
1. Fetch the webpage
2. Extract table data
3. Save results to `output.csv` and `output.json`

## Output

The scraper generates two files:
- `output.csv` - Spreadsheet-compatible format
- `output.json` - JSON format for programmatic access

## Data Structure

Each record contains:
- **Institute**: University/institution name (cleaned, no numbering)
- **City**: City location
- **Degree**: Degree type (e.g., "BS")
- **Duration**: Program duration (e.g., "4 Years")
- **Fee**: Fee amount as integer
- **Deadline**: Application deadline (DD-MM-YYYY format)

## Customization

To scrape a different URL, modify the `url` variable in the `main()` function in `scraper.py`.

