# Clinic Scraper

`bin/scrape_clinics` crawls the archived myfootdr.com.au directory, walks every
region page collected from the Internet Archive, and compiles a CSV of clinic
contact information plus services. Share this README when handing over the
script.

## How it works

1. Normalize every link so it points to the archived snapshot (`ARCHIVE_ROOT`).
2. Fetch the `our-clinics` listing, extract region cards, then fetch each
   region’s table of clinics.
3. Visit every clinic page, extracting address, email, phone (with fallback
   parsing), and the service cards shown on the page.
4. Cache the intermediate link graph and per-clinic scrape results so reruns are
   fast and gentle on Wayback.
5. Emit a CSV with columns `Name of Clinic`, `Address`, `Email`, `Phone`,
   `Services` (pipe-delimited service names).

## Requirements

- Ruby 3.3.4 (`.ruby-version` is included for `rbenv`/`asdf`)
- Bundler (`gem install bundler` if you do not already have it)
- `curl`

Install once:

```bash
bundle install
```

This pulls in `nokogiri` for HTML parsing along with the standard libs used by
the script.

## Usage

```
bin/scrape_clinics                  # writes clinics_YYYYMMDD.csv to cwd
bin/scrape_clinics --stdout         # print CSV instead of writing a file
bin/scrape_clinics --refresh        # ignore caches and re-fetch everything
bin/scrape_clinics --refresh --stdout
```

### Output fields

Each clinic row contains:

- Clinic name
- Street address (cleaned from `.clinic-metabox`)
- Email (direct `mailto:` or rendered text)
- Phone number (normalised `XX XXXX XXXX`, with fallback text parsing)
- `Services` – pipe-separated list of service cards discovered on the page

Failures are noted in the stderr logs. When a clinic cannot be fetched after the
configured retries, the script stores the failure in the status cache and leaves
the CSV columns blank so later runs can retry automatically.

## Caching & resume strategy

- `tmp/clinic_links_cache.json` – stores the full region list plus clinic URLs.
  Delete this file or pass `--refresh` if the upstream structure changes.
- `tmp/clinic_status_cache.json` – per-clinic metadata recording the last
  success/failure, captured payload, and timestamp. Keeps routine runs quick by
  skipping clinics already marked `success`. Use `--refresh` to repopulate.

Both caches are JSON and safe to inspect or version-control if desired.

## Troubleshooting

- **Wayback throttling:** The script already waits between requests and backs
  off on failures, but repeated throttling errors can still happen. Re-run later
  or add a longer delay if needed.
- **Empty CSV fields:** Usually means the clinic page lacked the element (rare)
  or Wayback temporarily failed. Check stderr logs or delete the status cache
  entry for that clinic before rerunning.
- **Different archive snapshot:** Update `ARCHIVE_ROOT` at the top of
  `bin/scrape_clinics` to target a newer Wayback timestamp, then run with
  `--refresh`.

## Extending the scraper

- Add new CSV columns by editing the final `CSV.generate` block.
- Implement additional services parsing inside `scrape_clinic_page`.
- Swap in live-site crawling by changing `ARCHIVE_ROOT` and `SOURCE_BASE`
  together (subject to robots.txt and rate limits).
