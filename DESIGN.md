# Skill Analyzer — Design Decisions

Decisions that shape how the program works, in the order the data flows through it: collecting jobs (Track A), the AI core (Track B), then storage and delivery (Track A).

## 1. Job collection (`collect-jobs`, Track A)

### Sources
- **Company job boards instead of RSS.** The Israeli job RSS feeds that older guides list have been shut down, and the big Israeli job sites (AllJobs, Drushim, JobMaster) have no free API. The reliable free source is the public JSON behind companies' own careers pages: Greenhouse, Lever, Ashby and Comeet boards, plus Amazon's and Apple's job search. None of them need an API key.
- **A curated, verified company list.** `config/companies.json` lists 43 tech employers in Israel. Every entry was checked against its live endpoint before it went in, and slugs were never guessed. Adding a company is one line.
- **Workday is disabled, not worked around.** NVIDIA, Intel, Cisco and other Workday employers answer n8n's requests with HTTP 429 (bot protection). We respect the block: the entries stay in the list with `enabled: false`, so they can be switched on from a network where a normal request succeeds.
- **Three sources, one output.** Besides the live boards (`ats`), a **Job Form** takes pasted postings (`form`), and a **sample** source returns 10 fixed real postings (`sample`). The form is a backup for thin weeks and for the demo. The sample source needs no network or Sheet, so `analyze` can be developed and tested offline. All three produce the same contract 2.1 output.
- **Sample jobs live inside the workflow.** n8n in Docker can't read files from the repo, so the `Sample Jobs` node holds a copy of `samples/jobs-sample.json`.

### Filtering (code, not the LLM)
- **Rules in code.** Location, title, department, seniority and description length are checked with regular expressions in a Code node. It's free, instant and repeatable, and no Gemini tokens are spent on postings that would be thrown away. The rules are constants at the top of the node, so they're easy to read and change.
- **Software development only.**
  - **Always excluded:** QA, testing, SRE, DevOps, support, sales and management titles. In Israel, "Automation Engineer" almost always means QA, so `automation` is excluded too.
  - **Excluded only without a developer keyword:** words like "infrastructure" or "data engineer". That keeps titles like "Software Engineer – Cloud Infrastructure".
- **Junior means junior.** Senior / staff / lead titles are dropped. Postings that ask for more than 3 years of experience are dropped too; the largest number in the posting counts. Many senior roles are simply titled "Software Engineer", so the title alone wasn't enough. Student, intern, graduate and junior titles are always kept. `seniority: 'any'` in `Settings` turns both rules off.
- **Pasted jobs skip the filters.** The user picked them on purpose.

### New jobs only
- **Dedup against the `Jobs` tab.** Each job's id is the SHA-1 of its URL. Ids already in the Sheet are skipped, and the picked jobs are appended. n8n's Remove Duplicates node was rejected: it marks every job it sees as seen, including the ones the 10-job limit then cuts, so those would never be sent.
- **One copy per role at big employers.** Amazon and Apple post the same role once per city, with different ids. For them, company + title also counts as "already seen".
- **SHA-1 in plain JavaScript.** n8n can block `require('crypto')` in Code nodes, so the hash is a small pure-JS function, checked against Node's crypto.

### Selection
- **Junior first, then newest, at most 2 per company, up to 10 jobs.** Contract 2.1 asks for 5–10. The per-company cap stops one big employer from filling the week, and it's relaxed only when there wouldn't be 5 jobs otherwise.
- **Spare picks.** Apple's lists have no full description, so it's fetched per job. A few extra jobs are picked in case a details page fails or turns out too short, or too senior, once the full text arrives.
- **An empty week is valid.** When nothing new is found, `jobs` is `[]` and `main` stops quietly.

### Resilience
- **One broken board never stops the run.** Each request retries once. A failure is listed in `stats.failed` and the run carries on with the other companies. For paged sources the report is precise: `"Apple (1 of 8 pages)"` means the other pages were still used.
- **Generous timeouts, polite pacing.** Apple's search pages sometimes take 20–30 s, so each request gets 60 s. Requests go out one at a time, 300 ms apart, because Comeet throttles per IP.

## 2. CV input (Track B)

- **Local file.** The CV is read from `cv/cv.txt`, a plain-text copy censored by hand. `cv/` is gitignored, and the path is set in one place, the `Config` node of `analyze`.
- **PII scrub as a safety net.** Before the CV goes to Gemini, code also removes emails, links, and any number with 9 or more digits (phone and ID numbers). Date ranges such as "2019 - 2023" are kept. The Gemini free tier may use prompts to improve Google's products, so nothing personal should reach it even if the manual censoring missed something.

## 3. Skill extraction (LLM call 1, Track B)

- **One call for everything.** All jobs (5–10) and the CV go to Gemini in a single request. Because one call names every skill under the same rules, the names stay consistent: "JS" in one posting and "JavaScript" in another become the same skill. It also means one request per run, which keeps us well within the free tier.
- **The LLM finds the CV's skills.** Whether the candidate has a skill comes from the skills the LLM extracts from the CV. Words in the CV text are not matched directly.
- **Model:** `gemini-3.5-flash-lite` for both LLM calls. (`gemini-2.5-flash` was the first choice, but Google no longer offers it to new API keys.) This model sometimes copies the category into a focus skill name (`"AWS (cloud)"`), so **Validate Plan** strips a trailing `(category)` before matching the name.

