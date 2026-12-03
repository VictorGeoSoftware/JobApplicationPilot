---
name: answer-pack
description: Generate evidence-grounded answers for job application forms, or review an existing answer or career story for clarity and technical depth without a live application.
argument-hint: "<job link> + form fields, or <existing answer or career story> for offline review"
allowed-tools:
  - read
  - exec
  - edit
  - grep
---

# Answer Pack

Given a job application link and its form fields, produce a **fill sheet**: every field mapped to a ready-to-paste answer, grounded in Victor's real experience. Human reviews and submits — nothing is auto-submitted.

For requests to improve or test a draft answer or career story without applying, use **Offline review** below. No job URL is required.

## Step 1 — Build the candidate context

1. Read the canonical `server/data/profile.json`, including `projectEvidence`, and `server/data/customResponses.json` first. Find CV variants and career history in `docs/` when choosing uploads or checking detailed claims.
2. Use the source paths in `projectEvidence` to verify or expand a specific example when the role calls for it. The roots `Personal/Projects/` and `Work/` are under `/Users/victor/Documents/` on Victor's current machine; locate them if the workspace moves. Do not rescan every repository for each application.
3. Distinguish profile-confirmed experience from repository-only evidence. A repository's existence does not establish Victor's precise role, production deployment, or measurable impact. Ask for confirmation before claiming those details; never read credentials or private customer data to build candidate context.
4. Synthesize a short **working profile** in chat (5-8 bullets) before answering, so the user can correct anything wrong. If a richer profile already exists in the conversation, reuse it instead of rescanning.
5. If `docs/career-story-bank.local.md` exists, use relevant entries as leads and verify claims against the profile/history or Victor's confirmation. The bank is private working material: never attach it, copy its review notes into answers, or use unresolved details as facts. If absent, proceed from the canonical sources.

## Step 2 — Get job context

- Read `TAVILY_API_KEY` from any `.env` in the workspace (never print it) and use Tavily to research the role/company.
- LinkedIn public job pages extract well. **Ashby pages are JS SPAs — Tavily Extract fails on them**; for `jobs.ashbyhq.com/{company}/{id}` links, use the public board API instead: `curl -s -A "Mozilla/5.0" https://api.ashbyhq.com/posting-api/job-board/{company}` for metadata.
- If the user pasted the job description, prefer that over fetching.

## Step 3 — Get the form fields

- **For Ashby links (`jobs.ashbyhq.com/{company}/{jobId}`):** query the public GraphQL endpoint (`POST https://jobs.ashbyhq.com/api/non-user-graphql?op=ApiJobPosting`) with `variables: {"organizationHostedJobsPageName": "{company}", "jobPostingId": "{jobId}"}` and selection `jobPosting(organizationHostedJobsPageName: $organizationHostedJobsPageName, jobPostingId: $jobPostingId) { id title locationName applicationForm { fieldEntries { id isRequired field } } }` (note: `field` is a `JSON!` scalar — do not select subfields on `field`). It returns the complete list of form fields (`title`, `type`, `isRequired`) without authentication.
- **For Greenhouse links (`job-boards.greenhouse.io/{company}/jobs/{jobId}` or `job-boards.eu.greenhouse.io/...`):** `GET https://boards-api.greenhouse.io/v1/boards/{company}/jobs/{jobId}?questions=true` returns `questions`, `location_questions`, `compliance`, and `demographic_questions` directly as JSON.
- **For Teamtailor links (`{company}.teamtailor.com/jobs/{id}-{slug}` or `careers.{domain}/jobs/{id}-{slug}`):** `GET {jobUrl}/applications/new` returns server-rendered HTML with every `<label>`, `<input>`, and `<textarea>` in `#new_application`.
- **For Recruitee links (`{company}.recruitee.com/o/{slug}` or `careers.{domain}/o/{slug}`):** `GET https://{host}/api/offers` returns the full offer object including `options_phone`, `options_cover_letter`, `options_cv`, and `open_questions[]` (each with `body`, `kind` — e.g. `video`, `text`, `string`, `salary`, `single_choice` — `required`, and `open_question_options`).
- **For other JS-rendered / auth-walled forms:** if the form fields cannot be fetched via API, ask the user for pasted text or **screenshots** (readable as images) before generating answers.

## Step 4 — Produce the fill sheet

Output a table: **Field | Answer to paste | Notes**.

Rules:
1. **Reuse verified facts, not scripts**: reuse applicable saved facts and approved positioning. For open-ended questions, treat saved responses as evidence and voice references, not stock answers.
2. **Answer open-ended prompts with one relevant example** when the prompt calls for it: briefly establish the situation, distinguish Victor's actions from the team's, and include a decision, trade-off, collaboration, or lesson when supported. Give a concrete outcome without forcing a metric. For “Why us?”, connect a documented team responsibility or problem to something Victor has genuinely said he wants to do or learn; flag unconfirmed motivation for his review rather than inventing it. Use plain first-person language Victor can explain in a follow-up; don't manufacture flaws, opinions, or lessons. Put confirmation questions in **Notes**, not in the paste-ready text.
3. Match the form's language (usually English) and calibrate length to the field (short text ≠ essay).
4. **Flag for user decision (⚠️ REVIEW)** — propose a default but never silently decide: salary expectations, notice period, work-authorization/relocation yes-no questions, EEO/demographic fields, "are you eligible to work in X" (cross-check the eligible-country list — see `/job-hunt-eu` for the Sweden-verification rule).
5. **File uploads stay manual**: for CV fields, recommend which resume variant to upload (from the CV files found in Step 1) based on the role type.
6. If the user approves an answer to a reusable question, offer to save it to the `customResponses.json` library so the next application is faster.

