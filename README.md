# Skill Analyzer

Every Sunday morning, the Skill Analyzer reads the newest junior software-developer job postings in Israel, works out which skills the market is asking for, compares them with my CV, and emails me a short learning plan: the 2–3 skills to focus on, what to study, free resources, a project idea, and one concrete task for the week. A Google Sheet keeps the history, so I can follow trends across weeks and track my own progress.

Built with **n8n** (self-hosted), **Gemini** (free tier), **Google Sheets** and **Gmail**, by Yeeli (Track A: collection and delivery) and Roni (Track B: AI core and orchestration).

To run your own copy (Google Cloud, Sheet, credentials, CV and the values to change), see [SETUP.md](SETUP.md).

## How it works

Four n8n workflows, one JSON file each in `workflows/`. `main` runs the other three in order and passes each one's output to the next. The hand-offs follow fixed JSON contracts (`WORK_SPLIT.md` §2), so each workflow can be built and tested on its own.

```
main  (Sunday 09:00 Asia/Jerusalem, or a manual run)
 │
 ├─► collect-jobs ──► { run_id, jobs: [5–10 new postings] }
 │        no new jobs? ──► stop quietly (no analysis, no email)
 │
 ├─► analyze ───────► { skills: [counted], focus: [2–3], weekly_task, summary }
 │
 ├─► report ────────► Google Sheet updated + weekly email sent
 │
 └─ any step fails ─► error email naming the step and the error
```

### 1. collect-jobs: find new postings

- **Sources:** the public job-board APIs behind the careers pages of 32 tech employers in Israel: Greenhouse, Lever, Ashby and Comeet boards of companies such as Wiz, JFrog, Payoneer, AppsFlyer, Cato Networks and Fiverr, plus Amazon and Apple. Israeli job RSS feeds no longer exist, and the big local job boards have no free API, so this is the reliable free source. No API keys are needed.
- **Filters, all in code:**
  - located in Israel
  - a software-development title
  - no QA, test automation, SRE or DevOps roles
  - no senior / staff / lead titles
  - no more than 3 years of experience required
  - at least 200 characters of description
- **New jobs only:** every job gets an id (SHA-1 of its URL). Ids already in the Sheet's `Jobs` tab are skipped, so a job is never analyzed twice.
- **Ranking:** junior / student roles first, then the newest, with at most 2 per company. The top 10 are kept and recorded in `Jobs`.
- **Other sources:**
  - a **Job Form**, for pasting postings by hand (a backup for thin weeks)
  - a **sample** source: 10 fixed postings, no network needed, used for testing and for the demo

### 2. analyze: what the market wants vs. what I have

1. **CV:** read from a local plain-text file. Code removes emails, links, and phone and ID numbers before anything is sent to Gemini.
2. **Extract skills (Gemini call 1):** all postings and the CV go in a single call (temperature 0.1, structured JSON output). For each posting the model lists the skills it asks for, and it lists the skills the CV shows. One call keeps names consistent ("JS" and "JavaScript" become one skill) and keeps the run at one request on the free tier.
3. **Count in code:** a Code node merges aliases (k8s → Kubernetes) and counts each skill once per posting. It then computes `share = count / postings` and marks whether the skill is in the CV.
4. **Plan (Gemini call 2):** the top 15 counted skills and the CV go to Gemini (temperature 0.2). It returns 2–3 focus skills, preferring frequent skills that are missing from the CV. Each focus skill comes with concrete topics, 1–3 free resources, a project idea that builds on a project already in my CV, a weekly task and a short summary.
5. **Validate:** code checks the plan: 2–3 skills taken from the counted list, every field filled, real `http(s)` links. If the check fails, the call runs once more with the reasons. If it fails again, the run stops with an error.

### 3. report: store and deliver

