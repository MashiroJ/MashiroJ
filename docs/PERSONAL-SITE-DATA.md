# Personal site data and visitor map setup

## 1. Enable visitor-origin synchronization

1. Open the repository Settings → Secrets and variables → Actions.
2. Create a repository secret named `GOATCOUNTER_API_TOKEN`.
3. In GoatCounter, open your user menu → API and create an API key with read access to statistics.
4. Add the key as the GitHub Actions secret. Never put it in `index.html`, JSON files, or commits.
5. Open Actions → Update visitor locations → Run workflow once.
6. The scheduled workflow refreshes the public `data/visitor-locations.json` file every 12 hours.

The workflow calls GoatCounter's `GET /api/v0/stats/locations?limit=100` endpoint and publishes only country/region labels, counts, and a timestamp. The public JSON contains no API key.

## 2. Maintain personal content

Edit `data/site-content.json`:

- `timeline`: timeline chapters; each item has `period`, `title`, `description`, and `milestone`.
- `reading`: book records; recommended fields are `date`, `title`, `description`, `status`, and optional `url`.
- `recipes`: recipe records; recommended fields are `category`, `title`, `description`, `status`, and optional `url`.
- `lifeChapters`: personal chapter records; recommended fields are `date`, `title`, and `description`.

Example item:

```json
{
  "date": "2026",
  "title": "Example title",
  "description": "A short note.",
  "status": "Reading"
}
```

The site loads this file at runtime. No build step is required.

## 3. Visitor globe

The globe plots known country names using approximate country-center coordinates. All returned locations remain visible in the ranked list, including countries without a marker mapping yet.
