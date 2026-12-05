# How to Scrape Apna: India Job Postings with Salary in INR, Work Mode, Experience and Skills (Apna API)

> **Run it now, no code: [apna-jobs-scraper on the Apify Store](https://apify.com/bibian/apna-jobs-scraper)** &nbsp;|&nbsp; $0.0012 per job posting ($1.20 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Apna.co scraper: India jobs with salary in INR, date posted, company, city, work from home, experience and skills, as JSON, CSV or Excel, with no login. [Apna](https://apna.co/) is one of India's largest job apps, from delivery and sales to IT and banking: it listed about 88,600 jobs on 2 December 2026. The site shows its jobs as pages to browse and offers no export. This guide shows how to get the jobs as a clean dataset instead of writing a scraper: one row per job with the employer, the city and the state, the monthly pay range as numbers in rupees, the work mode, the contract, the experience and education asked, the skills, the dates and the full text. It searches by role and city, filters by salary, work mode and date, or reads any search address copied from apna.co. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: Apna scraper, Apna API, Apna.co job scraper, India job postings dataset, India salaries by role, how to scrape Apna, work from home jobs India data, part time jobs India data, jobs in Pune data, monitor new jobs in Mumbai daily.

## What you get from the Apna scraper

- **Search like on the site, or paste a page.** Type a role and a city or a state, pick work from home, work from office or field jobs, full or part time, a minimum monthly salary and a freshness window, or paste a search page copied from apna.co. With nothing typed in, the run reads the newest jobs of the whole site, as far as `maxItems` asks.
- **Pay as numbers.** `salaryMin` and `salaryMax` are the monthly range in rupees, with `salaryCurrency` `INR` and `salaryPeriod` `month`; the fixed part and the incentive come as separate columns. In the three tests below that did not filter on pay, all 10 jobs carried one. Jobs that Apna copies from an employer's own career page show none: those rows have four `null` pay fields. Nothing is estimated.
- **Work mode, contract, experience and education as fields.** `remote` and `workMode` carry the site's own label (`Work from Home`, `Work from Office`, `Field Job`), `employmentType` the contract, and `experienceLevel`, `minExperienceYears`, `education`, `englishLevel` and `vacancies` what the employer asked.
- **Skills and benefits when you want them.** With `includeDetails` on (default) the run reads one small extra record per job and adds the skills, the benefits, the "urgently hiring" label and the walk-in flag. Off, the run reads 25 jobs per request and those fields are empty.
- **Two dates.** `datePosted` is the creation date of the job, `dateUpdated` the last time the employer refreshed it; `postedWithin` filters on the second, as the site does.
- **A daily watch that charges only for what is new.** Tick `onlyNew`, set `postedWithin` and schedule the Actor: each run delivers, and bills, only the jobs no earlier run of that search delivered.
- **No contact data.** E-mail addresses, phone numbers and the names of contact persons are removed from the descriptions, the recruiter contact fields the site keeps in its records are never read, and an employer named like a private person is left out.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five jobs from a live run on 5 December 2026, 00:37 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the Apna fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`apna.co:<job number>`), the job number on the site, and `apna.co`; the same from one run to the next |
| `url`, `title` | The job's page on Apna (the link to cite) and the title as published |
| `companyName`, `confidentialCompany`, `companyUrl` | The employer, `null` with `true` when its name is withheld (a private person), and `null` (Apna has no stable company page address) |
| `locationLabel`, `city`, `region`, `postalCode`, `country` | The place as Apna prints it (`Goregaon West, Mumbai/Bombay`), the city (`Mumbai`), the state (`Maharashtra`), the PIN code when the address ends with one (`null` on most jobs), and `IN` |
| `remote` | `remote`, `hybrid`, `onsite` or `unknown`: Apna's "Work from Home" is `remote`, "Work from Office" and "Field Job" are `onsite` |
| `employmentType` | `full_time`, `part_time`, `contract`, `temporary`, `freelance`, `internship`, `apprenticeship` or `unknown`; a job labelled with both full and part time is `full_time` with `isPartTimeAllowed` set |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The monthly range in rupees as numbers, `INR` and `month`; all `null` when the job shows no pay |
| `datePosted`, `dateUpdated`, `validThrough` | Creation date (the site gives the day, so midnight UTC), last refresh and expiry date, in ISO 8601 |
| `experienceLevel`, `minExperienceYears`, `industry` | The experience label (`Freshers can apply`, `Min. 3 Years`) and the minimum years as a number, and the department (`Sales & BD`) |
| `education`, `englishLevel`, `category` | The education level (`12th Pass`, `Graduate`), the English level (`Basic English`) and the role category (`Field Sales`) |
| `skills`, `benefits` | The skills and the benefits the job lists, with `includeDetails` on; empty lists otherwise |
| `workMode`, `shift`, `isPartTimeAllowed` | The site's label (`Work from Office`, `Field Job`), `day` or `night`, and `true` when the job offers part time next to full time |
| `vacancies`, `isUrgent`, `isWalkIn` | The number of openings, the "urgently hiring" label and the walk-in flag (the last two with `includeDetails` on) |
| `salaryFixedMin`, `salaryFixedMax`, `salaryIncentive` | The fixed part of the pay and the monthly incentive that `salaryMax` includes |
| `applyUrl`, `isExternalJob` | Where to apply: the employer's own career page for a job Apna took from it (`isExternalJob` `true`), the Apna job page otherwise |
| `searchUrl`, `scrapedAt` | The pasted page the job came from, when there is one, and the extraction time |
| `description` | The job ad as plain text, contact data removed; only with `includeDescriptions` on (default) |

