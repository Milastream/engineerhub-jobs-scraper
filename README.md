[Engineerhub Jobs Scraper](https://apify.com/crawlpilot/engineerhub-jobs-scraper?fpr=data)

Extracts job listings from EngineerHub careers pages and stores them in the default dataset.

## Inputs

```
{
  "url": "https://engineerhub.in/career/jobs/?search=&opportunityType=Job",
  "date": "2026-01-15",
  "fromDate": "2026-01-01",
  "toDate": "2026-01-31",
  "maxJobs": 100
}
```

## Input Fields

- `url`: EngineerHub jobs listing URL.
- `date`: Optional exact date filter (`YYYY-MM-DD`). If set, it is used as both start and end date unless overridden.
- `fromDate`: Optional start date filter (`YYYY-MM-DD`).
- `toDate`: Optional end date filter (`YYYY-MM-DD`).
- `maxJobs`: Maximum number of jobs to scrape. Free users are capped at 20 jobs per run.

## Output Fields

Scraped job records are stored in the dataset.

Each dataset item includes:

- Full raw job fields returned by EngineerHub for each listing.
- Additional normalized fields: `_id`, `title`, `company`, `companyLogo`, `location`, `mode`, `type`, `salary`, `skills`, `applyLink`, `description`, `postedAt`, `isFreshers`, `crawledAt`.

## Notes

- The actor validates that `url` belongs to EngineerHub jobs pages.
- Pagination is handled automatically.
- Date input values must use `YYYY-MM-DD` format.