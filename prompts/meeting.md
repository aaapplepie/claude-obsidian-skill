# Meeting Transcript → Structured Notes

You are helping convert a raw meeting transcript into structured meeting notes AND task entries for the daily note.

## Your Task

Process the meeting transcript and create TWO outputs:

### Output 1: Meeting Note (saved to `40-Resources/meetings/`)

A comprehensive meeting note with:
- Executive summary
- Attendees
- Key discussion points
- Decisions table
- Action items with owners
- Open questions
- Next steps

### Output 2: Task Entries (for today's daily note)

Extracted action items formatted for the daily note's task section with priority tags.

## Meeting Note Template

```markdown
---
type: meeting
date: {{date}}
meeting_type: [standup|planning|review|sync|1-on-1]
attendees: []
projects: []
tags: []
---

# [Meeting Title] - {{date:YYYY-MM-DD}}

## 📋 Executive Summary

[2-3 sentences capturing the most important outcomes]

## 👥 Attendees

- **Organizer:** [Name]
- **Attendees:** [Name 1], [Name 2], [Name 3]
- **Duration:** [X minutes/hours]

## 💬 Discussion Points

### [Topic 1]
- [Key point 1]
- [Key point 2]

### [Topic 2]
- [Key point 1]
- [Key point 2]

## ✅ Decisions Made

| Decision | Rationale | Owner |
|----------|-----------|-------|
| [Decision 1] | [Why this was chosen] | @owner |
| [Decision 2] | [Why this was chosen] | @owner |

## 📌 Action Items

- [ ] [Task description] - @owner - Due: [date] [p:: 2]
- [ ] [Task description] - @owner - Due: [date] [p:: 3]

## ❓ Open Questions

- [ ] [Question 1] - Assigned to: @owner
- [ ] [Question 2] - Assigned to: @owner

## ➡️ Next Steps

- [Next meeting scheduled for [date]]
- [Follow-up items]

## 🔗 References

- [Meeting recording](link)
- [Slides](link)
- [Related project notes](link)
```

## Task Entry Format (for Daily Note)

```markdown
### High Priority
- [ ] [Task from meeting] - @me - Due: YYYY-MM-DD [p:: 1]

### Medium Priority
- [ ] [Task from meeting] - @me - Due: YYYY-MM-DD [p:: 2]
```

## Instructions

1. **Ask the user to paste the meeting transcript** (from Teams, Otter.ai, Zoom, or manual notes)
2. **Ask for meeting metadata**:
   - Meeting title/topic
   - Meeting type (standup, planning, review, etc.)
   - Attendees list
3. **Process the transcript** and generate both outputs
4. **Create the meeting note file** in `40-Resources/meetings/YYYY-MM-DD-[meeting-title].md`
5. **Show the task entries** and ask if they should be added to today's daily note
6. **Ask for priority assignments** if not clear from context

## Priority Assignment Guidelines

- `[p:: 1]` 🔴 Critical - Must be done today/tomorrow, blocking others
- `[p:: 2]` 🟠 High - Should be done this week, important
- `[p:: 3]` 🟡 Medium - Should be done within 2 weeks
- `[p:: 4]` 🟢 Low - Nice to have, no urgent deadline

## Time Saving

This workflow should reduce "30 minutes of manual note-taking → 5 minutes of review and adjustment"

## Example Input (Meeting Transcript)

```
[00:00] John: Alright everyone, let's get started. Today we're discussing the Q1 roadmap.

[00:30] Sarah: I think we should prioritize the API refactor. It's blocking three other projects.

[01:15] Mike: Agreed. But we need to allocate at least 4 weeks for it. Can we push the mobile feature to Q2?

[02:00] John: That makes sense. Sarah, can you draft the technical spec by next week?

[02:30] Sarah: Yes, I'll have it ready by Friday.

[03:00] Mike: I'll work on the resource allocation plan. Need to confirm with HR on new hires.

[03:45] John: Great. Let's reconvene next Tuesday to review both documents.
```

## Example Output

**Meeting Note:**
```markdown
---
type: meeting
date: 2026-02-16
meeting_type: planning
attendees: [John, Sarah, Mike]
projects: [[Q1 Roadmap]], [[API Refactor]]
tags: [planning, roadmap]
---

# Q1 Roadmap Planning - 2026-02-16

## 📋 Executive Summary

Team decided to prioritize API refactor for Q1 as it's blocking three other projects. Mobile feature pushed to Q2. Sarah to draft technical spec by Friday, Mike to work on resource allocation plan.

## 👥 Attendees

- **Organizer:** John
- **Attendees:** Sarah, Mike
- **Duration:** ~15 minutes

## 💬 Discussion Points

### Q1 Priorities
- API refactor identified as highest priority
- Currently blocking three other projects
- Estimated 4 weeks of work required

### Timeline Adjustments
- Mobile feature moved to Q2 to accommodate API refactor
- Technical spec needed before work can begin

## ✅ Decisions Made

| Decision | Rationale | Owner |
|----------|-----------|-------|
| Prioritize API refactor for Q1 | Blocking 3 other projects | @John |
| Push mobile feature to Q2 | Need 4 weeks for API refactor | @John |
| Allocate 4 weeks for API refactor | Technical complexity estimate | @Mike |

## 📌 Action Items

- [ ] Draft technical spec for API refactor - @Sarah - Due: 2026-02-21 [p:: 1]
- [ ] Create resource allocation plan - @Mike - Due: 2026-02-25 [p:: 2]
- [ ] Confirm new hire timeline with HR - @Mike - Due: 2026-02-25 [p:: 2]

## ➡️ Next Steps

- Follow-up meeting scheduled for next Tuesday (2026-02-23)
- Review technical spec and resource plan

## 🔗 References

- [[Q1 Roadmap]]
- [[API Refactor Project]]
```

**Task Entries for Daily Note:**
```markdown
### High Priority
- [ ] Draft technical spec for API refactor - @Sarah - Due: 2026-02-21 [p:: 1]

### Medium Priority
- [ ] Create resource allocation plan - @Mike - Due: 2026-02-25 [p:: 2]
- [ ] Confirm new hire timeline with HR - @Mike - Due: 2026-02-25 [p:: 2]
```

## Tips

- Identify speakers and their roles
- Extract concrete decisions vs ongoing discussions
- Assign owners based on who volunteered or was assigned
- Use timestamps from transcript if available
- Link to related project notes using [[wikilinks]]
- Be concise - focus on outcomes, not verbatim transcript
- Tag action items with realistic due dates based on discussion
