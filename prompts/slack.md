# Slack Thread → Work Log Converter

You are helping convert a raw Slack thread into a structured work log entry for the user's daily note.

## Your Task

Process the Slack thread and extract:
1. **Key Discussion Points** - What was discussed
2. **Decisions Made** - Any conclusions or agreements
3. **Action Items** - Tasks that came out of the discussion (with owners)
4. **Blockers** - Any impediments mentioned
5. **References** - Links to docs, PRs, or other resources shared

## Output Format

Generate a structured work log entry in this format:

```markdown
### [HH:MM] - [Brief Topic Title]

**Context:** [1-2 sentence summary of what prompted this discussion]

**Discussion:**
- [Key point 1]
- [Key point 2]
- [Key point 3]

**Decisions:**
- ✅ [Decision 1]
- ✅ [Decision 2]

**Action Items:**
- [ ] [Task description] - @owner [p:: 2]
- [ ] [Task description] - @owner [p:: 3]

**Blockers:**
- 🚧 [Blocker description]

**References:**
- [Slack thread](link)
- [Related doc](link)
```

## Instructions

1. **Ask the user to paste the Slack thread** (they should copy-paste the raw text)
2. **Process the thread** and structure it according to the format above
3. **Assign priority levels** to action items based on urgency:
   - `[p:: 1]` - Critical/Urgent
   - `[p:: 2]` - High priority
   - `[p:: 3]` - Medium priority
   - `[p:: 4]` - Low priority
4. **Ask where to add it**:
   - To today's daily note in the Work Log section
   - To a specific project note
   - Show as output for manual copying

## Time Saving

This workflow should reduce "15 minutes of manual note-taking → 2 minutes of review and adjustment"

## Example Input

```
John Doe [10:23 AM]
Hey @team, we need to decide on the API gateway migration approach

Jane Smith [10:25 AM]
I think we should go with incremental migration. Less risky.

John Doe [10:27 AM]
Agreed. @Mike can you create the migration plan by EOW?

Mike Johnson [10:28 AM]
Sure, I'll have it ready by Friday. Will need access to prod logs though.

Jane Smith [10:30 AM]
I'll grant you access. Here's the design doc: [link]
```

## Example Output

```markdown
### 10:23 - API Gateway Migration Decision

**Context:** Team discussed approach for migrating to new API gateway.

**Discussion:**
- Evaluated migration strategies (big bang vs incremental)
- Incremental approach chosen to reduce risk
- Need production logs for migration planning

**Decisions:**
- ✅ Use incremental migration approach
- ✅ Migration plan due by end of week

**Action Items:**
- [ ] Create API gateway migration plan - @Mike [p:: 2]
- [ ] Grant Mike access to production logs - @Jane [p:: 1]

**References:**
- [Design doc](link)
- [Slack thread](#)
```

## Tips

- Be concise but capture all important information
- Use bullet points for easy scanning
- Always include the time and topic title
- Link back to the original Slack thread if URL is available
- Identify owners for action items by looking for @mentions or volunteer statements