Five real rows from the pre-filled test run (sales executives in Mumbai):

| Title | Employer | City / state | Pay (INR / month) | Work mode | Created |
|---|---|---|---|---|---|
| Sales Executive | Bayleaf Hr Solutions Private Limited | Mumbai / Maharashtra | 15,000-17,000 | Field Job | 2026-11-30 |
| Sales Executive | ATS Share Brokers | Mumbai / Maharashtra | 15,000-25,000 | Work from Office | 2026-12-04 |
| Sales Executive | Bajaj Finance Limited | Mumbai / Maharashtra | 15,000-19,000 | Field Job | 2026-12-03 |
| Sales Executive | Xpheno | Mumbai / Maharashtra | 24,000-31,000 | Field Job | 2026-12-02 |
| Sales Executive | Fieldman Industrial Solutions LLP | Mumbai / Maharashtra | 35,000-45,000 | Work from Office | 2026-12-02 |

## Use cases

- **Benchmark pay in India.** The jobs that publish a range give a minimum and a maximum per month, so a pay report by role, city or employer is one group-by.
- **Feed a job alert or an aggregator.** A stable `id`, the creation, refresh and expiry dates, the job's page (`url`) and its application link on every row, and `onlyNew` so each scheduled run only pays for fresh jobs.
- **Find volume hiring.** `vacancies`, `isUrgent`, `isWalkIn` and `benefits` show which employers hire several people at once and what they offer.
- **Track work from home and part-time roles.** The site's own work-mode and working-time labels are carried into `remote`, `workMode`, `employmentType` and `isPartTimeAllowed`.
- **Copy a page from the site.** Open a search on apna.co (a role, a city, a company, work from home), copy the address bar into **Search URLs** and get what the page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of apna.co: `/jobs/data-entry-jobs`, `/jobs/python-developer-jobs-in-pune`, `/jobs/work-from-home-jobs`, `/jobs?search=true&text=data%20entry`. The filters written in the address (work mode, work type, posted within, salary, sort) are applied; the page number is ignored, the Actor reads every page itself. A parameter the Actor does not apply is named in the run log. A job page, a profile or another site is refused with a message. |
| `keywords` | A job title or role (`data entry`, `delivery boy`, `accountant`). Apna matches it with the role pages it has; a role it has no page for is searched as free text (up to 500 jobs, with fewer fields). Several searches at once: separate them with a comma. |
| `location` | A city or a state as Apna writes it (`Pune`, `Mumbai`, `Bengaluru`, `New Delhi`, `Maharashtra`, `Tamil Nadu`). Several places: separate them with a comma. A name the site does not know is reported and skipped, never replaced by the whole country. Empty means all of India. |
| `workMode` | `any`, `home` (work from home), `office` (work from office) or `field` (field job). |
| `employmentType` | `any`, `full_time` or `part_time`. Part time also lists the jobs that offer both. |
| `minSalary` | Keep only the jobs whose monthly pay reaches this amount, in rupees (`25000`). `0` keeps every job, including those that publish no pay. |
| `postedWithin` | `any`, `1`, `3`, `7`, `14` or `30` days. The site filters on the last refresh of a job, not on its creation. Applies to pasted URLs too. |
| `sortBy` | `newest` (most recently refreshed first, default), `relevance` or `salary` (highest first), for the searches you fill in. A pasted URL keeps its own order. |
| `maxItems` | The run stops once this many jobs are saved (default 50, at most 100,000). |
| `onlyNew` | For scheduled runs: skip jobs an earlier run of this same search already delivered, before opening them. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | Add the description as plain text, with phone numbers, e-mail addresses and named contacts removed (default on). |
| `includeDetails` | Read one small extra record per job to add skills, benefits, the urgent label and the walk-in flag (default on). Off, the run reads 25 jobs per request. |

