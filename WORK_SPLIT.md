# AI Quest 1 — The Skill Analyzer: Work Split

> Place-IL AI Playground · Submission window closes end of **10.12**
> Stack: **n8n** (self-hosted) · **Gemini API** (free tier) · **Google Sheets** · **Gmail** · Claude Code for building

Fill in the owners below, then treat this file as the source of truth. If you change a contract (section 2), update this file in the same commit and tell your partner.

| Track | Owner |
|---|---|
| **Track A: Collection & Delivery** (jobs in, data stored, email out) | _______ |
| **Track B: AI Core** (CV, prompts, analysis, orchestration) | _______ |
| **Shared: Integration & Submission** | both |

---

## 1. Architecture

Four n8n workflows, one JSON file each, so each person owns separate files and git merges stay clean.

```
main.json  (owner: Track B)
  Schedule Trigger (weekly) ─┐
  Manual Trigger (demo)   ───┴─► Execute Workflow: collect-jobs
                                   ─► Execute Workflow: analyze
                                   ─► Execute Workflow: report
                                   └─ on error ─► Error branch → email

collect-jobs.json  (owner: Track A)   → returns { jobs: [...] }
analyze.json       (owner: Track B)   → returns { skills, focus, weekly_task, ... }
report.json        (owner: Track A)   → writes to Sheets + sends Gmail
```

Each sub-workflow starts with the **"When Executed by Another Workflow"** trigger, so it can be called from `main.json` and also tested alone with pinned data.

---

## 2. Contracts (agree on these first and don't change them silently)

### 2.1 `collect-jobs` → `analyze`

```json
{
  "run_id": "2026-12-09T09:00:00Z",
  "jobs": [
    {
      "id": "sha1-of-url-or-text",
      "title": "Junior Backend Developer",
      "company": "Acme",
      "url": "https://...",
      "source": "ats | form | sample",
      "description": "plain text, HTML stripped, max ~6000 chars"
    }
  ],
  "stats": { "fetched": 1332, "matched": 24, "new_jobs": 10, "failed": [] }
}
```

