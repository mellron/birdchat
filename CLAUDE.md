# 2026 Year-End Review

This project produces Doug Tolley's 2026 U.S. Bank year-end performance review, written in `2026_Year_end_review.md`. Doug is a Software Engineer in TECH-Corporate Treasury Technology; the manager and evaluator is Glenn Thompson.

## Files

| Path | What it is |
| --- | --- |
| `2026_Year_end_review.md` | The deliverable (not created yet) |
| `2026_Review.md` | Goals and questions the review must answer, with employee comment placeholders |
| `oldreviews/*2026 Midyear*.pdf` | 2026 midyear review; the year-end must build on it |
| `oldreviews/*2025 Performance Review*.pdf` | 2025 review; the best example of Doug's voice |
| `JIRA Stories 2026/Jira2026.txt` | Doug's 2026 Jira stories, pipe-delimited |

## Review structure

Follow the order in `2026_Review.md`:

1. 2026 Office Work Goal
2. Deliver - High-Performing Global Delivery Model
3. Invent - Practical AI that Delivers Real Outcomes
4. Simplify - Modernization and Technical Resilience
5. Overall Performance

Use the questions under each goal to decide what to cover. Answer them in flowing comments, as in past reviews, rather than as a Q&A list.

The "Employee Comment - Add Before AI Review" blocks are for Doug's own input. Treat anything he writes there as the primary source, and never fill them in or overwrite them.

## Writing rules

- **Workflow:** work through one goal at a time with Doug. Draft each response in chat, revise it together, and add it to `2026_Year_end_review.md` once he approves it.
- **Reading level:** write every response at a college level. Doug tried eighth grade and found it repetitive.
- **Voice:** first person, clear and professional. Vary sentence structure and openings, and avoid repeating phrases such as "I use" and "I also." Don't drift into inflated corporate wording.
- **Reuse:** Doug is fine with copying wording from his past reviews when the question is the same. Adjust it to the reading level if needed, and don't ask him to repeat what those reviews already say.
- **Evidence:** every claim must trace to Jira, a past review, or something Doug said. Cite Jira keys in chat drafts (for example, `TPP-9905`) so he can check them, but keep them out of `2026_Year_end_review.md`; he chose to remove them from the final version.
- **Metrics:** never invent numbers. Jira has no data on incident counts, TTR, uptime, cycle time, test coverage, office attendance, or headcount. Where a metric is needed and missing, leave `[Doug: ...]` asking for it.
- **Scope of credit:** many targets are organization-level, such as the contractor headcount, GCC capacity, and decommissioning targets. Describe how Doug's work contributed; don't claim he met the target personally.
- **Midyear continuity:** pick up its themes (SSIS work moved to contractors and mentoring them, AI across the development lifecycle, custom Copilot projects using the Claude model) and the manager's second-half asks: drive modernization, deliver measurable AI improvements, build leadership through mentoring, reduce technical debt, and improve reliability. Show this through the work itself; Doug doesn't want the review text to refer to the midyear review, since he and his manager already know it.
- **Confidentiality:** the source files are internal to the bank. Don't publish them or the review to an external service, including artifacts, shared docs, or Drive, unless Doug asks.

## Reading the source data

**Jira export.** Parse it with a CSV reader rather than line by line.

```python
csv.field_size_limit(10**7)
rows = [r for r in csv.reader(open(path, encoding="utf-8", errors="replace", newline=""), delimiter="|") if r]
```

- The file starts with a blank line. Quoted fields span multiple lines, so its 1,339 lines hold only 56 stories.
- There are 282 columns and many headers repeat (`Comment` 26 times, plus `Labels`, `Sprint`, `Component/s`, and others). Read columns by position, not through a dict keyed on header name.
- The most useful columns are `Summary`, `Issue key`, `Status`, `Resolved`, `Component/s`, `Labels`, `Description`, `Custom field (Acceptance Criteria)`, `Custom field (Story Points)`, and all `Comment` columns.
- Read a story's description and comments before describing its outcome, because summaries alone don't show what happened.
- 3 stories have status Rejected (`TPP-10706`, `TPP-10710`, `TPP-9986`). Don't present them as delivered.
- Resolved dates run from 16 Jan to 27 Oct 2026, so any work after the 3 Nov export is missing. Ask Doug about it.

**PDFs.** Extract them with `pdftotext -layout`. The 2025 goal sections use two columns, so check that the manager and employee comments haven't been mixed together.

## Jira themes

A starting map based on story summaries only; confirm it against descriptions and comments.

