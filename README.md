NPI-data-processor
==================

NPI-data-processor is a lightweight Python CLI pipeline for batch processing National Provider Identifier (NPI) datasets. It normalizes and deduplicates input lists of NPIs, enriches records using the CMS NPI Registry API, and—when the API returns no results—optionally scrapes the provider view page with Playwright to capture deactivation or error messages. The output is a structured CSV with provider name, NPI type, fax (if available), and an error/reason column.

Repository: https://github.com/peterjohnsondev/NPI-data-processor

Features
- Normalizes/cleans NPI values and removes duplicates
- Queries the CMS NPI Registry API for provider metadata
- Uses Playwright to scrape provider-view pages when API results are empty
- Outputs a single CSV (`provider_info.csv`) with consolidated results

Quick start
-----------
Clone and install dependencies:

```bash
git clone https://github.com/peterjohnsondev/NPI-data-processor.git
cd NPI-data-processor
pip install -r requirements.txt
# Install Playwright browser binaries (required for scraping)
playwright install chromium
playwright install-deps
```

Running
-------
The simplest way to run the processor against a CSV containing an `NPI` column (case-insensitive) is:

```bash
# Run directly with Python
python src/main.py data/sample_input.csv

# or, when installed via setuptools (if you update setup.py), use the console script
# npi-provider-scraper data/sample_input.csv
```

By default the script writes results to `provider_info.csv` in the working directory.

Input format
------------
- CSV file containing an `NPI` column (any casing). The processor will normalize numbers, drop blanks and deduplicate.

Output
------
- `provider_info.csv` with columns including `NPI`, `Name`, `NPI type`, `# Fax`, and `Error` (reasons such as "Fax number not available", "CMS deactivated this NPI", or API error messages).

Project layout
--------------
- `src/` — main package and modules:
	- `main.py` — CLI entry and orchestration
	- `api_utils.py` — functions that call the CMS NPI Registry API
	- `scraper.py` — Playwright-based scraper for provider-view pages
	- `utils.py` — helper functions (formatting and normalization)
- `data/` — sample input and sample output CSVs
- `notebooks/` — demo notebook showing how to use the code interactively

Notes and considerations
------------------------
- Playwright: scraping requires browser binaries; run `playwright install chromium` before using scraping functionality.
- setup.py currently contains the original package name and console-script entry. If you plan to publish or install the package, update `setup.py` to reflect `NPI-data-processor` and the desired console script name.
- No license file is included in the repository. Add a `LICENSE` if you intend to open-source this project.

Contributing
------------
Contributions and improvements are welcome. Please open an issue or pull request on the repository linked above.

Acknowledgements
----------------
This tool relies on the CMS NPI Registry API and Playwright for scraping.

