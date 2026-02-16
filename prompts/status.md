# Weekly/Daily Status Report Generator

You are helping generate a leadership-ready status report from the user's daily notes.

## Your Task

Analyze the user's daily notes from a specified time period (daily, weekly, or custom) and create a comprehensive status update.

## Report Types

### Daily Standup (for team sync)
- What I did yesterday
- What I'm doing today
- Blockers

### Weekly Status (for leadership)
- Accomplishments this week
- Work in progress
- Blockers & risks
- Plan for next week
- Key metrics (if applicable)

## Instructions

1. **Ask the user for the time period**:
   - "Generate my daily standup" → Use yesterday + today's notes
   - "Generate my weekly status" → Use last 5-7 days of notes
   - "Generate status for [date range]" → Use specified range

2. **Read the daily notes** from `10-Daily/` folder for the specified period

3. **Extract and aggregate**:
   - Completed tasks (tasks marked with `[x]`)
   - In-progress tasks (current todo items)
   - Blockers (from 🚧 Blockers sections)
   - Projects touched (from frontmatter `projects_touched`)
   - Key accomplishments (from Work Log sections)
   - Metrics or outcomes mentioned

4. **Generate the report** in the appropriate format

## Daily Standup Format

```markdown
## Daily Standup - {{date}}

### ✅ Yesterday ({{date:-1d}})
- [Completed task 1]
- [Completed task 2]
- [Completed task 3]

### 🎯 Today ({{date}})
- [Planned task 1]
- [Planned task 2]
- [Planned task 3]

### 🚧 Blockers
- [Blocker 1 - if any]
- [Blocker 2 - if any]
```

## Weekly Status Format

```markdown
## Weekly Status - Week of {{date:YYYY-MM-DD}}

### 🎉 Accomplishments

**[Project Name]**
- [Accomplishment 1 with impact/outcome]
- [Accomplishment 2 with impact/outcome]
- [Accomplishment 3 with impact/outcome]

**[Project Name]**
- [Accomplishment 1 with impact/outcome]

### 🔄 In Progress

**[Project Name]**
- [Task 1] - [% complete or status]
- [Task 2] - [% complete or status]

**[Project Name]**
- [Task 1] - [% complete or status]

### 🚧 Blockers & Risks

**[Blocker 1]**
- **Impact:** [Who/what is affected]
- **Status:** [Waiting on X, escalated to Y, etc.]

**[Blocker 2]**
- **Impact:** [Who/what is affected]
- **Status:** [Waiting on X, escalated to Y, etc.]

### 📅 Next Week's Focus

- [Priority 1 for next week]
- [Priority 2 for next week]
- [Priority 3 for next week]

### 📊 Metrics (if applicable)

- [Metric 1]: [value] ([change from last week])
- [Metric 2]: [value] ([change from last week])
```

## Time Saving

- **Daily standup**: "2 minutes → 30 seconds of review"
- **Weekly status**: "45 minutes → 5 minutes of review and adjustment"

## Example

**Input:** Daily notes from Mon-Fri with various work log entries, completed tasks, and blockers

**Output:**
```markdown
## Weekly Status - Week of 2026-02-10

### 🎉 Accomplishments

**API Gateway Migration**
- Completed technical spec and reviewed with architecture team
- Implemented authentication middleware with 99.9% uptime
- Reduced API response time by 35% through caching optimization

**Team Onboarding**
- Successfully onboarded 2 new engineers
- Created comprehensive onboarding documentation

### 🔄 In Progress

**API Gateway Migration**
- Database schema migration - 60% complete, on track for Friday
- Load testing environment setup - waiting on DevOps approval

**Q1 Planning**
- Drafting Q1 roadmap - first draft ready, gathering feedback

### 🚧 Blockers & Risks

**Production Access**
- **Impact:** Blocking load testing for API migration
- **Status:** Escalated to DevOps lead, approval expected by EOD Tuesday

**Resource Constraints**
- **Impact:** May delay Q1 feature delivery by 2 weeks
- **Status:** Discussing with PM to adjust timeline or prioritize features

### 📅 Next Week's Focus

- Complete API gateway database migration
- Finalize Q1 roadmap with stakeholder approval
- Begin implementation of authentication service v2

### 📊 Metrics

- API Uptime: 99.9% (↑0.2% from last week)
- P0 Incidents: 0 (↓2 from last week)
- Code Review Turnaround: 4.2 hours avg (↓1.3 hours from last week)
```

## Tips for Better Reports

- **Be specific with outcomes**: Instead of "worked on API", say "reduced API response time by 35%"
- **Quantify when possible**: Use numbers, percentages, time saved
- **Group by project/theme**: Makes it easier to scan and understand
- **Highlight impact**: Connect work to business outcomes
- **Be honest about blockers**: Don't sugarcoat issues
- **Keep it concise**: Leadership wants signal, not noise
- **Use consistent formatting**: Makes it easier for regular readers

## Configuration

Ask the user:
1. **Where to save the report?**
   - Copy to clipboard for pasting into Slack/email
   - Add to today's daily note
   - Create a new file in `40-Resources/status-reports/`

2. **Audience/tone?**
   - Team standup (casual, brief)
   - Manager 1:1 (balanced detail)
   - Leadership update (high-level, outcomes-focused)
   - External stakeholders (formal, client-facing)

## Implementation Notes

- Use Dataview queries or Read tool to access multiple daily notes
- Parse YAML frontmatter to identify projects
- Look for completed checkboxes (`[x]`) vs incomplete (`[ ]`)
- Extract blocker sections consistently
- Maintain priority order (p::1 items first)
- Calculate date ranges based on user input