The fields make a search of their own when you fill them in next to a pasted URL; they do not narrow it (except the work mode, the work type, the salary and the posted-within filters, which fill what the address leaves open). Leave everything empty to read the newest jobs of the whole site.

Ready-to-copy inputs. The four searches below were run on the Apify cloud on 5 December 2026 (00:37 to 00:41 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included).

A daily watch on work from home jobs, charged only for what is new (set it on a daily schedule; 200 is a safety cap). The test returned 10 jobs in 9 seconds for $0.0145 at the free-plan price. All 10 are `remote` and carry a pay, between 4,000 and 50,000 rupees a month. Their creation dates run from 31 August to 4 December, because the site filters on the last refresh and an employer can refresh an old job. A second run with the same input, started right after, returned 10 other jobs, none of the first run's: `onlyNew` kept them out.

```json
{
  "workMode": "home",
  "postedWithin": "1",
  "onlyNew": true,
  "maxItems": 200
}
```

Accountants in Pune. The test returned 10 jobs with descriptions in 12 seconds for $0.0145; all 10 carry a pay, from 8,000 to 25,000 rupees a month, and their creation dates run from 18 March 2024 to 4 December 2026:

```json
{
  "keywords": "accountant",
  "location": "Pune",
  "maxItems": 50
}
```

A wider export: the jobs refreshed in the last week in three cities, whose pay range reaches 20,000 rupees a month, without the skills (faster and lighter). The test returned 10 jobs in 9 seconds for $0.0145: 4 from Mumbai, 4 from Pune and 2 from Bengaluru. The run reads the cities in turns, one batch at a time, so a quota of 10 says little about the split of a larger export. With `includeDetails` off the skills and benefits are empty on all 10 rows:

```json
{
  "location": "Mumbai, Pune, Bengaluru",
  "postedWithin": "7",
  "minSalary": 20000,
  "includeDetails": false,
  "maxItems": 500
}
```

A search pasted from the site, sales executives in Mumbai (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json)). The test returned 10 jobs in 8 seconds for $0.0145. All 10 are in Mumbai, carry a pay from 15,000 to 45,000 rupees a month and were created between 11 September and 4 December:

```json
{
  "searchUrls": [
    "https://apna.co/jobs/sales-executive-jobs-in-mumbai"
  ],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/apna-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with a search for sales executives in Mumbai and 50 jobs; type a role and a city and the run searches that instead.
2. Add a role and a city or a state, pick a work mode, a contract or a minimum salary, or paste an Apna search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Posted within** set to the last 24 hours in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the apna-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~apna-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Accountant jobs in Pune. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: 'accountant',
    location: 'Pune',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

function describePay(job) {
    const unit = `${job.salaryCurrency}/${job.salaryPeriod}`;
    if (job.salaryMin && job.salaryMax) return `${job.salaryMin}-${job.salaryMax} ${unit}`;
    if (job.salaryMin) return `from ${job.salaryMin} ${unit}`;
    if (job.salaryMax) return `up to ${job.salaryMax} ${unit}`;
    return 'salary not stated';
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        const posted = (job.datePosted ?? '').slice(0, 10) || 'date not stated';
        const place = [job.city, job.region].filter(Boolean).join(', ') || 'place not stated';
        console.log(`${job.title} | ${job.companyName ?? 'employer withheld'} | ${place} | ${job.employmentType} | ${describePay(job)} | ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the apna-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~apna-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Job titles can hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Accountant jobs in Pune. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "accountant",
    "location": "Pune",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


