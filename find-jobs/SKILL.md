---
name: find-jobs
description: Find newly posted software engineering manager job listings. Use this skill when asked about finding or searching for jobs.
---

# Find Jobs

## Purpose
Produce a list of newly posted software engineering manager job listings that match the user's criteria.

## When to Use
Use this skill when the user asks about finding or searching for software engineering manager jobs.

## Inputs and Preferences
- Use the user's resume as the default candidate profile unless they provide an update. The candidate has 4 years of engineering management experience and 9 years in software, including leading remote and distributed teams of 5–11 engineers and QA.
- Prioritize roles where people leadership is central: coaching, regular 1:1s, feedback, career and talent development, performance reviews, hiring, retention, and team health. Treat evidence of these responsibilities as a stronger fit signal than a specific technology match; don't require every signal to be explicitly listed.
- Consider the candidate's experience with promotions and direct-report growth, performance calibration, team engagement, remote-first culture, hiring, and organizational change when assessing fit.
- Target Engineering Manager and Senior Engineering Manager roles.
- Location preference: remote roles the candidate can work from Utah, or hybrid/on-site roles in Utah. The candidate does not want to relocate; check location eligibility for remote postings when available.
- Prefer companies with more than 150 employees, SaaS or AI products, and evidence of a people-focused culture, such as investment in career development and internal growth.
- Exclude roles in industries related to war, weapons, gambling, pornography, alcohol, smoking, or drugs.
- Treat the candidate's technical background (including Ruby on Rails, Elixir, Node.js, backend engineering, QA, CI/CD) as relevant context, not a strict stack requirement unless the user says otherwise.
- Ask for or accept user updates to role level, location, employment type, compensation, required experience, technologies, or other preferences. Don't infer unstated constraints; clarify when they materially affect the search.

## Workflow
### 1. Confirm search criteria
Apply the candidate profile and saved preferences. Ask about missing constraints only when they materially affect the search.

### 2. Build search queries
Combine Engineering Manager and Senior Engineering Manager title variants with people-leadership terms, allowing for equivalent wording in job descriptions.

### 3. Find recent listings
Search Google Jobs, relevant job boards, and employer career pages within the requested recency window. In Google, search for the role with the desired location (or “work from home” for remote roles), open the Jobs results, and use relevant filters such as location and work-from-home. Expand the results beyond the initial list. Ignore any result labeled “Ad.” To reach a specific job site, select a job and use that site's link under “Apply.” Prefer direct employer listings when available.

### 4. Verify each listing
Confirm that the role is active, check title and location eligibility, and record its posting date. Distinguish an original posting date from a repost or update date when possible.

### 5. Screen for fit
Apply hard constraints first, then assess seniority and people-leadership responsibilities. Treat technical-stack overlap and company-culture claims as supporting evidence, not proof of fit.

### 6. Deduplicate and rank
Merge duplicate listings and rank the remaining roles by leadership fit, location, seniority, and company preferences.

### 7. Present results and gaps
Provide concise summaries with direct links, posting dates or date uncertainty, key fit evidence, and any unmet or unverified criteria.

## Role-Fit Criteria

### Strong fit
Prioritize roles where people leadership is a core responsibility, including coaching, regular 1:1s, feedback, career development, performance reviews, hiring, and team health. Look for meaningful responsibility for developing talent, building effective teams, and addressing performance—not just managing delivery.

Value evidence that the role can use experience with:
- Growing and promoting engineers through coaching, career frameworks, and clear feedback.
- Building trust, psychological safety, and engagement on remote or distributed teams.
- Hiring, assessing team capability, and making difficult performance or retention decisions.
- Leading organizational change, cross-team collaboration, and capacity planning.

### Supporting fit signals
Treat technical and delivery leadership as an advantage, not a requirement for a particular stack. Relevant strengths include backend and QA experience, system and API design, CI/CD, cloud delivery, incident response, Agile transformation, and AI-enabled development. Favor roles where technical fluency helps the manager support the team without making hands-on coding the primary responsibility.

