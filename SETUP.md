# Run your own copy of the Skill Analyzer

Everything you need to change to run the whole pipeline on your own n8n, Google account and CV, without depending on the other person's setup. Every service here is free: don't enable billing or start a trial.

## 1. Google Cloud (once, ~10 min)

One project gives you Sheets and Gmail access for n8n.

1. [console.cloud.google.com](https://console.cloud.google.com) → **New project** (any name).
2. **APIs & Services → Library** → enable **Google Sheets API**, **Google Drive API** and **Gmail API**.
3. **OAuth consent screen**: user type **External**, fill in only the required fields, and add your own Gmail address under **Test users**.
4. **Credentials → Create credentials → OAuth client ID** → type **Web application**. Under **Authorized redirect URIs**, paste the redirect URL that n8n shows in any Google credential dialog (usually `http://localhost:5678/rest/oauth2-credential/callback`).
5. Copy the **Client ID** and **Client Secret** right away. Google shows the secret only once; if you lose it, use **Add secret** on the client page.

**Gemini:** create a free API key at [aistudio.google.com](https://aistudio.google.com) → **Get API key**.

## 2. Your own Google Sheet

Create a new spreadsheet with three tabs, each with this exact header row (contract 2.3 in `WORK_SPLIT.md`):

| Tab | Row 1 |
|---|---|
| `Jobs` | `id, title, company, url, source, first_seen` |
| `Skills` | `skill, category, last_count, total_count, first_seen, last_seen, in_cv, status, notes` |
| `Plans` | `run_id, skill, why, topics, project_idea, weekly_task` |

The **Sheet ID** is the part of its URL between `/d/` and `/edit`. Use your own Sheet: the `Jobs` tab is what stops the same job being sent twice, so sharing one Sheet would make your runs skip each other's jobs.

## 3. Credentials in n8n

Credentials never travel with the workflow files: create these in your n8n (**Credentials → Add credential**). For the two Google ones, use the Client ID and Secret from step 1, then click **Sign in with Google** and tick every permission Google asks about.

| Credential type | Used by |
|---|---|
| Google Sheets OAuth2 API | `collect-jobs`, `report` |
| Gmail OAuth2 API | `report`, `main` |
| Google Gemini (PaLM) API (your AI Studio key) | `analyze` |

Open n8n at `http://localhost:5678` when signing in (not `127.0.0.1`), or the sign-in can fail with "OAuth2 callback failed".

## 4. Import the workflows

In n8n: **Create workflow → ⋯ → Import from File**, once for each file in `workflows/`: `collect-jobs.json`, `analyze.json`, `report.json`, `main.json`.

The files keep their workflow ids (`SkillAnalyzColl0`, `SkillAnalyzAnlz0`, `SkillAnalyzRprt0`, `SkillAnalyzMain0`), which is how `main` finds the other three. If you imported one earlier and it got a different id, open `main` and re-select it in the matching **Run …** node.

## 5. Values to change

Open each node listed, change the value, and save the workflow.

| Workflow | Node | What to change |
|---|---|---|
| `collect-jobs` | **Settings** | `sheet_id` → your Sheet ID |
| `collect-jobs` | **Read Seen Jobs**, **Save to Jobs Tab** | Credential → your Google Sheets credential |
| `collect-jobs` | **Settings** (optional) | `seniority` (`'junior'` or `'any'`), `max_jobs`, `max_per_company` |
| `analyze` | **Config** | `cv_path` → the path of *your* CV text file (see below) |
| `analyze` | **Gemini (extract)**, **Gemini (plan)** | Credential → your Gemini credential |
| `report` | **Settings** | `SHEET_ID` → your Sheet ID, `RECIPIENT` → your email address |
| `report` | **Read Plans**, **Read Skills**, **Append New Skills**, **Update Known Skills**, **Append Plans** | Credential → your Google Sheets credential |
| `report` | **Send Email** | Credential → your Gmail credential |
| `main` | **Send Error Email** | `To` → your email address; Credential → your Gmail credential |

**Your CV:** save it as plain text in `cv/cv.txt` (this folder is gitignored, never commit it). Remove your phone number, address and ID number first; `analyze` also scrubs them, as a safety net. Then set `cv_path`:
- n8n installed directly on Windows: the full path, e.g. `C:/Users/<you>/.../Skill-Analyzer/cv/cv.txt`.
- n8n in Docker: the container can't see your Windows folders. Mount a folder into the container (for example `-v C:/Users/<you>/n8n-files:/home/node/.n8n-files`), put `cv.txt` there and use the container path, e.g. `/home/node/.n8n-files/cv.txt`. Newer n8n versions only allow file access inside `~/.n8n-files` by default.

## 6. Test, in this order

1. **collect-jobs**: run it twice with **Execute workflow**. The second run must return different jobs, and the `Jobs` tab grows by about 10 rows each time.
2. **analyze**: run it on the sample jobs (`main` can pass `{ "source": "sample" }` to collect-jobs, which needs no network or Sheet).
3. **report**: run it alone. With no input it uses the sample analysis: you get Skills and Plans rows and an email. Change a `status` by hand and run it again: your `status` must stay.
4. **main**: **Execute workflow** from **Manual Run (demo)**, end to end.
5. For the weekly schedule, **publish (activate)** `collect-jobs`, `analyze`, `report` **and** `main`. When `main` runs from the schedule, n8n runs only the *published* version of each sub-workflow, and fails with "Workflow is not active and cannot be executed" if one isn't published. Runs you start from the editor use the latest saved versions instead. After changing a sub-workflow, publish it again so the schedule picks up the change.

## Good to know

- **Gemini model:** `analyze` uses `models/gemini-3.5-flash-lite` (its **Config** node, `gemini_model`). Don't switch back to `gemini-2.5-flash`: Google no longer offers it to new API keys (`404 ... no longer available to new users`).
- **Gemini "high demand" (503):** free-tier models are sometimes overloaded. The Gemini nodes retry 5 times; if a run still fails, run it again a few minutes later.

- **Weekly sign-in expiry:** while your Google Cloud app is in "Testing" mode, Google expires the Sheets/Gmail sign-in after 7 days. If a weekly run fails with an auth error, open the credential and click **Sign in with Google** again.
- **Pasting jobs by hand:** `collect-jobs` has a **Job Form** (see README → Job sources).
- **Workday companies** (NVIDIA, Intel …) are disabled in `config/companies.json` because Workday blocks n8n with HTTP 429.
- **Using Claude Code with n8n (optional):** enable **Settings → MCP Access** in n8n, put the token in a user environment variable `N8N_MCP_TOKEN`, and add a `.mcp.json` *outside* this repo pointing at `http://localhost:5678/mcp-server/http` with the header `Authorization: Bearer ${N8N_MCP_TOKEN}`. Never commit `.mcp.json` or the token.
