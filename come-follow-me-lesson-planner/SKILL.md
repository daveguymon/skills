---
name: come-follow-me-lesson-planner
description: Build a 25-minute discussion-based lesson from a Come, Follow Me weekly lesson URL. Use this skill when the user provides a Come, Follow Me link and asks for a lesson plan, discussion outline, or class preparation.
---

# Come, Follow Me Lesson Planner

## Purpose
Turn a weekly Come, Follow Me lesson into a 25-minute, discussion-based lesson for adults who are reluctant to study on their own but good at guided self-reflection.

## When to Use
Use when the user gives a Come, Follow Me URL (typically churchofjesuschrist.org) and wants a lesson plan. If no URL is given, ask for it.

## Audience Assumptions
- Adults who rarely prepare ahead; make participation easy without prior study.
- Strong at personal reflection when given good questions.
- Not gospel experts or scriptorians. Never assume familiarity with names, places, or terms.

## Workflow
### 1. Fetch the lesson
Fetch the provided URL. If the page is truncated, paginate until the full lesson is read. If it can't be fetched, tell the user and ask them to paste the content.

### 2. Identify main ideas and key details
List the lesson's central themes, the scripture block covered, and the key doctrines, events, people, and invitations to act.

### 3. Read linked resources
Fetch and read every linked scripture passage and additional resource (talks, articles, video descriptions or transcripts, study-help entries). Note how each supports the main ideas. If a link can't be fetched, say so rather than guessing its content.

### 4. Gather context
- Define difficult or archaic words and unfamiliar names in plain language.
- Provide historical context connecting scriptural events to world history where relevant (empires, rulers, cultures, contemporaneous events, geography), with approximate dates.
- Treat resources officially published by The Church of Jesus Christ of Latter-day Saints (scriptures, manuals, Gospel Library, general conference, Topics and Questions, Church History) as authoritative. Use outside sources only for secular historical context, label them as such, and never let them override Church sources. Don't invent facts; flag uncertainty.

### 5. Design the 25-minute lesson
Choose 2–3 core ideas; don't cover everything. Suggested timing:
- **Opening (3 min):** A low-stakes question or relatable scenario that surfaces the theme.
- **Context and reading (5 min):** Brief background, key word definitions, and a short scripture reading (assign readers or read together).
- **Discussion 1 (6 min):** Understanding — what happened, what does it mean?
- **Discussion 2 (6 min):** Personal reflection — how does this apply to my life? Include a moment of quiet thinking or writing before sharing; make sharing optional.
- **Application and close (5 min):** One simple invitation to act this week and a brief summary.

Questions should be open-ended, answerable without prior study, and invite reflection rather than "right answers." Include follow-up prompts for when discussion stalls.

## Output Format
1. **Lesson title and scripture block**
2. **Main ideas** (2–3 bullets)
3. **Key terms** (word — plain definition)
4. **Historical context** (short, with dates and world-history connections)
5. **Timed lesson plan** (minute ranges, what the teacher says/does, scriptures to read, discussion questions with follow-ups)
6. **Weekly invitation**
7. **Sources** (links to every resource used; mark any not accessed)

Keep it scannable so a teacher can use it live with minimal prep, and make sure the total fits 25 minutes.