| Theme | Applications and example stories | Likely goal |
| --- | --- | --- |
| SQL Server 2019 and SSIS upgrades | TPI, CPMS, BSDRate, BOLI/COLI (`TPP-9905`, `TPP-9900`, `TPP-9899`, `TPP-9876`) | Simplify; Deliver through contractor handoff |
| IconicChain securitization data feeds | AUTO staging tables and extraction, C&I, Subline (`TPP-10452`, `TPP-10704`, `TPP-11582`) | Deliver |
| BSDRate features | SOFR, Rate Lock Calculator, MRO, CAD/CA2, WLP API (`TPP-10498`, `TPP-9855`, `TPP-10734`, `TPP-12125`) | Deliver |
| TPI to Workday | Production data validation, worktags (`TPP-11285`, `TPP-11614`, `TPP-11702`, `TPP-9984`) | Deliver; Simplify |
| Security and platform changes | LDAP pool, Vault AD authentication, FOSSA (`TPP-11577`, `TPP-11525`, `TPP-10236`, `TPP-11801`) | Simplify |
| Reliability and operations | File watcher false positives, DR exercise, CPMS fixes (`TPP-11115`, `TPP-10593`, `TPP-11535`, `TPP-11682`) | Simplify |

Jira shows little direct evidence for the Office Work and Invent (AI) goals. Those sections will rely mainly on the midyear review and Doug's input.

## Facts from Doug

- **Contractor support:** Doug works with offshore contractors almost daily. They ask him questions throughout the day, most often in his morning as their day ends, but he doesn't want the review to focus on timing. On the securitization project (IconicChain), he helped several contractors get started and supports them with their stories. He helps them get set up, understand how to work the stories, and solve access problems. He also helps them understand how to update SSIS packages and does a lot of code reviews for them. He works with them on most of the team's systems. For access, he tells them which entitlements they need and which GitLab repositories hold their code.

- **Co-worker support:** Doug assists co-workers daily and helps them whenever possible.
- **Office attendance:** Doug exceeded 60% from August to October 2026. He wants the review to stay generic here: say he strives to exceed the 60% goal, with no timeline or dates.
- **In-person work:** nobody from Doug's group works in his building, so he has no examples of in-person work with his team. He enjoys talking with people from other groups in the office. Don't invent in-person examples.

- **AI use:** Claude was used for almost 75% of the development work and documentation in almost all of the 2026 stories. Present this in the Invent goal as Doug's own estimate, not a measured metric, and tie it to specific stories only where Doug or Jira confirms it.
- **Claude Code on securitization:** Doug taught both GitHub Copilot (Claude model) and Claude Code CLI to read the project's spreadsheets and pull out what was needed to build many staging tables for his stories, so this doesn't conflict with the AUTO tables being resolved on 18 May 2026, before the CLI. He also uses these tools on his other applications. He has not yet taught this process to anyone else, so don't describe it as adopted by the team. Doug's estimate of the result: creating a staging table went from about 1 hour by hand to about 10 minutes for the initial build, plus time to review and clean up the generated code.
- **SQL 2019 status (as of Nov 2026):** per Doug, BOLI/COLI has finished the conversion and reached production. BSDRate, CPMS, and TPI have not. Fixed Rate Lock went to SQL Server 2022 instead of 2019 and is running successfully (`TPP-9481`). Treasury Rate Tool moved to Azure a few years ago and isn't part of this upgrade, so don't count it here or as 2026 cloud work.
- **Disaster recovery:** Doug did 2 DR exercises and 2 DR validations in 2026, all successful. Jira only shows the Q2 exercise and its prep (`TPP-10590`, `TPP-10593`).
- **File watcher result:** the `TPP-11115` change worked and reduced false alarm tickets for file watchers, according to Doug. No count is available.
- **Autosys automation:** for the SSIS and SQL Server 2019 work, Doug used GitHub Copilot with the Claude model to automate Autosys job creation as a repeatable process. It is a second concrete AI example alongside the staging tables. No one else used this process, so don't describe it as adopted by the team. No time savings recorded.
- **Strengths and lessons:** Doug accepted the draft: learning systems quickly, solving problems, and finding practical uses for AI, with the lesson that AI works best with clear task instructions and careful review.
- **Development for 2027:** use AI even more efficiently and learn AI harnesses to make development more efficient.
- **Feedback:** Doug's business line always compliments him and says they appreciate the work he does for them.
- **Major work areas:** the year wasn't just SQL 2019 and securitization. Doug also did a lot of work on BSDRate and on the Workday REST API for TPI GL posting, a long-awaited effort worked on for most of 2026. As of 3 Nov it is expected in production before year-end; update the wording if that changes before submission.
- **Checking AI work:** Doug reviews all the code himself, then has an AI agent review it, and then the story goes through a peer code review.
- **AI tools:** for most of the year, Doug used GitHub Copilot with the Claude model. Once Claude Code CLI became available, he switched to it for the last two months (roughly September and October 2026, as of 3 Nov).

## Known discrepancies

- **Office goal wording:** `2026_Review.md` says more than 60% averaged over a rolling three months; the midyear PDF says more than 60% each month. Use the `2026_Review.md` wording unless Doug says otherwise.
