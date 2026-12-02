---
name: job-hunt-crypto-eu
description: Find Sweden-accessible senior software jobs in crypto, blockchain, stablecoin payments, custody, wallets and compliance. Use for a focused Web3 job hunt across established employers and smaller companies with real products. Verifies live jobs, Swedish employment eligibility and employer risk separately. Does not submit applications.
argument-hint: "[focus, e.g. \"stablecoin payments and wallet SDKs; Sweden-remote first\"]"
allowed-tools:
  - read
  - exec
  - edit
  - grep
---

# Job Hunt Crypto EU

Find engineering roles Victor can take while living in Uddevalla, Sweden, without giving up seniority or taking on more risk than intended. Include companies of any size. Prefer established businesses and smaller teams with paying customers and a role tied to a real product. Do not equate company size, institutional investment or a hot sector with a secure job.

Example: `/job-hunt-crypto-eu Focus on stablecoin payments and wallet SDKs; Sweden-remote first, Gothenburg hybrid also OK.`

## 1. Reuse the general hunt rules

- From this skill directory, read `../../../.devin/skills/job-hunt-eu/SKILL.md`. Reuse its candidate evidence, Tavily/ATS access, exact-requisition verification, Sweden eligibility, freshness, and deduplication rules. Read the general skill as a reference, **not** as a request to run a second, general hunt. The crypto scope and output paths below replace its default role focus and shortlist destination.
- At the repository root, read `server/data/profile.json`, `docs/job-hunt-seen.md`, and the relevant sections of `docs/job-shortlist.md` and `docs/job-shortlist-crypto.md` (if present). The [sector outlook](../../../docs/career-sector-outlook-2026-11-25.md) is background, not proof of current market or vacancy status.
- Never print Tavily credentials or include profile contact details or private career notes in search queries. Do not apply, log in on Victor's behalf, contact employers, change application status, commit, or push. Creating or editing this skill does not authorize running it.

## 2. Search by product and transferable role

Default to **senior/staff/lead individual-contributor engineering**. Search explicit Sweden-remote first. Include Gothenburg-area hybrid separately and label the actual office cadence. Stockholm hybrid is not workable from Uddevalla by default; keep it separate or exclude it unless the user opts in. Treat a contracting option as distinct from Swedish employment.

| Priority | Products | Role keywords |
| --- | --- | --- |
| 1 | Stablecoin payments, merchant checkout, cross-border settlement, ledgers and reconciliation | Senior backend, payments platform, integrations, Kotlin/JVM, C#/.NET, Node.js/TypeScript |
| 2 | Institutional custody, wallet SDKs, transaction monitoring and compliance | Senior Android/Kotlin, mobile platform, SDK, developer platform, identity, transaction APIs, Travel Rule |
| 3 | Established exchange products, consumer wallets and blockchain developer tools | Product engineer, Android/Compose, TypeScript, SDK and API integrations |

Use queries such as `"stablecoin" "reconciliation" "senior backend" Europe`, `"wallet SDK" Kotlin "remote"`, and `"Travel Rule" "backend engineer" EMEA`. Search payment networks, banks and infrastructure vendors alongside crypto-native employers. Poll official boards for leads such as Bitrefill, Kraken/Payward, Notabene, Mastercard/BVNK, Tether, Consensys, Fireblocks, Ledger, and Stripe/Bridge. This is a starting list, not a claim that they hire in Sweden. Use aggregators for discovery only. Deprioritize protocol-first Rust/cryptography roles and token-incentive-dependent products unless the user requests them. A non-crypto team at a crypto employer may be an industry bridge; label it as such instead of presenting it as payments or blockchain work.

## 3. Verify the posting, then assess the employer separately

1. **Live requisition:** Record exact title, employer, ATS ID, canonical link, first publication date/deadline when available, and verification date. Confirm the employer's visible job and application state without submitting. A cached ad or an HTTP 200 after redirect does not establish that it is open.
2. **Sweden eligibility:** Use exact ATS country lists, job copy and application questions, including Greenhouse `?questions=true` when available. Rate **confirmed** only when Sweden is explicitly in scope for the exact requisition; use **global, not Sweden-specific** for an explicit worldwide policy and **unconfirmed** for Europe/EMEA or conflicting signals. If a form narrows “Europe” to a list without Sweden, hold the role out of the application shortlist unless the employer confirms an exception. Confirm employer-of-record availability in Sweden separately from geo eligibility. Report office cadence, language, employment type and time-zone constraints when stated.
3. **Candidate fit:** Separate must-haves from preferences. Native Android/Kotlin is not shipped React Native; recent Kotlin/.NET is not recent Spring Boot; Solidity familiarity is not production protocol or custody experience; AVA is a proof of concept, not shipped AI. Look for day-to-day engineering ownership, and say whether the role is a strong fit, a stretch, or blocked. Cite one verified example for a top role, without copying private notes.
4. **Employer evidence:** Look for a live product, named customers or integrations, revenue/runway evidence if disclosed, and dependence on trading volume, token incentives or one major customer. Distinguish company claims from independent evidence. For relevant regulated activities, verify the **legal entity and scope** against ESMA's MiCA register, the applicable national regulator (including Finansinspektionen where relevant), or another appropriate official register. Do not infer the brand is licensed, that a role requires licensing, or that a missing public record proves noncompliance. Record Swedish payroll/EOR versus B2B, fiat base pay versus token/equity upside, and on-call if disclosed. Use **verified**, **company-reported**, or **unknown** per material claim; don't infer stability if evidence is missing. Use official job links; do not connect wallets, download interview software, run recruiter-provided code, or pay to apply.

## 4. Report and maintain history

- Return **Apply now**, **Ask first**, and **Watchlist**. Apply now is for open roles with Sweden confirmed, a workable location policy and no unresolved hard skill gap. Ask first is for credible opportunities pending a country, fit or employment answer. Watchlist is for employers or role families, not a disguised list of stale or excluded postings. Do not fill categories artificially; say when none qualify.
- Use columns **Role (official link) | Employer | Sweden/work setup | Fit | Employer evidence or biggest unknown**. For the strongest roles, add one verified talking point and one question about actual work or employment. Call out material closures/exclusions and any search method that improved results.
- Create or update `docs/job-shortlist-crypto.md` after a run. Keep dated findings with the newest run first and prior history intact. Check **both shortlists and `docs/job-hunt-seen.md`** before adding roles. Dedupe by requisition ID/canonical URL, then employer + substantially identical title and scope. If an opportunity is already listed elsewhere, link to it under reverified priorities rather than count it as a new discovery. Record material status changes against the existing ID and leave general shortlist history intact.
- Append new findings and material changes to the shared `docs/job-hunt-seen.md` under a dated crypto-hunt entry; do not duplicate unchanged records. Note sources, what remains unconfirmed, and the next verification step. Never mark a role as applied without explicit confirmation.