## Evidence and follow-up check

Inspired by [Tom Harvey's Stack Overflow recruiter Q&A](https://stackoverflow.blog/2026/11/12/how-do-you-hire-a-human-q-and-a-with-tom-harvey-stack-overflow-technical-recruiter/): a short answer should give a recruiter a reason to ask a real question, and the same example should hold up when the conversation gets technical. Treat this as one recruiter's perspective, not a universal hiring rule.

For substantive story answers, check both levels before handoff:

1. **First read:** Does the answer make sense to a recruiter unfamiliar with the project? Can they tell what Victor did and why it mattered? Replace vague claims with a concrete decision, action, or observation; keep meaningful technical terms when they help.
2. **Technical follow-up:** Pick one question the specific claim invites, such as “Why that approach over the alternative?” or “What evidence told you it worked?” Check whether the documented evidence or Victor's confirmation supports an answer. Don't imply a test ran, a result was measured, or work reached production unless supported.
3. **If a key fact is missing:** Narrow the draft to what is known and put one focused question in **Notes**. If the gap prevents a credible answer, flag it for review instead of filling it with plausible detail. Don't grade polish as a sign of AI use, insert mistakes, or invent setbacks or lessons.

### Offline review — no job or interview required

Use a pasted answer, a previous draft, or one story from the local story bank. Read only the relevant candidate evidence from Step 1; skip job research and form fetches. Return (1) a short revised answer or story excerpt suitable for a first read, (2) one technical follow-up and either the supported answer or what is missing, and (3) at most one question for Victor. If there's no original prompt, state the assumption rather than claiming role fit. Don't update the profile, response library, or existing application documents without approval.

## Lessons from real interview feedback (apply to every generated answer)

From Benifex Senior Fullstack rejection (2026-09-02) — detailed, actionable feedback:

**Confirmed strengths** (reuse these as differentiators):
- Learning AI agents/MCPs from scratch, then building a PoC
- Documentation/system understanding via shared source of truth
- Mentoring interns (step-by-step thinking, docs, responsible AI use)
- Side projects showing fullstack breadth: backend + web + mobile + Docker + testing + deployment

**Gaps that cost the offer** (mitigate proactively in answers):
1. **Recency matters more than depth**: last hands-on Java was 2019. Never claim "Java is home turf" again — interviewers probe recency. Instead: name the year, then immediately bridge to recent Kotlin (JVM) /.NET work using `customResponses:kotlin_dotnet_to_java_transferability`.
2. **Match the FULL stack list, or address the miss head-on**: role required React AND Angular; Victor has no Angular. When the JD lists multiple similar technologies, explicitly acknowledge the one missing and show a learning plan — don't stay silent.
3. **Internal ≠ production at scale**: AVA impressed and is deployed for internal use only (confirmed 2026-12-02); say "deployed internally", never public or large-scale production, and give no usage numbers. B&M is an internal rollout to ~200 users at a start-up with the Android app on an internal testing channel only. Lead with verified shipped work when the prompt asks about delivery (e.g. the Volvo Cars app); use AVA for a relevant experimentation or learning question. If using the PCAN library, say Maven Local, not Maven Central, and don't infer adoption or production scope from distribution.
4. **Quantify outcomes when useful and verified**: the interviewer asked for measurable user or business outcomes. Use a number only when its source and scope are clear; product reach is not personal impact. Otherwise describe a specific qualitative outcome rather than inventing or forcing a number.
5. **Fit ≠ rejection**: "no concerns on suitability for Benifex in general, albeit in a different role" — keep Benifex on the radar for Android/mobile-heavy roles.

Also: stated salary range 65-75k SEK/month was accepted in process without pushback (recorded in profile.json).

## Iteration log (keep current)

- 2026-11-01: Discovered that Ashby's public GraphQL endpoint (`POST https://jobs.ashbyhq.com/api/non-user-graphql?op=ApiJobPosting`) exposes `applicationForm { fieldEntries { id isRequired field } }` without authentication when `field` is queried as a `JSON!` scalar (no subfield selection). Updated Step 3 so Ashby application links no longer require manual screenshots to discover form fields.
- 2026-09-02: Recorded Benifex interview feedback as "Lessons from real interview feedback" section. Added `kotlin_dotnet_to_java_transferability` to customResponses.json; added React/.NET/Docker to profile.json skills plus a `skillsGapsAcknowledged` field following the feedback verbatim (Java recency 2019, no Angular, AVA=PoC). Open item: build a metrics/quantified-outcomes list with Victor (gap #4).
- 2026-08-15: Skill created. Design decision: chat-based fill sheet instead of browser autofill (Tavily can't interact with or even read JS-rendered forms; human-in-the-loop preferred). Workspace scan made structure-agnostic so it works on any machine.
