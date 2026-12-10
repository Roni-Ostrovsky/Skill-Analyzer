# Skill Analyzer

To run your own copy (Google Cloud, Sheet, credentials, CV and the values to change), see [SETUP.md](SETUP.md).

## Job sources (`workflows/collect-jobs.json`)

`collect-jobs` gets its jobs from one of three sources. `Settings` picks the source and the `Which Source?` switch routes the run:

| `source` | Started by | What it does |
|---|---|---|
| `ats` (default) | `main.json`, or **Manual Trigger** | Live job boards of 32 companies (below). New jobs are written to the `Jobs` tab. |
| `form` | the **Job Form**, or `main.json` passing `{ "source": "form", "postings": "...", "company": "...", "url": "..." }` | Job postings you paste by hand. Backup for weeks with few new jobs, and for the demo. |
| `sample` | `main.json` passing `{ "source": "sample" }`, or `DEFAULT_SOURCE = 'sample'` in `Settings` | The 10 fixed postings in `samples/jobs-sample.json`. No network, no Google Sheets, same output every run. For offline runs and for testing `analyze`. |

**Job Form (manual source):** open the `Job Form` node and click *Execute step* to get a form in the browser. For the permanent form URL, publish (activate) the workflow and use the node's Production URL.
- Paste 1–10 postings, with a line of three dashes (`---`) between them.
- The first line of each posting is its title.
- Optional lines `Company: ...` and `URL: ...` can go anywhere in a posting (Hebrew `חברה:` / `קישור:` work too). The form's Company field fills in for postings that have no `Company:` line.
- Each posting needs at least 200 characters. Pasted jobs skip the SDE/Israel filters: you chose them yourself.
- Pasted jobs are always returned, even if they were seen before; only new ones are added to the `Jobs` tab.
- The form only runs `collect-jobs`. For a full analysis from pasted jobs, call it from `main.json` with `source: "form"`.

**Sample source:** `samples/jobs-sample.json` holds 10 real SDE postings in contract 2.1 format, one per company (Amazon, Wiz, Payoneer, Via, AppsFlyer, JFrog …), taken from the live sources on 9.12.2026. The `Sample Jobs` node holds a copy, because n8n in Docker can't read files from this repo. If you edit the JSON file, paste the new jobs into that node too (or rebuild the workflow).

### Automatic source (`ats`)

**Why not RSS:** the Israeli job RSS feeds listed in older guides have been shut down, and the big Israeli boards (AllJobs, Drushim, JobMaster) offer only email alerts. Their only "APIs" are paid third-party scrapers.

**What we use instead:** the public JSON endpoints behind companies' own careers pages. None of them need an API key.

