# Document Session

Create a comprehensive session summary document to preserve work and enable future sessions to pick up where we left off.

## Instructions

Use the technical-writer subagent to create a permanent markdown summary of this session:

1. **Analyze the current conversation** for:
   - Major accomplishments and deliverables
   - Technical decisions and rationale
   - File structure changes and locations
   - Key discoveries and learnings
   - Troubleshooting notes and solutions
   - Next steps and TODO items

2. **Select appropriate template** based on session type:
   - Infrastructure & DevOps: SSH setup, server config, network setup
   - Skills Creation: Creating or improving Claude Code skills
   - Coding & Development: Building features, implementing APIs
   - Debugging: Troubleshooting bugs, performance issues
   - Planning & Architecture: System design, architecture decisions
   - Configuration & Setup: Development environment, tool configuration

3. **Invoke the technical-writer subagent**:

```
Use Task tool with:
  subagent_type: "documentation-generator:technical-writer"
  description: "Create session summary document"
  prompt: "Create a comprehensive session summary document following the session-documentation skill templates.

  Session type: [Infrastructure|Skills|Coding|Debugging|Planning|Configuration]

  Location: [Specify path, default: ./SESSION-SUMMARY.md]

  Include:
  - Overview: 2-3 sentence summary of session
  - What was accomplished: Bulleted list of major items
  - Technical decisions: Key decisions with rationale
  - File structure: Tree showing files created/modified
  - Key commands: Bash/code examples for reference
  - Discoveries/learnings: Important findings
  - Troubleshooting: Problems encountered and solutions
  - Next steps: TODO items for future work
  - Quick reference: Most common operations

  Use the templates from ~/.claude/skills/session-documentation/reference.md as a guide.
  See ~/.claude/skills/session-documentation/examples.md for complete examples.

  Format as markdown with proper code blocks, headers, and bullets for scannability."
```

4. **Confirm completion** by telling the user where the summary was created.

## Default Filename

- `SESSION-SUMMARY.md` in current working directory
- Or specify custom name: `SESSION-[TOPIC]-[DATE].md`

## When to Use

- Running low on context (>50-75% token usage)
- Completing complex multi-task sessions
- Before ending work on significant features
- When preservation of technical decisions is important
- Before switching to different project/task

## Related

- Skill: ~/.claude/skills/session-documentation/SKILL.md
- Templates: ~/.claude/skills/session-documentation/reference.md
- Examples: ~/.claude/skills/session-documentation/examples.md