## 4. Counting and comparing (code, not the LLM, Track B)

- **The LLM extracts, the code counts.** Each skill counts at most once per job. `share = count / jobs_analyzed`. Skills are sorted by count, and ties are sorted alphabetically. If the LLM gives the same skill different categories in different jobs, the most common category is used.
- **Fits and gaps.** Code compares the job skills with the CV skills by name, after both are normalized the same way. A skill found in both is a fit (`in_cv: true`). A skill found only in the jobs is missing (`in_cv: false`).
- **Skipped jobs.** If the LLM leaves out a job, that job is not counted in `jobs_analyzed`, and the run logs it. This keeps the shares from being pulled down by a job that was never analyzed.

## 5. Learning plan (LLM call 2, Track B)

- **Input.** The plan call sees the top 15 skills with their counts, shares and fit/missing status. The numbers are computed in code, and the LLM is told not to change them.
- **No made-up links.** When the model is not sure of a resource's exact URL, it gives a Google search link for that resource instead.
- **Validation.** The plan must have 2–3 focus skills taken from the skill list, with every field filled in. If it doesn't, the call runs once more with the reasons it was rejected. If the second answer also fails, the run stops with an error.

## 6. Storage and delivery (`report`, Track A)

### Google Sheet
- **One spreadsheet, three tabs.** `Jobs` (what was already sent), `Skills` (the running history of each skill) and `Plans` (every weekly plan). It's free, and the user can read and edit it by hand, which a database wouldn't allow.
- **The user's columns are never written.** `status` and `notes` in `Skills` belong to the user, who tracks their own progress there. New skills are appended with `status = learning`. For known skills, an Update step writes only `last_count`, `total_count`, `last_seen` and `in_cv`. A single "Append or Update Row" step was rejected because it could blank the columns it isn't given. This was verified on the real Sheet: a hand-set `done` and a note survived the next run.
- **Counts accumulate.** `total_count` adds each week's count, so the Sheet shows a trend that one noisy week of 10 postings can't.
- **Changes are worked out in code first.** `Plan Sheet Changes` reads both tabs and decides every addition and update. The Sheets nodes after it only write, which keeps the logic in one readable place.
- **Re-run guard.** If `Plans` already has rows for this `run_id`, nothing is written again, because `total_count` would double. The email is still sent. Re-running during a demo is safe.

### Email
- **A template file.** The HTML lives in `templates/email.html` and the workflow fills it in. As with the samples, n8n in Docker can't read the repo, so the `Build Email` node holds a copy.
- **Built for Gmail on a phone.** Gmail strips `<style>` blocks, so every style is inline. The layout is a single table at most 600 px wide.
- **Safe by construction.** Every value from the analysis is HTML-escaped, and only `http(s)` links become links. A strange model answer can't break the email or insert a bad link.
- **Content order follows what the reader needs first.** Summary, the top 3 skills this week with counts and a "missing / in your CV" badge, each focus skill with topics, resources and a project idea, this week's task, and a button to the Sheet. The subject names the focus skills, so the inbox preview is already useful.
- **Sheet first, email last.** The Sheet writes run before the email. If a write fails, the run stops and the error email goes out instead of a report that claims the Sheet was updated.

### Input and config
- **Validate the contract on arrival.** `report` checks its input against contract 2.2 and fails with a clear message instead of writing half a report.
- **A manual run tests itself.** Run with no input, `report` uses the sample analysis, so it can be tested without running Gemini.
- **One place for settings.** The Sheet ID and the recipient are set once, in `Settings`. The repo holds placeholders only, so no personal data is committed.

## 7. Running and reliability

- **Schedule.** Every Sunday at 09:00 (Asia/Jerusalem), plus a manual trigger for demos.
- **No new jobs.** If `collect-jobs` returns 0 new jobs, the run stops quietly: no analysis and no email.
- **Retries.** Each Gemini call retries up to 5 times with 5 s between tries, to ride out rate limits (HTTP 429). n8n caps the wait between retries at 5 s, so the 10–20 s wait in the original plan isn't possible.
- **Errors.** If any step (`collect-jobs`, `analyze` or `report`) fails, one error email is sent naming the failed step and the error message.
- **Contracts between workflows.** Each hand-off has a fixed JSON shape (`WORK_SPLIT.md` §2), and each workflow validates what it receives. The two tracks were built in parallel against sample data. Connecting them took only small fixes: a workflow id, and the Gemini model for new API keys.
- **Fixed workflow ids.** The workflow files keep their ids (`SkillAnalyzColl0`, `SkillAnalyzAnlz0`, `SkillAnalyzRprt0`, `SkillAnalyzMain0`), so after an import `main` finds the other three without re-wiring.
- **Publish all four.** A scheduled run uses only the *published* version of each sub-workflow, while a manual run from the editor uses the latest saved one. All four are published, and a changed sub-workflow has to be published again.
- **No secrets in the repo.** API keys and Google sign-ins live in n8n credentials. The CV is gitignored, and the Sheet ID and email address are placeholders. `SETUP.md` lists what each person sets in their own n8n.
