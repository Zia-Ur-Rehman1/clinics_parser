# README

This repository ships a single scraper (`bin/scrape_clinics`) that gathers clinic
information from the archived `myfootdr.com.au` site. Share this README together
with the script when validating the deliverable.

## Requirements

- Ruby 3.3.4 (`.ruby-version` is included)
- Bundler (`gem install bundler` if needed)
- `curl`

Install dependencies once:

```bash
bundle install
```

This pulls in `nokogiri`, which the scraper uses for HTML parsing.

## Scraping archived clinics

```
bin/scrape_clinics                  # writes clinics_YYYYMMDD.csv
bin/scrape_clinics --stdout         # print CSV to STDOUT instead
bin/scrape_clinics --refresh        # rebuild caches before writing CSV
```

These commands fetch the archived `our-clinics` listing and region pages, then
produce a CSV with the columns `Name of Clinic`, `Address`, `Email`, `Phone`,
`Services` (services joined with `|`).

Each clinic row contains:

- Clinic name 
- Address 
- Email 
- Phone number 
- Pipe-separated list of service cards

If a clinic page cannot be reached after multiple attempts, the script leaves the
row blank for address/email/phone, logs the failure, and marks the clinic as
`failed` in the status cache so a later run can retry automatically. By default,
`bin/scrape_clinics` writes a timestamped CSV (e.g., `clinics_20250115.csv`) in
the current directory; pass `--stdout` to stream the CSV instead.

## Caching & resume

- `tmp/clinic_links_cache.json`: snapshot of the region pages + clinic URLs.
  Delete this or pass `--refresh` to rebuild the link graph.
- `tmp/clinic_status_cache.json`: per-clinic success/failure metadata and the
  last good payload. Ordinary runs skip clinics already marked `success`, which
  keeps subsequent runs fast and light on Wayback. Use `--refresh` to force a
  full re-scrape and rebuild this cache.