Rules: 5–10 jobs per run · no duplicates (by `id`) · `description` never empty · plain text only · `jobs` may be `[]` when nothing new was found (main's guard handles it) · `stats` is for logging only, don't depend on its shape.
`source: "ats"` replaced `"rss"`: Israeli job RSS feeds are dead, so jobs come from companies' public job-board APIs (see README → Job sources).

**Input** (what `main.json` passes; everything optional): `{ "run_id": "...", "source": "ats" | "sample" | "form" }`. Default `ats` = live jobs. `sample` = the 10 fixed jobs from `samples/jobs-sample.json` (offline, no Sheets, same every run; use it while developing `analyze`). `form` also takes `postings` (pasted text, postings separated by `---`), `company` and `url`.

### 2.2 `analyze` → `report`

```json
{
  "run_id": "2026-12-09T09:00:00Z",
  "jobs_analyzed": 8,
  "skills": [
    { "name": "Docker", "category": "tool", "count": 6, "share": 0.75, "in_cv": false }
  ],
  "focus": [
    {
      "skill": "Docker",
      "why": "Appears in 6/8 postings and is missing from the CV",
      "topics": ["Images vs containers", "Dockerfile", "docker compose"],
      "resources": [{ "title": "...", "url": "..." }],
      "project_idea": "Containerize an existing project with a compose file"
    }
  ],
  "weekly_task": "Write a Dockerfile for <project> and push it",
  "summary": "One-paragraph overview for the email intro"
}
```

Rules: `skills` sorted by `count` desc · `category` ∈ `language | framework | tool | cloud | concept | soft` · `focus` has exactly 2–3 items · names normalized ("JS" → "JavaScript", "k8s" → "Kubernetes").

### 2.3 Google Sheet layout (one spreadsheet, three tabs)

| Tab | Columns | Written by |
|---|---|---|
| `Jobs` | `id`, `title`, `company`, `url`, `source`, `first_seen` | Track A (collect-jobs, for dedup) |
| `Skills` | `skill`, `category`, `last_count`, `total_count`, `first_seen`, `last_seen`, `in_cv`, `status` (`learning` / `in progress` / `done`), `notes` | Track A (report) |
| `Plans` | `run_id`, `skill`, `why`, `topics`, `project_idea`, `weekly_task` | Track A (report) |

`status` is set by the user by hand. Upserts must **never overwrite** it.

---

## 3. Track A: Collection & Delivery

**Owns:** `workflows/collect-jobs.json`, `workflows/report.json`, `templates/email.html`, the Sheet structure.

### A1. Job collection (`collect-jobs.json`)
- [x] **Automatic source:** public careers-page APIs of 32 enabled companies in `config/companies.json`: Israeli startups (Greenhouse, Lever, Ashby, Comeet) plus Amazon and Apple. Workday employers (NVIDIA, Intel …) are listed but disabled, because Workday blocks our n8n with 429. Filtered to SDE roles in Israel (no QA / SRE / DevOps). Replaces RSS: no working Israeli job RSS feeds exist, and AllJobs/Drushim have no free API. Details in README → Job sources.
- [x] **Manual source:** `Job Form` (n8n Form Trigger): textarea for pasting 1–10 job postings split on `---`, optional Company and URL fields. Pasted jobs skip the SDE filters, are always returned, and only new ones go to the `Jobs` tab. Backup for thin weeks, and good for the demo.
- [x] **Sample source:** `Sample Jobs` node with the 10 postings from `samples/jobs-sample.json` (embedded, because n8n in Docker can't read repo files). Run with `{ "source": "sample" }`: offline, no Sheets, same output every run.
- [x] **Normalize:** Code node that strips HTML, trims whitespace, cuts the description at ~6000 chars, builds `id` (SHA-1 of URL, or of title+company if there's no URL).
- [x] **Filter:** drop items with an empty or very short description (< 200 chars).
- [x] **Dedup:** lookup against the `Jobs` tab, then append the picked jobs to `Jobs`. (Not the Remove Duplicates node: it marks every item it sees as "seen", including the ones the 10-job limit then throws away, so those would never be sent.)
- [x] **Limit** to 10 jobs; aggregate into one item shaped like contract 2.1.
- [x] Wire the Form and Sample branches in: `Settings` picks the source, `Which Source?` routes it; form jobs join at `Candidate Jobs`, sample jobs go straight to `Build Output`.
- [x] Verified with the real Google Sheet (10.12): run 2 read run 1's rows from `Jobs` and returned 10 new jobs, 0 repeats.

**Done when:** running it alone outputs valid JSON per 2.1, and running it twice in a row doesn't return the same jobs again.

### A2. Storage + delivery (`report.json`)
- [x] Input: contract 2.2, validated in `Settings`. A manual run uses Track B's `samples/analyze-output.json` (built into the node).
- [x] **Skills upsert:** new skills appended, known skills updated (matched on `skill`, count columns only) instead of one "Append or Update Row", so `status`/`notes` can never be blanked. Re-run guard on `run_id` via the `Plans` tab. Update `last_count`, `total_count += count`, `last_seen`, `in_cv`. Set `status = learning` **only for new rows**, never overwrite an existing status.
- [x] **Plans append:** one row per `focus` item.
- [x] **Email:** build HTML from `templates/email.html`:
  - Subject: `Skill Analyzer — week of <date>: <skill1>, <skill2>, <skill3>`
  - Sections: intro (`summary`) · **Top 3 hot skills this week** (with counts) · focus skills with topics + resources + project idea · **this week's task** · link to the Sheet.
  - Must look fine on mobile and in Gmail dark mode (inline CSS, simple table layout).
- [x] Gmail node, `Send`, email type HTML, recipient read from a single config value (not hardcoded in several places).
- [x] Verified on the real Sheet + Gmail (10.12): run 1 added 18 skills + 3 plans and sent the email; after setting Docker to `done` by hand, run 2 updated the counts (Docker 6 → 12), kept `status`/`notes`, and sent the email again.

**Done when:** feeding the sample analysis output creates or updates the right rows without touching `status`, and a well-formatted email arrives.

---

## 4. Track B: AI Core + Orchestration

**Owns:** `workflows/analyze.json`, `workflows/main.json`, `prompts/*.md`, `samples/analyze-output.json`, `cv/` handling.

### B1. CV input
- [ ] Decide how the CV gets in (pick one and document it):
  - **Option 1 (portable):** CV as plain text in a Google Doc → Google Docs "Get" node.
  - **Option 2 (local):** `cv/cv.txt` read with the "Read/Write Files from Disk" node (path set in one config node). `cv/` is gitignored.
- [ ] Strip contact details (phone, address, ID) before the text reaches the LLM, since the free tier may use data to improve Google's products.

### B2. Skill extraction (LLM call 1)
- [ ] `prompts/extract-skills.md`: for each job, return `{ job_id, skills: [{ name, category, required: true|false }] }`.
- [ ] Include a short **normalization list** in the prompt (JS→JavaScript, k8s→Kubernetes, Postgres→PostgreSQL…) and an instruction to output canonical names only.
- [ ] Use Gemini with **structured output** (Basic LLM Chain + Gemini chat model + Structured Output Parser, or JSON mode with a schema). Low temperature (0–0.2).
- [ ] Batch: one call per job, or all jobs in one call if they fit. Document the choice and why.

### B3. Counting in code (not by the LLM)
- [ ] Code node: merge all extracted skills → `count` per skill (count each job once) → `share = count / jobs_analyzed` → sort desc.
- [ ] Mark `in_cv` with a case-insensitive match against the CV text plus an alias list. Optionally let LLM call 2 correct edge cases.
- [ ] This split (LLM extracts, code counts) is a key architecture point for the README.

### B4. Gap analysis + plan (LLM call 2)
- [ ] `prompts/gap-analysis.md`: input = top ~15 skills with counts + CV text → output = `focus` (2–3 items), `weekly_task`, `summary`, per contract 2.2.
- [ ] Prompt rules: prefer high-`share` skills missing from the CV · topics must be concrete and learnable in 1–2 weeks · project idea should build on the candidate's existing projects · resources should be official docs or well-known free courses (no made-up URLs; if unsure, give a search query instead of a link).
- [ ] Validate the output (Code node): exactly 2–3 focus items, all required fields present. On failure, retry once, then fail loudly.

### B5. Orchestration + reliability (`main.json`)
- [ ] Schedule Trigger (weekly, e.g. Sunday 09:00 Asia/Jerusalem) + Manual Trigger for the demo.
- [ ] Execute Workflow nodes: collect-jobs → analyze → report.
- [ ] **Retry on fail** for Gemini nodes (3 tries, wait 10–20 s) to handle 429 rate limits.
- [ ] **Error workflow** (or error branch): on any failure, send a short email with the failed node and error message.
- [ ] Guard: if `collect-jobs` returns 0 new jobs, skip the analysis and send a short "no new postings this week" email (or nothing, but document the choice).

**Done when:** running `analyze.json` on `samples/jobs-sample.json` gives valid 2.2 output 3 runs in a row, and `main.json` runs end to end.

---

## 5. Shared: Integration & Submission

### S1. Day-1 kickoff (together, ~30 min)
- [ ] Confirm with Liraz whether joint submissions are allowed (if not, each person submits separately with their own CV, run and video).
- [ ] Agree on the contracts above, fill in owners.
- [x] Collect **8–10 real job postings** into `samples/jobs-sample.json` (format per 2.1, `source: "sample"`). Done: 10 SDE postings from 10 companies, taken from the live sources on 9.12.
- [ ] Track B writes a **hand-made** `samples/analyze-output.json` (format per 2.2) right away, so Track A isn't blocked waiting for the AI core.

### S2. Integration (end of day 2)
- [ ] Import all four workflows into one n8n instance, re-select credentials and Sheet IDs (they don't carry over between machines).
- [ ] Run end to end on samples, then on live sources.
- [ ] Fix contract mismatches **in the producer**, not with patches in the consumer.

### S3. Submission package (day 3)
| Item | Owner |
|---|---|
| Export final workflow JSONs into `workflows/` (n8n → ⋯ → Download) | _______ |
| Clear screenshot(s) of `main.json` + each sub-workflow → `screenshots/` | _______ |
| README / workflow explanation: what each stage does, which tools and **why**, the LLM-extracts / code-counts design, prompt design, error handling, limitations and next steps | _______ |
| Copies of final prompts in `prompts/` | Track B |
| Demo video (2–3 min): trigger → AI output → Sheet updating → email arriving | _______ |
| Fill the submission form | _______ |

Demo script (≈2:30):
1. 0:00 Problem in one sentence + architecture screenshot.
2. 0:20 Run `main.json` manually; show `collect-jobs` output.
3. 0:50 Show extraction output and the counted skills table.
4. 1:20 Show the focus plan JSON.
5. 1:40 Switch to the Sheet: rows updated, status column kept.
6. 2:00 Open the email in Gmail.
7. 2:20 One line on the schedule + error handling.

---

## 6. Repo conventions

```
WORK_SPLIT.md        ← this file
README.md            ← final submission write-up
workflows/           ← main.json, collect-jobs.json, analyze.json, report.json
prompts/             ← extract-skills.md, gap-analysis.md
samples/             ← jobs-sample.json, analyze-output.json
templates/           ← email.html
screenshots/
.mcp.json.example    ← template without keys
.gitignore           ← .mcp.json, .env, cv/, *.local.json
```

- Each person edits **only their own workflow files**. Shared files (`README.md`, this file): small commits, pull before editing.
- Branches: `track-a/...`, `track-b/...` → PR or quick merge into `main` once the "Done when" check passes.
- Re-export the workflow JSON after every meaningful change and commit it (n8n doesn't save to git by itself).
- Never commit API keys, CVs or `.mcp.json`.

---

## 7. Timeline

| When | Track A | Track B | Together |
|---|---|---|---|
| **8.12 (today)** | Setup | Setup | Kickoff (S1), samples |
| **9.12 morning** | A1 collect-jobs | B1–B3 CV, extraction, counting | Quick sync at lunch |
| **9.12 afternoon** | A2 report + email | B4 gap analysis, B5 main | Integration (S2) in the evening |
| **10.12** | Bug fixes, screenshots | Bug fixes, prompt polish | Video, README, **submit with hours to spare** |
