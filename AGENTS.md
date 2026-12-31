# Repository Guidelines

## Project Overview

IDX Financial Report Scraper — fetches quarterly financial reports (`rdf`) and annual reports (`rda`) from the Indonesia Stock Exchange public API and downloads PDF, XLSX, and ZIP (XBRL) attachments.

Blood single-package CLI with resume capability. No database.

## Architecture & Data Flow

```
CLI args (year, periode, emiten_type)
  → load_config(".env")      # pkg/config dotenv snapshot + defaults
  → provide { tls.awslc, http.Client.Host, Client.Cookies(jar), Client.Redirects }
  → fetch_all_results()      # paginate IDX API, one (periode, report_type) job at a time
  → run_cli() loop           # filter companies/attachments, stream downloads, save CSV
  → save_status()            # incremental CSV writes for resume
```

**`all` mode**: expands to `[("tw1","rdf"), ("tw2","rdf"), ("tw3","rdf"), ("","rda")]` — four sequential fetch+download jobs in one run. `tw1`/`tw2`/`tw3` also add an `rda` job with that periode label, matching the original script.

**API endpoint**: `GET https://www.idx.co.id/primary/ListedCompany/GetFinancialReport`

**Pagination**: `indexFrom` is a **1-based page number** (not a result offset). `pageSize` (default 100). Total pages computed from `ResultCount`. Cookie refreshed every 10 pages and on 403 retry.

**Resume key**: `(code, report_type, periode, year)` — a 4-tuple. `idx_companies.csv` columns: `code`, `company`, `report_type`, `periode`, `year`, `status`. CSV written incrementally after each successful company (atomic `std.sys.write_text`). `load_done()` tolerates old CSVs missing `periode`/`year` columns and the legacy `company`-as-code header.

**Anti-bot measures**:
- Browser-like headers (`User-Agent`, `Accept`, `Accept-Language`, `Referer`, `Origin`)
- WAF cookie obtained by visiting the referer page first (shared `http.CookieJar` via `http.Client.Cookies`)
- Cookie refreshed mid-run (every 10 pages, and on 403 retry)
- Jittered delays between pages, companies, and attachments (configurable via `.env`)

## Key Directories

```
.
├── main.blood           # Everything — config, API client, downloader, CLI
├── main_tests.blood     # Unit tests (MemFs / http.Client.Stub, no network)
├── package.blood        # Dependencies and capability grants
├── package.lock         # Pinned official Blood packages
├── .github/             # CI (check, lint, test, build) and tagged release workflows
├── .env.example         # Documented config overrides
├── idx_companies.csv    # Resume file (gitignored)
├── download/            # Output: {code}/{year}/{periode}/{report_type}/{filename} (gitignored)
└── README.md
```

## Development Commands

```bash
blood check
BLOOD_CPU=generic blood test
blood lint
BLOOD_CPU=generic blood build idx_scraper_blood.main -o idx-scraper --release
```

`BLOOD_CPU=generic` is required on CPUs older than Intel Haswell / AMD Zen (otherwise native binaries trap with SIGILL). For quick local runs: `blood run -- 2026 tw1 s`.

## Code Conventions & Common Patterns

### Single-file structure

Everything lives in `main.blood` with clear section separators:

```
# Constants (defaults; override via .env)
# Errors and configuration
# API response types (@derive(std.Json))
# Work planning and filtering
# URLs
# Resume CSV (pkg/csv)
# HTTP (pkg/http)
# Download
# CLI
```

### HTTP and cookies

`main` provides `tls.awslc.Sys, tls.awslc.Live, http.Client.Host`, then `http.Client.Cookies(jar)` with a random-keyed `http.CookieJar` and `http.Client.Redirects`. `refresh_cookie()` visits the referer page and swallows failures. `fetch_page()` retries once after a 403. Downloads use `Client.open` + `Client.read_body` streaming into `std.sys.Fs.write_all`, never buffering whole files.

### Jittered delays

`jitter(delay_range_min, delay_range_max, mut rng)` → `std.rand.Rng.range_f64` + `std.time.sleep`. Three delay bands:
- `DELAY_PAGE` — between API page requests
- `DELAY_COMPANY` — between processing each company
- `DELAY_ATTACHMENT` — between each file download within a company

### .env loading

`pkg/config` `load_dotenv_file(".env", true)` (missing file -> defaults). `PAGE_SIZE`, `DOWNLOAD_TIMEOUT`, `DOWNLOAD_DIR`, and the three delay min/max pairs. Paths are relative to the current working directory.

### CSV format

`idx_companies.csv`: `code, company, report_type, periode, year, status`. Uses `pkg/csv` for RFC 4180 quoting and parsing. `code` = emiten code (key), `company` = real name from API (`NamaEmiten`). Status written as `True`/`False`.

### Error handling

Individual download failures log to stderr and don't crash the run. API errors fail the current job with a message on stderr and exit code 1. A 403 on API calls triggers a cookie refresh and retry.

### Filtering logic

- `rda` (annual report): download **all** attachments
- `rdf` (quarterly financial): download if filename matches `LK_KEYWORDS` (Indonesian financial report terms) **or** ends with `.zip`, `.xls`, or `.xlsx`

## Important Files

| File | Role |
|---|---|
| `main.blood` | Entire application |
| `main_tests.blood` | Unit tests (no network) |
| `package.blood` / `package.lock` | Blood deps and caps |
| `.env.example` | Documented config template |
| `idx_companies.csv` | Runtime resume state (gitignored) |

## Runtime/Tooling Preferences

- **Language**: Blood (`0.0.28`), official packages `http`, `tls.awslc`, `csv`, `config`
- **No Python**, no pip, no build scripts

## Git Conventions

**Conventional Commits** — every commit follows `<type>: <description>`:

| Type | Use for |
|---|---|
| `feat` | New features (e.g., `all` mode, year column, ZIP support) |
| `fix` | Bug fixes (e.g., `indexFrom` pagination fix) |
| `docs` | README, AGENTS.md, docstrings, comments |
| `chore` | Config, dependencies, gitignore, .env, cleanup |
| `refactor` | Code restructuring without behavior change |

**Rules**:
- Commit files **one by one** — each commit touches one logical group
- Never mix `feat` and `chore` in the same commit
- Push to `main` after all commits are ready
- Description is lowercase, imperative mood, no period at the end

## Testing & QA

`main_tests.blood` uses `std.sys.MemFs` and `http.Client.Stub`; no network. Manual QA:
1. Build the binary and run with a limited page size (`PAGE_SIZE=2` in `.env`)
2. Verify `idx_companies.csv` has columns: `code`, `company`, `report_type`, `periode`, `year`, `status`
3. Verify `download/{code}/{year}/{periode}/{report_type}/` structure
4. Verify ZIP and XLS/XLSX files are downloaded alongside PDFs
5. Kill mid-run, re-run — confirm resume skips already-done `(code, report_type, periode, year)` tuples
6. Run a different `year` — confirm it starts fresh without blocking the previous year
