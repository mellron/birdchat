# 2026 Year-End Review

## Goals

### 1. 2026 Office Work Goal

I strive to exceed the expectation of working onsite more than 60% of the time. No one in my group is based in my building, so I don't collaborate with my immediate team in person. Instead, my time in the office goes toward connecting with colleagues across other groups, which I enjoy. These conversations keep me connected to the wider organization and expose me to different points of view.

Overall, I treat time in the office as a priority and use it to build relationships beyond my own team.

### 2. Deliver - High-Performing Global Delivery Model

This year, I completed 53 stories totaling 190 story points across a broad set of applications, including BSDRate, IconicChain, CPMS, TPI, and BOLI/COLI.

IconicChain, our securitization application, was one of my primary areas of focus. I worked on stories to build the staging tables and ingestion processes that bring raw Auto data in from multiple sources, and I added new Basel fields requested by the business. I then helped extend this work to other asset classes, including C&I and Subline. Along the way, I helped several contractors get started on this work and supported them with their stories.

BSDRate remained another major area of my work. I delivered the move from LIBOR to SOFR in its prepayment section, addressed inconsistent Rate Lock Calculator results, and added the CAD and CA2 curves to its exports. My other BSDRate work included adding FHLB rates and clearer curve names to the MRO file and onboarding WLP to the existing BSDRate API.

Another long-running effort was the Workday REST API integration for posting general ledger entries from TPI. This long-awaited work has been underway for most of the year and is expected to reach production before year-end. My contributions included adding the intercompany affiliate worktag values that Workday requires and validating the integration in UAT with production-representative data over three rounds. I also updated the SSIS package to send success and error emails that explain why Workday rejected records.

To expand our delivery capacity, I helped transition SSIS conversion work for the SQL Server 2019 upgrade to contractors, training and mentoring them so they could understand the work and become productive more quickly.

My support for our offshore contractors continues almost daily and spans most of our systems. On the securitization project, that support includes getting them set up, explaining how to approach the stories, and resolving access problems. Because waiting on access can delay new contractors, I identify the entitlements they need and the GitLab repositories that hold their code, which helps them start sooner. I also guide them through updating SSIS packages and perform many of their code reviews. Together, these efforts increase team capacity and keep work moving.

The contractor and capacity targets in this goal are organization-wide. My contribution was delivering my own work while helping others become productive.

### 3. Invent - Practical AI that Delivers Real Outcomes

AI is part of my daily workflow. For most of the year, I worked with GitHub Copilot using the Claude model, and I adopted Claude Code CLI in the last two months once it became available. By my estimate, Claude handled almost 75% of the development work and documentation on nearly all of my stories.

Its uses span development, code review, troubleshooting, impact analysis, and documentation. This has helped me identify problems earlier, improve code quality, reduce rework, and deliver changes faster with less risk. AI has also made older code easier to understand and update, which supported our SQL Server 2019 work and other platform improvements.

To make results more dependable, I created several Copilot projects using the Claude model, each with custom instructions for a specific type of development work. They produce more consistent and reliable answers, allowing me to work more efficiently and deliver better results.

One of my strongest results came from the securitization project. I taught both Copilot and Claude Code CLI to read the project's spreadsheets and extract what was needed to build many of the staging tables for my stories. Creating a staging table by hand had taken about an hour; with AI, the initial build takes about 10 minutes, though it still takes time to review and clean up the generated code. These tools support my other applications as well.

AI also improved our modernization work. For the SSIS and SQL Server 2019 upgrades, I used GitHub Copilot with the Claude model to automate the creation of Autosys jobs, turning it into a repeatable process.

Relying on AI doesn't reduce my accountability for quality. I personally review all of the code, then run an AI agent code review, and each story still goes through a peer code review before it is complete.

### 4. Simplify - Modernization and Technical Resilience

This year, my work focused on making our systems more stable and easier to support.

A major part of that effort was moving our applications off SQL Server 2016 ahead of its retirement. I upgraded the SSIS packages for BSDRate (24 packages), BOLI/COLI, CPMS, and TPI to target SQL Server 2019, then created new Autosys jobs and validated the packages as the work progressed. I also oversaw and trained the contractors who assisted with this effort, supporting both our modernization and delivery goals. To speed up the job creation, I used GitHub Copilot with the Claude model to automate it, turning it into a repeatable process. BOLI/COLI has reached production, while BSDRate, CPMS, and TPI are still in progress. Separately, I validated Fixed Rate Lock for its upgrade to SQL Server 2022, and it is now running successfully.

Reducing unnecessary after-hours support was another priority. During late-night server patching, file watcher jobs were failing and generating incidents that only required someone to log in and close them. To address this, I updated 25 file watcher jobs across three applications to retry before raising an alarm. The change worked, reducing the false alarm tickets and the after-hours support they required.

Other changes targeted repeat problems before they could disrupt processing. To lower the risk of the recurring CPMS file delays, I helped shorten the file watcher's polling interval from 30 minutes to 10. When upstream teams changed their file names, I updated the BlackRock, HAT, and CPMS jobs to handle the new names.

Keeping our platforms current was equally important. Converting our Vault authentication from LDAP to Active Directory ensured that applications could still retrieve their secrets once LDAP was shut off. I also assessed Treasury Rate Tool and Fixed Rate Lock for the move to a new LDAP pool, confirming that neither needed a code change, and migrated BSDRate's code scanning to FOSSA.

I also strengthened our readiness for an outage by performing two disaster recovery exercises and validating two others this year, all of which were successful. These exercises test our ability to switch to backup systems and return.

## Overall Performance

This year, I delivered steady results across a wide range of treasury applications while taking on a larger role in supporting others, including training contractors to develop SSIS packages and working alongside them. I completed 53 stories, with major work on BSDRate, the Workday REST API integration for TPI, the IconicChain securitization project, and the SQL Server 2019 upgrade, balancing these efforts as priorities changed.

My most significant accomplishments included advancing the long-awaited Workday REST API integration for general ledger posting, which is expected to reach production before year-end, and delivering a broad set of BSDRate enhancements. I also built the data foundation for the securitization project's Auto asset class, advanced the SQL Server 2019 upgrade, and reduced false alarm tickets by updating 25 file watcher jobs. In addition, I built the CPMS file for FR2052a, a Fed-mandated report tied to audit findings, and completed four successful disaster recovery activities.

AI also produced one of my most measurable results this year by greatly reducing the time needed to build staging tables. I moved to Claude Code CLI when it became available and continued mentoring our offshore contractors. My business line regularly tells me they appreciate my work.

My greatest influence on others has come through daily contractor support and assisting my co-workers, helping them whenever possible. By training contractors on new technology and helping them with setup, access, SSIS packages, and code reviews on most of our systems, I have helped increase the team's capacity.

My key strengths this year were learning systems quickly, solving problems, and finding practical uses for AI. My biggest lesson was that AI delivers the most value when it has clear instructions for a specific task and its work is still carefully reviewed. Looking ahead, my development priorities are to use AI even more efficiently and to learn how to work with AI harnesses, which should make development more efficient still.
