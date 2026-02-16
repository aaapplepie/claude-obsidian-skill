# Obsidian LLM-Powered Note-Taking Skill

A Claude Code skill for managing an LLM-powered Obsidian note-taking system based on the PARA methodology.

## 🎯 Overview

This skill implements the note-taking system described in [Daniel Pickem's blog post](https://danielpickem.com/posts/2026_01_13_obsidian_note_taking_system/), which prioritizes "minimum friction capture" with "maximum LLM leverage for processing."

Instead of manually writing notes, you feed raw inputs (Slack threads, meeting transcripts, scattered thoughts) to Claude, which structures them into your Obsidian vault.

## 📁 PARA Folder Structure

The skill uses the PARA methodology:

```
obsidian-vault/
├── 10-Daily/          # Chronological work logs (time-bound)
├── 20-Projects/       # Active efforts with deadlines (time-bound)
├── 30-Areas/          # Ongoing responsibilities (perpetual)
├── 40-Resources/      # Reference material, meeting notes
├── 80-Templates/      # Note templates
└── 90-Archive/        # Completed projects
```

**Key distinction:**
- **Project**: Has an endpoint (e.g., "Migrate API Gateway")
- **Area**: Perpetual responsibility (e.g., "Maintain CI/CD")

## 🚀 Quick Start

### Installation

1. Clone or copy this skill to `~/.claude/skills/obsidian/`
2. Configure your vault path in Claude Code settings
3. Use the skill commands:

```bash
/obsidian:daily      # Create/open today's daily note
/obsidian:slack      # Convert Slack thread to work log
/obsidian:meeting    # Convert meeting transcript to notes
/obsidian:status     # Generate status report
/obsidian:project    # Create/update project note
```

### Configuration

The skill can be configured with:

- `vault_path`: Path to your Obsidian vault (default: `~/Documents/Obsidian`)
- `use_para`: Enable PARA folder structure (default: `true`)

## 📋 Available Commands

### `/obsidian:daily` - Daily Note

Creates or opens today's daily note with template including:
- 🎯 Focus Areas
- 📋 Tasks (with priority levels)
- 🔄 Work Log
- 🚧 Blockers
- 💡 Notes & Ideas
- 📎 References

**Priority System:**
- `[p:: 1]` 🔴 Critical - Urgent and important
- `[p:: 2]` 🟠 High - Important, can wait a day
- `[p:: 3]` 🟡 Medium - Should do this week
- `[p:: 4]` 🟢 Low - Nice to have

**Time saved:** Instant note creation with proper structure

---

### `/obsidian:slack` - Slack Thread Converter

Converts raw Slack conversations into structured work log entries.

**Input:** Copy-pasted Slack thread

**Output:** Structured entry with:
- Context summary
- Discussion points
- Decisions made
- Action items (with owners and priorities)
- Blockers
- References

**Time saved:** 15 minutes → 2 minutes

**Example:**
```
Paste this:
---
John [10:23]: We need to decide on API migration
Jane [10:25]: Let's go incremental
John [10:27]: @Mike create migration plan by Friday?
Mike [10:28]: Sure, need prod access though
---

Get this:
---
### 10:23 - API Migration Decision

**Context:** Team discussed API migration approach

**Decisions:**
- ✅ Use incremental migration approach

**Action Items:**
- [ ] Create migration plan - @Mike [p:: 2]
- [ ] Grant prod access - @Jane [p:: 1]
```

---

### `/obsidian:meeting` - Meeting Transcript Processor

Converts meeting transcripts into structured notes AND task entries.

**Input:** Raw transcript (from Teams, Otter.ai, Zoom, or manual notes)

**Output 1:** Comprehensive meeting note with:
- Executive summary
- Attendees list
- Discussion points
- Decisions table
- Action items
- Open questions
- Next steps

**Output 2:** Task entries for your daily note

**Time saved:** 30 minutes → 5 minutes

---

### `/obsidian:status` - Status Report Generator

Generates leadership-ready status reports from your daily notes.

**Types:**
- **Daily Standup** (yesterday/today/blockers)
- **Weekly Status** (accomplishments/in-progress/blockers/next week)

**Input:** Date range (yesterday, this week, last 7 days, custom range)

**Output:** Formatted status report ready to copy-paste into Slack/email

**Time saved:**
- Daily standup: 2 minutes → 30 seconds
- Weekly status: 45 minutes → 5 minutes

---

### `/obsidian:project` - Project Note Manager

Creates or updates project notes with full tracking.

**Features:**
- YAML frontmatter with status, priority, dates, stakeholders
- Success criteria and key results
- Health indicators (🟢/🟡/🔴)
- Risk and blocker tracking
- Team and stakeholder management
- Timeline and milestone tracking
- Bidirectional links to daily notes

**Health Indicators:**
- 🟢 Green: On track
- 🟡 Yellow: At risk
- 🔴 Red: Blocked

---

## 🔗 Linking Strategy

The system creates a knowledge graph through strategic linking:

1. **Daily → Project:** `projects_touched: [[Project Name]]` in frontmatter
2. **Project → Daily:** Project notes reference daily notes by date
3. **Meeting Notes → Projects:** Link meeting notes to relevant projects
4. **Resources → Source:** Link resources back to originating notes

Use Obsidian's Graph View to visualize connections.

## 🔌 Required Obsidian Plugins

For full functionality, install these plugins:

| Plugin | Purpose |
|--------|---------|
| [Templater](https://github.com/SilentVoid13/Templater) | Date variables and date math |
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | Task aggregation queries |
| [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) | Visual daily note navigation |
| [Periodic Notes](https://github.com/liamcain/obsidian-periodic-notes) | Auto-create daily notes |
| [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | Enhanced checkbox handling |

## 💡 Daily Workflow

### Morning (~5 min)
1. Open today's daily note (auto-created by Periodic Notes)
2. Review carryover tasks from yesterday
3. Set 3 focus areas for the day

### During Day
- Log work continuously in Work Log section
- Add tasks with priority tags as they come up
- Paste Slack threads and run `/obsidian:slack` to structure them
- Link to relevant projects in frontmatter

### End of Day (~5 min)
1. Mark completed tasks with `[x]`
2. Review and update blockers
3. Run `/obsidian:status` to generate standup for tomorrow

### Weekly (~15 min)
1. Run `/obsidian:status` for weekly update
2. Update project notes with progress
3. Review aggregated task list in `30-Areas/tasks.md`

## 🎨 Customization

### Modify Templates

Edit the prompt files in `prompts/` to customize output format:
- `prompts/daily.md` - Daily note template
- `prompts/slack.md` - Slack thread formatting
- `prompts/meeting.md` - Meeting note structure
- `prompts/status.md` - Status report format
- `prompts/project.md` - Project note template

### Adjust Folder Structure

If not using PARA or using different folder names:
1. Set `use_para: false` in configuration
2. Edit prompt files to reference your folder structure

## 🧠 LLM Philosophy

**Core Principle:** "Don't write, process"

1. **Capture raw inputs** with zero friction
   - Copy-paste Slack threads
   - Dump meeting transcripts
   - Brain-dump scattered thoughts

2. **Let Claude structure it** into searchable, linked notes
   - Extract action items
   - Identify decisions
   - Create proper formatting
   - Add priority tags
   - Generate summaries

3. **Review and adjust** (not write from scratch)
   - Verify accuracy
   - Add context if needed
   - Adjust priorities

This workflow reduces note-taking time by 80-90% while maintaining comprehensive documentation.

## 🚀 Advanced Features

### Task Aggregation with Dataview

Create `30-Areas/tasks.md` with this Dataview query to aggregate all incomplete tasks:

```dataview
TASK
FROM "10-Daily"
WHERE !completed
SORT file.day DESC
```

### Cursor Integration

Open your vault as a Cursor workspace:
```bash
cursor ~/path/to/obsidian-vault
```

Claude can then read across all notes for context when generating status reports or answering questions about your work history.

### Future Enhancements

Potential additions:
- MCP server for direct Obsidian vault operations
- AI meeting bot integration (join Teams, transcribe, respond)
- Automated daily note creation
- Smart task prioritization based on deadlines and dependencies
- Weekly review automation

## 📚 Resources

- [Original blog post by Daniel Pickem](https://danielpickem.com/posts/2026_01_13_obsidian_note_taking_system/)
- [PARA Method by Tiago Forte](https://fortelabs.com/blog/para/)
- [Obsidian Documentation](https://help.obsidian.md/)
- [Claude Agent SDK](https://skill.sh)

## 🤝 Contributing

Contributions welcome! Some ideas:
- Additional workflow prompts (design proposals, incident reports, etc.)
- Integration with other tools (Notion, Roam, etc.)
- MCP server implementation
- Enhanced templates
- Improved date handling and navigation

## 📄 License

MIT License - Feel free to adapt to your needs

## 🙏 Credits

System design based on [Daniel Pickem's LLM-powered Obsidian system](https://danielpickem.com/posts/2026_01_13_obsidian_note_taking_system/).

Skill implementation for Claude Code by Claude (Anthropic).

---

**Happy note-taking! 📝✨**

*Remember: The best note-taking system is the one you actually use. Start simple, iterate based on what works for you.*