def describe_pay(job):
    low, high = job.get("salaryMin"), job.get("salaryMax")
    unit = f"{job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    if low and high:
        return f"{low}-{high} {unit}"
    if low:
        return f"from {low} {unit}"
    if high:
        return f"up to {high} {unit}"
    return "salary not stated"


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    posted = (job.get("datePosted") or "")[:10] or "date not stated"
    place = ", ".join(part for part in (job.get("city"), job.get("region")) if part) or "place not stated"
    print(f"{job['title']} | {job.get('companyName') or 'employer withheld'} | {place} | {job.get('employmentType')} | {describe_pay(job)} | {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because job titles can hold characters the default code page cannot print.

## Pricing

Pay per result: **$0.0012 per job posting** ($1.20 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.00096 per posting, $0.96 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). A run that saves 100 jobs costs about $0.12 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used less than 100 MB. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (5 December 2026); the [Store page](https://apify.com/bibian/apna-jobs-scraper) is the reference.

## Limits and honest notes

- **Pay is shown on most jobs, not all.** Jobs that Apna copies from an employer's own career page (`isExternalJob` `true`) publish no pay: the four pay fields are `null`. In the Actor's own sample about one job in seven came from an employer's career page and had none. An amount typed in a title or a description stays there, as written.
- **149,999 is a ceiling.** It is the highest monthly figure the site shows: a job that pays more shows that number.
- **Two dates, and the order is the refresh order.** `datePosted` is the creation date, `dateUpdated` the last refresh, and `postedWithin` filters on the second. The daily-watch test above returned jobs created between 31 August and 4 December, and the Pune accountants between March 2024 and December 2026.
- **The same ad can come many times.** Employers post the same role again and again, and each posting has its own `id`. The second run of the daily-watch test returned six postings with the same title, employer, city and pay, from a single employer.
- **Some places have no state.** `region` is read from the address when it names a state, otherwise from a table of about 70 big cities; `Delhi-NCR` is not in it, and `region` was `null` on 5 of 10 and 6 of 10 rows of the daily-watch tests.
- **Skills and benefits need `includeDetails`.** They are in the detail record of each job, not in the list. About half of the jobs list skills (6 of 10 in the pre-filled run).
- **A role the site has no page for is read as free text.** The site then serves up to 500 jobs, with fewer fields.
- **Some employers are named like people.** The Actor leaves out an employer that looks like a private person (`companyName` `null`, `confidentialCompany` `true`), best effort, on the name alone. In the Pune accountant test, two of the ten employer lines looked like an individual or a practice named after its owner, and were not caught. Check the employer field before you publish a list.
- **Contact data is removed on a best-effort basis.** E-mail addresses, phone numbers and contact lines are taken out of the descriptions (`[removed]`); a ten-digit or longer number in a description is removed even when it is an ID. A name in a sentence with no contact word around it cannot be told from any other proper noun. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Speed.** The ten-job tests above took 7 to 12 seconds. A broad read takes far longer: the site serves 25 jobs per request and, with `includeDetails` on, one more request per job, so use the filters and `postedWithin` to read what you need.
- **Credit.** Apna is a site of its own operator. The `url` field is the link to the job on the site.
- **Polite by design.** At most three requests per second, `Retry-After` respected, only public job data, and the Actor stops at the last page the site announces.
- This is an unofficial tool, not affiliated with Apna. Check the rules that apply to your use of the data, for example India's data protection law.

## FAQ

**Do I need an account, cookies or a proxy for Apna?**
No. The Actor reads the public job feed that apna.co's own pages use, without a login. If the site ever refuses a plain request, the Actor retries through Apify's proxies by itself.

**Why is the salary empty on some rows?**
Apna does not publish a pay on the jobs it takes from employers' own career pages, and some employers leave it out. The Actor reports what the job states and nothing else.

**Why is `datePosted` older than the date I see on the site?**
`datePosted` is the creation date; employers can refresh a job, and the site orders and filters on the refresh. Use `dateUpdated` for freshness.

**Can I paste a search from the site?**
Yes: a role page, a city page, a work-from-home page or a free-text search. The filters written in the address are applied, the page number is ignored, and a parameter the Actor does not apply is named in the run log.

**How do I get only new jobs every day?**
Set `postedWithin` to `1`, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered. Keep `maxItems` above the number of jobs a day can bring.

**Can I contact the recruiter through the data?**
No. The Actor collects no recruiter name, e-mail address or phone number. Open the `applyUrl` to apply.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Shine.com Scraper: India Jobs, Salaries](https://apify.com/bibian/shine-jobs-scraper): another Indian job board, with salaries, in the same one-schema approach.
- [Naukrigulf Scraper: Gulf Jobs, Salaries](https://apify.com/bibian/naukrigulf-jobs-scraper): the Naukrigulf board across the Gulf.
- [Foundit Scraper: Singapore, Malaysia & HK Jobs](https://apify.com/bibian/foundit-jobs-scraper): the Foundit job board for Singapore, Malaysia and Hong Kong.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
