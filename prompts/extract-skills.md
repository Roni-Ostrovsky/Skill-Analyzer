# Prompt: extract-skills (LLM call 1)

Used by the **Extract Skills** node (Basic LLM Chain) in `workflows/analyze.json`.

- **Model:** `models/gemini-3.5-flash-lite` (set in the `Config` node), temperature 0.1, structured output parser.
- **Batching:** all jobs (5–10, each ≤ ~6000 chars) **and** the CV go in **one call**. That is ~15k input tokens, well inside the context window, and it keeps us at 1 request per run on the free tier. Because one call names every skill, the canonical names stay consistent across jobs and between the jobs and the CV.
- **Inputs** (from the `Prepare Inputs` Code node):
  - `jobs_text`: every job as `### JOB id=<id>` + title, company and description.
  - `cv_text`: the CV after the PII scrub (emails, URLs, phone and ID numbers removed).
- **Output:** see the schema below. The model only **extracts**. Counting, shares and `in_cv` are worked out in code (`Count Skills` node), not by the LLM.

## Output schema

```json
{
  "jobs": [
    { "job_id": "string", "skills": [{ "name": "string", "category": "language|framework|tool|cloud|concept|soft", "required": true }] }
  ],
  "cv_skills": [{ "name": "string", "category": "language|framework|tool|cloud|concept|soft" }]
}
```

## Prompt

The text between the markers is the node's prompt, word for word (`{{ }}` are n8n expressions).

<!-- PROMPT:START -->
```text
You are a precise technical recruiter's assistant. Extract skills from job postings and from a candidate's CV.

TASK
1. For EVERY job below, list the skills the posting asks for. Return one entry per job, using the exact job id given after "id=".
2. From the CV, list the skills the candidate clearly has (named in a skills list, or used in a job, project or course). Do not guess skills the CV does not mention.

WHAT COUNTS AS A SKILL
- Programming/query languages, frameworks and libraries, tools, databases, cloud platforms and services, engineering concepts/practices, and soft skills.
- NOT skills: years of experience, degrees, seniority, salary, location, generic phrases ("passion for technology", "self-motivated"). Exception: "fast learner" / "quick learner" -> the soft skill "Self-learning".

CATEGORIES (use exactly one per skill)
- language: programming, query and markup languages (Python, Java, SQL, TypeScript, Bash, HTML, CSS)
- framework: frameworks and libraries (React, Spring Boot, Django, .NET, Express, pandas)
- tool: developer tools, databases, OS, message queues, CI services (Git, Docker, Kubernetes, PostgreSQL, MongoDB, Linux, Jenkins, Kafka, Jira)
- cloud: cloud platforms and their services (AWS, Azure, Google Cloud, AWS Lambda, Firebase)
- concept: practices and knowledge areas (REST APIs, Microservices, CI/CD, OOP, Data Structures, Algorithms, Unit Testing, Agile, System Design, Machine Learning)
- soft: soft skills and spoken languages (Communication, Teamwork, Problem Solving, Self-learning, English, Hebrew)

NORMALIZATION (output canonical names only, in English, even if the posting is in Hebrew)
JS -> JavaScript | TS -> TypeScript | k8s -> Kubernetes | Postgres, psql -> PostgreSQL | Mongo -> MongoDB | Node, NodeJS -> Node.js | ReactJS, React.js -> React | Vue, VueJS -> Vue.js | Angular 2+, AngularJS -> Angular | dotnet, .NET Core, ASP.NET -> .NET | C sharp -> C# | Golang -> Go | Amazon Web Services -> AWS | GCP -> Google Cloud | MS SQL, SQL Server -> SQL Server | Spring -> Spring Boot | Unix -> Linux | REST, RESTful -> REST APIs | CI, CD, CI/CD pipelines -> CI/CD | OOP, object oriented -> OOP | ML -> Machine Learning | DS&A, data structures and algorithms -> Data Structures (and Algorithms as a separate skill) | GitHub, GitLab, version control -> Git | unit tests, TDD -> Unit Testing | team player -> Teamwork | English (high level) -> English
For anything not listed, use the official product name with its official capitalization (e.g. "FastAPI", "Redis", "Terraform").

RULES
- Each skill at most once per job and once in cv_skills.
- required = true if the posting lists it as a requirement; false if it is marked as an advantage, a bonus or "nice to have".
- Do not split one skill into variants (no "Python 3" next to "Python").
- Use the same name and category for the same skill everywhere.

JOBS
{{ $json.jobs_text }}

CV
{{ $json.cv_text }}
```
<!-- PROMPT:END -->