- **Skills tab:** new skills are added with `status = learning`. For skills already there, only the counts and dates are updated (`total_count` accumulates across weeks). The `status` and `notes` columns are mine to edit, and the workflow never writes them.
- **Plans tab:** one row per focus skill, per week.
- **Re-run guard:** if a run's `run_id` is already in `Plans`, the Sheet isn't written again, so counts never double.
- **Email:** an HTML email built from `templates/email.html` and sent with Gmail. It contains the summary, the top 3 skills this week (with counts and whether they're in my CV), each focus skill with topics, links and a project idea, this week's task, and a button to the Sheet. All styles are inline and the layout is a single 600 px table, so it reads well in Gmail on a phone.

### 4. main: orchestration

A Schedule Trigger (Sunday 09:00) and a Manual Trigger for demos start the three sub-workflows in order. Each step has an error output that leads to a single error email. If there are no new postings this week, the run stops without an email.

## Why these tools

| Tool | Used for | Why |
|---|---|---|
| n8n (self-hosted, Docker) | All four workflows | Visual flow that's easy to demo; free; Code nodes for the parts that need real logic |
| Public job-board APIs | Job postings | Free, no keys, structured JSON; the RSS alternative is dead |
| Gemini (free tier, `gemini-3.5-flash-lite`) | Skill extraction and the learning plan | Free, structured JSON output, large context: all postings fit in one call |
| Google Sheets | Seen jobs, skill history, plans | Free, and easy to read and edit by hand (the `status` column) |
| Gmail | Weekly report and error alerts | Free; the email is the product the user actually reads |

## Design decisions

- **The LLM extracts, the code counts.** Gemini only turns free text into skill names. Counting, shares, sorting, CV matching and validation are plain code, so the numbers in the email are exact and repeatable, and a bad model answer can't make up a statistic.
- **Contracts between workflows.** Each hand-off has a fixed JSON shape, and each workflow validates its input and fails loudly when it's broken. That let the two of us build in parallel and test against sample data.
- **The Sheet is memory, not output.** `Jobs` prevents repeats, `Skills` builds a trend over weeks, and `Plans` keeps every past plan. The user's own columns (`status`, `notes`) are never overwritten.
- **Privacy.** The CV stays in a gitignored local file and is scrubbed before it reaches Gemini. No keys, tokens or personal data are in the repo: credentials live in n8n, and the Sheet ID and email address are placeholders.
- **No made-up links.** When the model isn't sure of a resource's exact URL, the prompt tells it to give a Google search link instead.

The full prompts, word for word, are in `prompts/`. Every design decision, from both tracks, is explained in `DESIGN.md`.

## Error handling and reliability

- A failing company board is logged in `stats.failed` and skipped; the run carries on with the others.
- Gemini calls retry up to 5 times, for rate limits (429) and overload (503).
- An invalid plan is retried once with the reasons, then the run fails.
- Any failed step sends an error email naming the step and the error.
- Re-runs are safe: seen jobs are skipped, and a `run_id` that's already in `Plans` isn't written twice.

## Limitations

- The company list is curated (43 companies, 32 enabled). Workday employers (NVIDIA, Intel, Cisco …) block n8n's requests, and Google, Microsoft and Meta have no usable public API, so none of these are covered.
- Real junior postings are scarce: after the filters, about 40 postings qualified on 10.12. Some weeks will have fewer than 5 new jobs, and then there's no email that week.
- Each week analyzes at most 10 postings, so a single week's counts are noisy. `total_count` in the Sheet smooths this over time. Gemini's extraction also varies slightly between runs.
- n8n runs on my own machine: it has to be on at 09:00 on Sunday. While the Google Cloud app is in "Testing" mode, the Sheets and Gmail sign-ins expire after 7 days and have to be renewed.

## Next steps

- More companies: detect a company's job-board type from its careers URL automatically, and add Workday sources from a network that isn't blocked.
- A trend chart in the Sheet (skill share week by week), and an email line on skills marked `done`.
- Publish the Google Cloud app, or use a service account for Sheets, so sign-ins don't expire.
- Let the plan take my `status` column into account (skip skills I've finished).

## Repository

| Path | What |
|---|---|
| `workflows/` | `main.json`, `collect-jobs.json`, `analyze.json`, `report.json` (import into n8n) |
| `prompts/` | The two Gemini prompts, with inputs and output schemas |
| `templates/email.html` | The weekly email template |
| `config/companies.json` | The companies and their job-board endpoints |
| `samples/` | Sample jobs (input of `analyze`) and a sample analysis (input of `report`) |
| `SETUP.md` | How to run your own copy |
| `DESIGN.md`, `WORK_SPLIT.md` | Design decisions of both tracks; the work split and contracts |

The sections below are the detailed reference for collect-jobs and report.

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
