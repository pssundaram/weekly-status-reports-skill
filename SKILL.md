---
name: weekly-status-reports
description: "Generate structured weekly project status reports with standard sections and action items. Use when the user asks for a weekly status report, project update, progress report, or status summary for a project or team."
type: workflow
lifecycle: active
---

# Weekly Project Status Reports

Generate concise, professional weekly project status reports with consistent structured sections and clear action items.

## When to Use

Use this skill for any request to create, draft, or format a weekly (or periodic) project status report, progress update, or team status summary.

## Report Structure

Always produce reports using these exact sections in order. Omit a section only if the user explicitly says it is not applicable and provides no content for it.

1. **Header**
   - Project name
   - Reporting period (e.g., Week of YYYY-MM-DD or DD–DD MMM YYYY)
   - Prepared by / Team
   - Date issued

2. **Executive Summary**
   - 2–4 sentences: overall status (On Track / At Risk / Off Track), key highlight, and top concern (if any).

3. **Accomplishments This Period**
   - Bullet list of completed work, deliverables, and milestones reached.
   - Use past tense, specific outcomes.

4. **Work in Progress**
   - Bullet list of active tasks with current status and expected completion.
   - Include % complete or remaining effort where known.

5. **Risks, Issues & Blockers**
   - Table or bullet list:
     - Description
     - Impact (High/Medium/Low)
     - Owner
     - Mitigation / Next step
     - Status (Open / Mitigating / Resolved)

6. **Planned Work for Next Period**
   - Bullet list of planned activities, priorities, and expected outcomes for the coming week.

7. **Action Items**
   - Numbered list with:
     - Action
     - Owner
     - Due date
     - Priority (High/Medium/Low)
   - Separate open items carried forward from new items when relevant.

8. **Metrics / KPIs** (optional — include only if data is provided)
   - Simple table of key metrics (e.g., velocity, defects, budget variance, milestones on time).

## Workflow

1. Extract project name, reporting period, and any provided status details from the user request.
2. If critical information is missing (project name or period), ask once for the minimum needed; otherwise proceed with reasonable placeholders labeled clearly (e.g., “[Project Name]”).
3. Organize all user-provided content into the sections above. Do not invent accomplishments, risks, or action items that were not stated or strongly implied.
4. Write the Executive Summary last, synthesizing the rest of the report.
5. Keep language professional, concise, and outcome-oriented. Prefer bullets over long paragraphs.
6. Output the report in clean Markdown unless the user requests another format (e.g., email, slides, Word).

## Formatting Rules

- Use Markdown headings (`##`) for each section.
- Use consistent bullet or numbered lists.
- Bold key status words (On Track, At Risk, Blocked, etc.).
- Dates in YYYY-MM-DD or clear day-month format.
- Keep the entire report scannable — aim for 1–2 pages equivalent.

## Example Trigger Phrases

- “Write this week’s status report for Project X”
- “Generate a weekly project update”
- “Draft the team status report with action items”
- “Create a progress report for the last week”
