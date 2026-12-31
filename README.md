# IDX Financial Report Scraper (Blood)

Downloads quarterly financial reports (`rdf`) and annual reports (`rda`) from the Indonesia Stock Exchange (IDX) website. A Blood rewrite of the original Python script.

## Requirements

- [Blood](https://github.com/anomalyco/blood) `0.0.28` (the toolchain used to build and test this rewrite)
- Linux x86-64 with Clang 16+ (see the Blood README for other platforms)
- On CPUs older than Intel Haswell or AMD Zen, build with `BLOOD_CPU=generic` (for example the AMD Jaguar family)

Dependencies are pinned in `package.lock`; no Python or pip is needed.

## Quick Start

```bash
# Fetch locked packages (offline works if the Blood store already has them)
blood pkg lock --offline

# Build the binary
BLOOD_CPU=generic blood build idx_scraper_blood.main -o idx-scraper --release

# Download all reports for 2026 (Q1+Q2+Q3 financial + annual)
./idx-scraper 2026 all s

# Download just Q1 2026 financial + annual reports
./idx-scraper 2026 tw1 s

# Download 2025 too — resume CSV tracks years independently
./idx-scraper 2025 all s
```

Or run directly with the Blood tool:

```bash
blood run -- 2026 all s
```

## Releases

Tagged releases (`v*`) are built by `.github/workflows/release.yml` and published on the [Releases](https://github.com/ekajaya740/idx-scraper/releases) page:

| Asset | Platform |
|---|---|
| `idx-scraper-<version>-linux-x64.tar.gz` | Linux x86-64 (glibc 2.27+) |
| `idx-scraper-<version>-linux-arm64.tar.gz` | Linux arm64 |
| `idx-scraper-<version>-macos-arm64.tar.gz` | macOS 15+ on Apple Silicon |

Each archive contains the `idx-scraper` binary, `README.md` and `LICENSE`; `SHA256SUMS.txt` lists the archive checksums.

```bash
tar -xzf idx-scraper-0.1.0-linux-x64.tar.gz
cd idx-scraper-0.1.0-linux-x64
./idx-scraper 2026 all s
```

To cut a release, bump `version` in `package.blood`, commit, then tag and push:

```bash
git tag v0.1.0
git push origin v0.1.0
```

## Usage

```
./idx-scraper <year> <periode> [emiten_type]
```

| Arg | Values | Description |
|---|---|---|
| `year` | e.g. `2026`, `2025` | Report year |
| `periode` | `tw1`, `tw2`, `tw3`, `tahunan`, `all` | `all` = tw1+tw2+tw3 (rdf) + annual (rda) |
| `emiten_type` | `s` (default), `o` | `s` = saham (stocks), `o` = obligasi (bonds) |

## Configuration

Copy `.env.example` to `.env` in the working directory and uncomment overrides:

| Variable | Default | Description |
|---|---|---|
| `PAGE_SIZE` | `100` | Results per API page |
| `DOWNLOAD_TIMEOUT` | `120` | Download timeout (seconds) |
| `DOWNLOAD_DIR` | `download` | Output directory |
| `DELAY_PAGE_MIN` / `MAX` | `1.0` / `3.0` | Jitter between API pages |
| `DELAY_COMPANY_MIN` / `MAX` | `0.5` / `2.0` | Jitter between companies |
| `DELAY_ATTACHMENT_MIN` / `MAX` | `0.2` / `0.8` | Jitter between file downloads |

`.env` and all relative paths (`DOWNLOAD_DIR`, `idx_companies.csv`) are resolved from the current working directory.

## What It Downloads

- **rdf** (quarterly financial reports): PDF/XLSX matching financial report keywords, plus ZIP (XBRL) and XLS/XLSX (spreadsheet)
- **rda** (annual reports): all attachments

Files are saved to:

```
download/
  {code}/
    {year}/
      {periode}/
        rdf/
          file.pdf
          instance.zip
        rda/
          annual-report.pdf
```

## Resume

Progress is tracked in `idx_companies.csv`:

| Column | Example |
|---|---|
| `code` | `AADI` |
| `company` | `PT Adaro Andalan Indonesia Tbk` |
| `report_type` | `rdf` or `rda` |
| `periode` | `tw1`, `tw2`, `tw3`, or empty (for rda) |
| `year` | `2026` |
| `status` | `True` / `False` |

Interrupted runs skip already-downloaded `(code, report_type, periode, year)` tuples — just re-run the same command. Different years are tracked independently. Old CSVs missing `periode`/`year` columns and the legacy `company`-as-code header are still read.

## API

```
GET https://www.idx.co.id/primary/ListedCompany/GetFinancialReport
```

Parameters: `indexFrom` (page number, 1-based), `pageSize`, `year`, `reportType` (`rdf`|`rda`), `EmitenType`, `periode`, `kodeEmiten`, `SortColumn`, `SortOrder`.

The site uses a WAF: the scraper visits the referer page first to obtain the required cookie (sharing a cookie jar across requests), sends browser-like headers, refreshes the cookie every 10 pages and on a 403 retry, and uses jittered delays between requests. The Python `cloudscraper` dependency is not needed.

## Development

```bash
blood check
BLOOD_CPU=generic blood test
blood lint
```

`main_tests.blood` covers work-list expansion, filename filtering, URL encoding, JSON decoding, resume CSV round-trips and legacy CSVs, `.env` loading, and streaming downloads through `http.Client.Stub` + `std.sys.MemFs`.

## See Also

`AGENTS.md` — full architecture, code conventions, and git rules for contributors.