| Source | Companies | Endpoint |
|---|---|---|
| Greenhouse | Wiz, Payoneer, JFrog, Cato Networks, AppsFlyer … | `boards-api.greenhouse.io/v1/boards/{slug}/jobs?content=true` |
| Lever | WalkMe, Cloudinary | `api.lever.co/v0/postings/{slug}?mode=json` |
| Ashby | HoneyBook, Nexxen, Moon Active, Redis | `api.ashbyhq.com/posting-api/job-board/{slug}` |
| Comeet | Fiverr, Cyera | `comeet.co/careers-api/2.0/company/{uid}/positions?token={token}&details=true` (uid and token are on the company's public Comeet page) |
| Workday (**disabled**) | NVIDIA, Intel, Cisco, Applied Materials, KLA, Salesforce, PayPal, CrowdStrike, Motorola Solutions, HP, Marvell | `POST {host}/wday/cxs/{tenant}/{site}/jobs`, filtered by the site's Israel location ids. See "Workday" below |
| Amazon | Amazon (incl. AWS / Annapurna Labs) | `amazon.jobs/en/search.json?loc_query=Israel&country=ISR` |
| Apple | Apple | `jobs.apple.com/en-il/search?location=israel-ISR`. The page embeds its results as JSON; full text comes from each job's details page |

`config/companies.json` holds the full list: 43 companies, 32 of them enabled. Every entry was checked against its endpoint. The same list lives in the workflow's `Companies` node.

**Pipeline:**
1. `Settings` → `Which Source?` → `Companies` (one request per company page).
2. `Fetch Job Lists` (60 s timeout per page). A failing source is logged in `stats.failed` and skipped: `"Apple"` means every page failed, `"Apple (1 of 8 pages)"` means the other pages were still used.
3. `Normalize & Filter` → `Candidate Jobs` (pasted jobs from `Parse Form` join here) → `Read Seen Jobs` (Jobs tab) → `Select New Jobs`.
4. `Fetch Details`, for the full text of Apple (and Workday) jobs.
5. `Add Details` → `New to Jobs Tab?` → `Save to Jobs Tab` → `Build Output` (contract 2.1).

**Filter rules** (constants at the top of the `Normalize & Filter` node):
- **Location** must be in Israel (Tel Aviv, Herzliya, Haifa, Petah Tikva, Yokneam …, or country IL/ISR).
- **Title** must name a development role (software engineer/developer, SDE, backend, frontend, full stack, mobile, embedded …).
- **Always excluded:** QA / test / automation / SDET / verification / validation, SRE / DevOps / production engineering, support, sales, consultants, management and team leads, design, analysts, hardware. In Israel "Automation Engineer" almost always means QA, so it's excluded too.
- **Excluded only if the title has no clear developer keyword:** infra, ops, data engineer, security engineer. This keeps titles like "Software Engineer – Cloud Infrastructure".
- **Seniority:** with `seniority: 'junior'` (in `Settings`), senior / staff / principal / lead titles are dropped. Junior / student / intern / graduate-year titles, plus Amazon's intern and university flags, rank first.
- **Experience:** with `seniority: 'junior'`, postings that ask for more than 3 years of experience are dropped ("5+ years of experience", "4-6 years developing ..."; the largest number in the posting counts). Titles marked student, intern, graduate or junior are kept. On 10.12 this removed 32 of 71 otherwise matching postings, all asking for 4-8 years.
- The description must have at least 200 characters of plain text.

**Selection:**
- Jobs whose `id` is already in the `Jobs` tab are skipped.
- Amazon, Apple and Workday post one copy of a role per city, so for them company + title also counts as "already seen".
- The rest are sorted junior-first, then newest, with at most 2 per company.
- The top 10 are sent and written to the `Jobs` tab.

#### Workday (disabled)
NVIDIA, Intel, Cisco and the other Workday companies are in `config/companies.json` with `"enabled": false`. Their career sites answer our n8n's requests with `429` (Cloudflare bot protection). We respect that block instead of working around it. The adapter code is still in the workflow. If a normal request from your n8n succeeds (for example on another network), set `enabled` to `true` for that company.

**Adding a Workday company:**
1. Open its `*.myworkdayjobs.com/<site>` careers page. The host, tenant and site are in the URL.
2. POST `{"appliedFacets":{},"limit":1,"offset":0,"searchText":""}` to `/wday/cxs/<tenant>/<site>/jobs`.
3. In the response's `facets`, find the value whose descriptor is "Israel" (or the Israeli cities). Copy its facet parameter and id into `facets`.

**Limitations:**
- NVIDIA, Intel and the other Workday employers are disabled (see above).
- Google, Microsoft and Meta are not included. Google has no public API (only HTML pages), Microsoft's careers API refused our requests ("Please try again later"), and Meta uses a private GraphQL API.
- Companies on other custom career sites (Check Point, Wix, monday.com, Mobileye …) are not covered.
- Junior-labelled postings are rare outside Amazon and Apple.

## Report (`workflows/report.json`)

Takes the analysis from `analyze` (contract 2.2), updates the Google Sheet and emails the weekly plan.

**Steps:**
1. `Settings`: Sheet ID, recipient and time zone, each in one place. It checks the input against contract 2.2 and stops with a clear error if the input is broken. A manual run with no input uses the sample analysis built into the node.
2. `Read Plans` + `Read Skills` → `Plan Sheet Changes` works out every change in code:
   - **New skill:** appended to `Skills` with `first_seen`, and `status = learning`.
   - **Known skill:** `Update Known Skills` (matched on `skill`) writes only `last_count`, `total_count` (old + this week), `last_seen` and `in_cv`. **`status` and `notes` are never written**, so your own progress notes survive every run.
   - **Plans:** one row per focus skill (`topics` joined with `; `).
   - **Re-run guard:** if `Plans` already has rows for this `run_id`, nothing is written again (otherwise `total_count` would double). The email is still sent.
3. `Build Email` fills `templates/email.html`: summary, top 3 hot skills with counts and a CV badge, each focus skill with topics, resources and a project idea, this week's task, and a button to the Sheet. All styles are inline and the layout is a single 600 px table, so it works in Gmail on mobile. Every value is HTML-escaped, and only `http(s)` links are kept.
4. `Send Email` (Gmail), then `Report Summary` returns what was added, updated and sent.

**Setup:** the `Skills` and `Plans` tabs need their header rows (WORK_SPLIT 2.3). Put the Sheet ID and the recipient in `Settings`, the Google Sheets credential on the four Sheets nodes, and a Gmail OAuth2 credential on `Send Email`.

The workflow holds a copy of `templates/email.html` (n8n in Docker can't read repo files). After editing the template, paste it into `Build Email` too.

Workflow ids: `collect-jobs` = `SkillAnalyzColl0`, `report` = `SkillAnalyzRprt0`, the ids `main.json` calls. Importing the JSON files keeps them. If a workflow was imported earlier with another id, re-select it in main's Execute Workflow node.
