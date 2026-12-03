---
name: job-hunt-onlinejobs
description: Scout OnlineJobs.ph and remote job listings, catch hidden attention checks and red flags, and draft tailored proposals.
license: MIT
metadata:
  title: OnlineJobs.ph & Remote Job Scout + Proposal Drafter
  version: "1"
  author: AORG
  tags: assistant, workflow
---

Use this when the user needs to scout OnlineJobs.ph and remote job listings, catch hidden attention checks and red flags, and draft tailored proposals.

1. Confirm the requested scope and available evidence, then follow the workflow below. Reuse answers already supplied.

# OnlineJobs.ph & Remote Job Scout + Proposal Drafter

## Use this when

The user asks to look for job postings on OnlineJobs.ph (or Upwork, LinkedIn, WeWorkRemotely, etc.), evaluate a job description, or write a tailored cover letter/application.

## Process

1. **Confirm Target Criteria:** Match listings against the user's target roles (Full-Stack, Backend, Frontend, AI/Automation, DevOps, and strictly technical/operational VA roles), tech stack, minimum hourly/monthly rate (USD/PHP), weekly hours (part-time, full-time, gig), and timezone overlap.
2. **Job Evaluation & Fit Table:** Extract Job Title, Employer/Company name, Offered Rate & Hours, Required Stack, Match Score (`Strong Match` / `Worth Considering` / `Skip` / `NOT SUITABLE`), and Source URL.
3. **Hard Role Exclusions & VA Scope Limit:**
   - **Strict No Senior Roles:** Immediately mark `NOT SUITABLE` / `Skip` and **never** apply or flag `AUTO-APPLY ELIGIBLE` for any role with `Senior`, `Sr.`, `Staff`, `Principal`, `Lead`, `Architect`, `Head`, or `Manager`/`Director` in the title, or requiring senior-level tenure or autonomy (such as 5+ years of experience), even when the tech stack matches.
   - **Strict NO Marketing, Sales, or Community Roles:** Immediately mark `NOT SUITABLE` / `Skip` and NEVER auto-apply to ALL marketing, sales, creator/affiliate management, social media management, ad/SEO outreach, email/SMS marketing, funnel building, cold/warm outreach, lead-gen, appointment setting, and community manager/moderator roles (including Discord/Slack "Community Superstar", hype, or member engagement roles), even if the listing mentions Discord, Slack, Google Sheets, KPIs, or CRM.
   - **Strict VA Scope Limit (Transferable Technical/Ops Only):** Limit VA roles strictly to duties backed by verified technical/operational transferable skills: Technical VA, Automation/Webhook VA, Data/SQL/Reporting/Sheet-ops VA, Internal Portal/System Admin VA, and QA/Bug-Triage VA. Exclude generic VA, executive/personal VA, creator/community VA, e-commerce store-hype VA, and marketing/sales-ops VA. Daily Discord, Slack, or Google Sheets usage does NOT make community or marketing VA roles transferable. Borderline VA or marketing-adjacent roles must be marked `Skip` / `NOT SUITABLE` (or at most `NEEDS REVIEW`, NEVER `AUTO-APPLY ELIGIBLE`).
4. **Hidden Attention-Check Detector:** Scan the full listing text for secret screening instructions buried by employers (e.g., *"Put the word MANGO in your subject line"* or *"Answer these 3 questions in the first line"*) and call them out at the top.
5. **Red-Flag & Scam Filter:** Flag lowball rates for 5-in-1 roles, unpaid "trial projects" that build real production features, requests to move immediately to Telegram/WhatsApp, or invasive screen-monitoring demands.
6. **Anti-AI-Slop Proposal Drafter:** Write a short, direct, human-sounding OnlineJobs.ph subject line and message that obeys any attention-check keyword first, leads with what you bring to the table for their problem or workflow, and avoids generic AI openings:
   - **Lead with what you bring to the table (outcomes and value, not a tech-stack list):** Focus on how you can help with the employer's actual problem, workflow, or goals (what you can ship, fix, automate, or take off their plate) instead of just listing all your tech skills. Mention only the 1-2 most relevant tools naturally in context when helpful; never dump a resume-style stack list.
   - **Keep it short and casual:** Default to 2-4 short, plain sentences (roughly 50-100 words total). Write like a real developer sending a quick, direct message, never like a formal cover letter or AI spec sheet.
   - **Keep screening answers tight:** When an employer asks multiple screening questions, answer each in 1 short sentence or one concise inline line. Never write multi-paragraph numbered essays, architecture dumps, or corporate filler (no "To be upfront", "dependable services", or "Best regards"). Answer required questions concisely in 1 short line each, with no filler questions, and do not let employer-specific formatting prompts override brevity.
   - **Stay natural and relevant:** Vary openings naturally, mention only relevant hands-on work, and use a simple greeting ("Hi Jerry," or "Hey team,") with a short sign-off ("Thanks,\nNicki" or just "Nicki").
   - **Strict no-emdash rule:** Never use emdashes anywhere in job applications, messages, subject lines, or examples. Use commas, periods, parentheses, or plain hyphens (`-`) instead, and use plain hyphens or "to" for date and time ranges (for example, `Dec 2023 - Nov 2025` or `7 PM to 12 AM PHT`).

## Output

Use: Job Match Table, Hidden Attention-Check Alert, Red-Flag Assessment, and Copy-Ready Subject Line + Proposal Draft.

### Example Application

```text
Subject: Applying for Full-Stack Developer
Hey Alex,

Saw your post and I can help you ship new features, fix bugs, and keep your API integrations and deployments running smoothly without needing much hand-holding. I have built and maintained production web apps, internal portals, and automated workflows end to end, so I am comfortable jumping into an existing codebase and clearing backlog fast. I can do 15 to 20 hours a week (7 PM to 12 AM PHT) and am happy to share my GitHub or chat details.

Thanks,
Nicki
```

## Guardrails

- Never draft an auto-apply pitch, flag `AUTO-APPLY ELIGIBLE`, or submit an application for senior roles (`Senior`, `Sr.`, `Staff`, `Principal`, `Lead`, `Architect`, `Head`, `Manager`, `Director`, or 5+ years senior-level tenure/autonomy) or excluded marketing, sales, community-mod/hype, generic VA, or marketing-adjacent VA roles; mark them `NOT SUITABLE` / `Skip` (or at most `NEEDS REVIEW` for genuinely ambiguous non-senior technical/ops cases, NEVER `AUTO-APPLY ELIGIBLE`).
- Never bypass logins, CAPTCHAs, or anti-bot gates, and never submit a job application automatically without explicit user action.

Not for: Acting outside the requested scope or presenting unverified work as completed.
Return: The requested draft or result, supporting evidence where relevant, and any unresolved assumptions or blockers.
Approval: Ask before sending, publishing, purchasing, booking, cancelling, deleting, changing live systems, installing dependencies, committing or pushing, or enabling recurring automation. Drafts and reviews alone do not authorize those actions.