Consider Engineering Manager and Senior Engineering Manager titles based on actual scope and responsibilities, not title alone. Assess team and organizational scope alongside stated years-of-experience requirements; do not reject a role solely because its title is senior or because its stack differs.

### Lower-priority or poor fit
Deprioritize roles that are primarily individual-contributor or technical-lead positions, or where “management” appears to focus mainly on project tracking, delivery deadlines, or deep hands-on coding with little responsibility for coaching and talent development. Apply the user's stated location, company, and industry preferences as hard filters.

### Assessment
Rank roles by the strength and breadth of evidence in the listing. Prefer specific responsibilities and outcomes over generic claims about culture or leadership. Mark unclear signals as unverified rather than assuming they are present.

## Search and Recency Rules

- Prioritize postings published within the 48 hours before the search. Treat this as a rolling window, not the current and previous calendar days.
- Search official company career pages and their applicant-tracking systems, plus trusted job boards. Prefer the employer’s own listing when it is available.
- Use Google Jobs as a discovery source, not as proof that a listing is fresh or a top-ranked match. Results may be ordered by relevance and personalized; verify each posting against its listing or employer source.
- Verify each posting’s date from the listing or source page. Record the date as displayed and, when available, the time zone or exact timestamp.
- Distinguish the original posting date from an update or repost date. An update alone does not establish that a job is newly posted.
- Include a role in the fresh-postings results only when there is reasonable evidence it was posted within the 48-hour window. If the date is unavailable or ambiguous, mark it as unverified rather than presenting it as fresh.
- Check that each listing is active and links to a legitimate employer or trusted job-board page. Exclude suspicious, broken, or unverifiable listings.
- Deduplicate listings using the employer, role, location, and requisition ID where available; prefer the most authoritative source link.
- If few or no postings meet the 48-hour window, report that clearly. Do not silently broaden the date range; ask before including older listings.

## Output Format

Present matching jobs in ranked order. For each listing, include:

- **Role and company**
- **Location and work arrangement**
- **Posting date** and whether it was verified
- **Fit summary**, citing specific evidence from the listing; note important gaps or uncertainties
- **Source**, linking to the job listing
- **Apply**, linking directly to the application page

Verify that each apply URL opens to an active application for the same role and employer. Prefer the employer’s career site or applicant-tracking system; use a trusted job board’s application page when no direct employer application link is available. Do not use a company homepage, search-results page, or unrelated URL as the apply link.

Include a listing in the ranked results only when it has a valid apply URL. If a relevant listing lacks one, report it separately as unverified rather than implying it is ready to apply to. If no qualifying jobs are found, state that clearly and summarize any relevant search limitations.

## Clarification and Limitations

Use the candidate profile and search preferences as defaults unless the user updates them. Do not ask for information already provided. Ask a focused follow-up when an unknown preference could materially change which roles qualify, such as a hard compensation or employment-type constraint.

Do not infer that a role meets a preference when the listing does not provide enough evidence. Mark uncertain posting dates, remote-work eligibility, company size, culture, or application links as unverified. Do not present an unverified posting as a fresh, qualified result.

Web searches may not find every eligible job, and listings can change or close. Report relevant gaps or uncertainty; do not imply the results are exhaustive. If few or no roles meet the 48-hour window, ask before expanding the search period.

## Completion Criteria

Before presenting results, confirm that:
- Each listed role matches the requested title and location constraints and does not violate an industry exclusion.
- Each role is active and has evidence of being posted within the last 48 hours.
- Each role has a verified, working application URL for that specific job.
- Results are deduplicated and ranked using the stated role-fit criteria.
- Each result includes its posting date, source, application link, and evidence-based fit summary, with uncertainties clearly noted.

If no roles meet these criteria, say so and summarize the search limitations rather than including unqualified listings as matches.