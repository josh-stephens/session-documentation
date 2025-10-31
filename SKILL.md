---
name: session-documentation
description: Document Claude Code sessions for future reference using technical-writer subagent. Use when user mentions running low on context, wants to preserve work, asks to document/summarize the session, or before ending long sessions. Creates permanent markdown artifacts that future Claude sessions can read.
license: MIT
allowed-tools: Task, Read, Bash
metadata:
  version: "1.0.0"
  author: "Josh"
  category: "documentation"
  updated: "2025-10-31"
  keywords: "documentation, session summary, context management, technical-writer, knowledge preservation"
---

# Session Documentation

## Overview

Proactively document Claude Code sessions to create permanent, readable summaries that preserve work and enable future sessions to pick up where you left off. Uses the technical-writer subagent to create comprehensive markdown documentation.

## When to Use

**Proactively activate when:**
- User mentions "running low on context", "out of context", "context limit"
- User says "document this", "summarize our work", "save this session"
- Long session (>50 messages) with significant work
- Before ending complex multi-task sessions
- User asks "can we preserve this?"

**Better than `/compact` when:**
- Work should be preserved for future reference
- Multiple people might need to understand the work
- Technical decisions or discoveries were made
- File structure or architecture was created
- Need audit trail of what was done

## Quick Usage

### Invoke Technical-Writer Subagent

```
Use Task tool with:
- subagent_type: "documentation-generator:technical-writer"
- prompt: Detailed instructions for what to document
- description: "Create session summary document"
```

### What to Document

**Always include:**
- Major accomplishments (what was built/fixed/configured)
- Key technical decisions and why
- File locations and structure
- Important discoveries or learnings
- Next steps or TODO items

**Session-specific:**
- **Infrastructure work**: Commands run, services configured, network topology
- **Coding sessions**: Architecture patterns, file structure, key functions
- **Debugging**: What was tried, what worked, root cause
- **Planning**: Decisions made, options considered, trade-offs

See **reference.md** for detailed templates.

## Standard Invocation Pattern

```
Use the technical-writer subagent to create a session summary:

1. Analyze current conversation for:
   - Major accomplishments
   - Technical decisions
   - File structure changes
   - Key discoveries
   - Next steps

2. Invoke subagent:
   Task(
     subagent_type="documentation-generator:technical-writer",
     description="Create session summary",
     prompt="Create comprehensive session summary at [PATH]/SESSION-SUMMARY.md

     Include:
     - What was accomplished
     - File locations and structure
     - Technical discoveries
     - Key commands and patterns
     - Next steps

     [Additional context-specific details]"
   )

3. Confirm location when complete
```

## File Naming

**Default:** `SESSION-SUMMARY.md` in current working directory

**For specific topics:**
- `SESSION-INFRASTRUCTURE-2025-10-31.md`
- `SESSION-SKILLS-SETUP.md`
- `SESSION-DEBUGGING-PLEX.md`

**For ongoing projects:**
- `WORK-LOG.md` (append to existing)
- `CHANGELOG.md` (for versioned changes)

## Output Format

Standard structure (customize per session type):

```markdown
# Session Summary: [Topic]

## Overview
Brief 2-3 sentence summary

## What Was Accomplished
- Bullet list of major items

## Technical Decisions
- Decision made and rationale

## File Structure
```
directory/
├── file1
└── file2
```

## Key Commands
```bash
command examples
```

## Discoveries / Learnings
- Important findings

## Next Steps
- [ ] TODO items

## Quick Reference
Common operations for this work
```

See **examples.md** for full sample outputs.

## Advantages Over /compact

| Feature | /compact | Session Documentation |
|---------|----------|----------------------|
| **Persistence** | Ephemeral (conversation only) | Permanent file |
| **Audience** | Claude only | Humans + future Claude sessions |
| **Detail level** | Minimal (token-efficient) | Comprehensive |
| **Format** | Plain text summary | Formatted markdown with code blocks |
| **Use case** | Continue current conversation | Preserve for future reference |
| **Discoverability** | Lost when conversation ends | Permanent project artifact |

## Integration with Other Tools

**With /compact:**
- Use session documentation *first* to save work
- Then use /compact to continue current conversation

**With git:**
- Commit SESSION-SUMMARY.md with related changes
- Provides context for future code archaeology

**With skills:**
- Document skill creation and design decisions
- Future sessions can read summaries to understand skill purpose

## Best Practices

1. **Invoke proactively** - Don't wait for user to ask when context is low
2. **Be comprehensive** - Future readers don't have conversation context
3. **Include commands** - Exact commands with full paths for reproducibility
4. **Link files** - Use absolute paths or relative from project root
5. **Note context** - Why decisions were made, not just what was done
6. **Format well** - Use code blocks, headers, bullets for scannability
7. **Add quick reference** - Most common operations at the end

## When NOT to Use

- Simple clarifying questions or quick lookups
- User explicitly wants `/compact` for token reduction
- No significant work or decisions were made
- Routine operations already well-documented elsewhere

## Related Resources

- **reference.md** - Detailed templates for different session types
- **examples.md** - Sample session summaries
- [Technical Writer Agent](documentation-generator:technical-writer) - The subagent that creates summaries
- `/compact` command - For ephemeral context reduction
- `/document-session` slash command - Quick invocation of this skill

---

For detailed templates and examples, see:
- **reference.md** - Templates by session type
- **examples.md** - Complete sample summaries
