# Job Hunt HQ

A personal job-hunt dashboard for student / junior software roles, built as a single-page [Claude](https://claude.ai) artifact.

- **Dashboard** – progress stats, a doughnut chart of applications by status, notifications (follow-ups due, new offers, interview prep), a calendar of application and follow-up dates, and an applications table with status badges and a "next step" column. Export the table to PDF.
- **Add from a screenshot** – drop or paste a screenshot of a job post or confirmation email and Claude fills in the application form (or type it in by hand).
- **Companies** – ~150 Israeli tech companies and job boards with direct links to their careers pages. Filter by area, field, size or "student roles", star favourites, mark a page as checked (it sinks to the bottom for a week).
- **New offers** – student roles found by a scheduled scan of the careers pages; one click moves an offer into your applications.
- **Documents** – CV, grade sheet, LinkedIn, GitHub, portfolio… view PDFs in the page and download them with clean file names (`<Your Name> - CV.pdf`).
- **Settings** – light / dark / auto theme and your name (used in the greeting and file names).

## How it runs

`index.html` is one self-contained page that uses the Claude artifact runtime (`window.claude.use(...)`):

| Capability | Used for |
|---|---|
| `db` | companies, applications, offers, documents, settings |
| `assets` | uploaded CV / grade sheet files |
| `downloads` | downloading documents and the PDF export |
| `sample` (with images) | reading application screenshots |

Outside a Claude artifact the page renders, but shows that it can't reach its data.

### Data model

| Collection | Fields |
|---|---|
| `companies/{id}` | `name, url, area, size, tags[], note, starred, students, lastScanned, scanStatus ("ok"\|"manual"\|"broken"), myCheck` |
| `applications/{id}` | `company, role, date, status ("applied"\|"hr"\|"tech"\|"home"\|"final"\|"offer"\|"rejected"\|"ghosted"), source, contact, notes, link, updatedAt` |
| `offers/{id}` | `company, companyId, title, location, url, summary, foundAt, status ("new"\|"seen"\|"applied"\|"dismissed")` |
| `docs/{id}` | `title, kind ("file"\|"link"), slot, url, assetId, fileName, note, updatedAt` |
| `meta/scan` | `lastRun, scanned, newCount, note` |
| `meta/settings` | `theme, name` |

## Setup

1. Create an artifact from `index.html` with the capabilities `{"db": {}, "assets": {}, "downloads": true, "sample": {"images": true}}`.
2. Load the company list: write each entry of [`data/companies.json`](data/companies.json) to `companies/<id>` (without the `id` field). Careers links may go stale – the scan flags broken ones.
3. Open **Settings** and enter your name.
4. Optional: set up the scheduled scans described in [`docs/scheduled-tasks.md`](docs/scheduled-tasks.md).

## Notes

- The company list targets Israel (Jerusalem, Gush Dan, Sharon, Haifa…). Edit `data/companies.json` or add companies in the app for other regions.
- Some careers pages load their jobs with scripts and can't be read by the scan; those are marked "Check manually".

## License

[MIT](LICENSE)
