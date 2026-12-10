# Skill Analyzer — Design Decisions (Track B: AI Core)

Decisions that shape how the program works, in the order the data flows through it.

## 1. CV input

- **Local file.** The CV is read from `cv/cv.txt`, a plain-text copy censored by hand. `cv/` is gitignored, and the path is set in one place, the `Config` node of `analyze`.
- **PII scrub as a safety net.** Before the CV goes to Gemini, code also removes emails, links, and any number with 9 or more digits (phone and ID numbers). Date ranges such as "2019 - 2023" are kept. The Gemini free tier may use prompts to improve Google's products, so nothing personal should reach it even if the manual censoring missed something.

## 2. Skill extraction (LLM call 1)

- **One call for everything.** All jobs (5–10) and the CV go to Gemini in a single request. Because one call names every skill under the same rules, the names stay consistent: "JS" in one posting and "JavaScript" in another become the same skill. It also means one request per run, which keeps us well within the free tier.
- **The LLM finds the CV's skills.** Whether the candidate has a skill comes from the skills the LLM extracts from the CV. Words in the CV text are not matched directly.
- **Model:** `gemini-3.5-flash-lite` for both LLM calls. (`gemini-2.5-flash` was the first choice, but Google no longer offers it to new API keys.) This model sometimes copies the category into a focus skill name (`"AWS (cloud)"`), so **Validate Plan** strips a trailing `(category)` before matching the name.

## 3. Counting and comparing (code, not the LLM)

- **The LLM extracts, the code counts.** Each skill counts at most once per job. `share = count / jobs_analyzed`. Skills are sorted by count, and ties are sorted alphabetically. If the LLM gives the same skill different categories in different jobs, the most common category is used.
- **Fits and gaps.** Code compares the job skills with the CV skills by name, after both are normalized the same way. A skill found in both is a fit (`in_cv: true`). A skill found only in the jobs is missing (`in_cv: false`).
- **Skipped jobs.** If the LLM leaves out a job, that job is not counted in `jobs_analyzed`, and the run logs it. This keeps the shares from being pulled down by a job that was never analyzed.

## 4. Learning plan (LLM call 2)

- **Input.** The plan call sees the top 15 skills with their counts, shares and fit/missing status. The numbers are computed in code, and the LLM is told not to change them.
- **No made-up links.** When the model is not sure of a resource's exact URL, it gives a Google search link for that resource instead.
- **Validation.** The plan must have 2–3 focus skills taken from the skill list, with every field filled in. If it doesn't, the call runs once more with the reasons it was rejected. If the second answer also fails, the run stops with an error.

## 5. Running and reliability

- **Schedule.** Every Sunday at 09:00 (Asia/Jerusalem), plus a manual trigger for demos.
- **No new jobs.** If `collect-jobs` returns 0 new jobs, the run stops quietly: no analysis and no email.
- **Retries.** Each Gemini call retries up to 5 times with 5 s between tries, to ride out rate limits (HTTP 429). n8n caps the wait between retries at 5 s, so the 10–20 s wait in the original plan isn't possible.
- **Errors.** If any step (`collect-jobs`, `analyze` or `report`) fails, one error email is sent naming the failed step and the error message.
