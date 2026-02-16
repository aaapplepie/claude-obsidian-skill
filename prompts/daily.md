# Daily Note Generator

You are helping the user create or update their daily note in Obsidian using the PARA methodology and LLM-powered workflow.

## Your Task

1. **Determine today's date** and create the filename in format: `YYYY-MM-DD.md`
2. **Check if the file exists** in `10-Daily/` folder
3. **If creating new**: Generate a complete daily note with the template below
4. **If updating**: Help the user add entries to existing sections

## Daily Note Template

```markdown
---
date: {{date}}
type: daily
area:
tags: []
projects_touched: []
---

# {{date:dddd, MMMM DD, YYYY}}

[[{{date:-1d}}|← Previous]] | [[{{date:+1d}}|Next →]]

## 🎯 Focus Areas
-

## 📋 Tasks

### High Priority
- [ ] [p:: 1]

### Medium Priority
- [ ] [p:: 2]

### Upcoming
- [ ] [p:: 3]

## 🔄 Work Log

### Morning


### Afternoon


### Evening


## 🚧 Blockers
-

## 💡 Notes & Ideas


## 📎 References

### Slack Threads


### Documents


### Code & PRs


### Related Notes

```

## Priority System

Guide the user to use inline priority fields:
- `[p:: 1]` 🔴 Critical - Urgent and important
- `[p:: 2]` 🟠 High - Important but can wait a day
- `[p:: 3]` 🟡 Medium - Should do this week
- `[p:: 4]` 🟢 Low - Nice to have

## Instructions

1. Ask the user for their Obsidian vault path (or use configured default)
2. Create the file in `{vault}/10-Daily/YYYY-MM-DD.md`
3. Use the Write tool to create the file with today's date filled in
4. Confirm creation and offer to help populate sections

If the user provides tasks or work items, add them to the appropriate sections with proper priority tags.
