# Session Documentation - Templates Reference

Detailed templates for documenting different types of Claude Code sessions.

## Table of Contents

- [Infrastructure & DevOps Sessions](#infrastructure--devops-sessions)
- [Skills Creation Sessions](#skills-creation-sessions)
- [Coding & Development Sessions](#coding--development-sessions)
- [Debugging Sessions](#debugging-sessions)
- [Planning & Architecture Sessions](#planning--architecture-sessions)
- [Configuration & Setup Sessions](#configuration--setup-sessions)

---

## Infrastructure & DevOps Sessions

**Use for:** SSH setup, server configuration, network setup, service deployment

```markdown
# Session Summary: [Infrastructure Topic]

**Date:** YYYY-MM-DD
**Duration:** ~X hours
**Focus:** Brief description

## Overview

2-3 sentence summary of what infrastructure was set up or configured.

## What Was Accomplished

- [ ] Item 1 with specific details
- [ ] Item 2 with IP addresses/hostnames
- [ ] Item 3 with service names

## Infrastructure Changes

### Network Topology
```
[Diagram or description of network layout]
Device A (IP) ←→ Device B (IP)
     ↓
Service/Port
```

### Services Configured

| Service | Host | Port | Status | Notes |
|---------|------|------|--------|-------|
| ssh | device-name | 22 | ✅ Working | Details |
| nginx | server | 80 | ⚠️ Pending | Todo |

### Files Modified/Created

```
/path/to/files/
├── config-file (created)
├── service-file (modified)
└── backup/ (created)
```

## Key Commands

```bash
# SSH connection
ssh user@host

# Service management
systemctl status service-name
systemctl restart service-name

# Configuration test
curl -I http://service-url
```

## Technical Decisions

**Decision 1:** [What was decided]
- **Rationale:** Why this approach
- **Alternatives considered:** Other options
- **Trade-offs:** Pros/cons

## Key Discoveries

- **Discovery 1:** Finding and its implications
- **Discovery 2:** Unexpected behavior or limitation
- **Discovery 3:** Best practice learned

## Troubleshooting Notes

**Problem:** Description of issue encountered
**Solution:** How it was resolved
**Root cause:** Why it happened
**Prevention:** How to avoid in future

## Next Steps

- [ ] Complete remaining configuration
- [ ] Test failover scenarios
- [ ] Document additional edge cases
- [ ] Set up monitoring

## Quick Reference

```bash
# Most common operations
command-1
command-2
command-3
```

## Related Documentation

- [Link to related skill](path)
- [Link to config file](path)
- [External documentation](url)

---

*Session documented: YYYY-MM-DD*
```

---

## Skills Creation Sessions

**Use for:** Creating or improving Claude Code skills

```markdown
# Session Summary: Skills Development

**Date:** YYYY-MM-DD
**Focus:** Creating [skill-name] skill

## Overview

Summary of what skills were created, improved, or refactored.

## Skills Created/Modified

### Skill 1: [skill-name]

**Location:** `~/.claude/skills/skill-name/`

**Purpose:** What this skill does

**Structure:**
```
skill-name/
├── SKILL.md (XXX lines)
├── reference.md (XXX lines)
└── examples.md (XXX lines)
```

**Activation triggers:** Keywords that activate this skill

**Key features:**
- Feature 1
- Feature 2
- Feature 3

### Skill 2: [another-skill]

[Same structure as above]

## Design Patterns Applied

**Progressive Disclosure:**
- Lean SKILL.md (core concepts only)
- reference.md for detailed commands
- examples.md for workflows

**Cross-referencing:**
- Links between related skills
- Links to documentation
- Integration examples

## Technical Decisions

**Pattern:** Progressive disclosure vs monolithic
**Rationale:** Better token efficiency, follows Anthropic spec
**Result:** 500-line skills split to 100/200/200

## File Structure

```
~/.claude/skills/
├── skill-1/
│   ├── SKILL.md
│   ├── reference.md
│   └── examples.md
├── skill-2/
│   └── SKILL.md
└── symlinks/ (if any)
```

## Key Learnings

- Learning about skill activation
- Insight about YAML frontmatter
- Best practice discovered

## Testing Results

**Skill activation tested:**
- ✅ Activates on keyword X
- ✅ Loads reference.md when needed
- ⚠️ Edge case: behavior when Y

## Next Steps

- [ ] Test skills in different project types
- [ ] Add more examples
- [ ] Create related skills for X
- [ ] Document integration patterns

## Related Resources

- [Anthropic Skills Specification](https://docs.claude.com/skills)
- [Example Skills Repo](https://github.com/anthropics/skills)
- [User CLAUDE.md](~/.claude/CLAUDE.md)

---

*Skills documented: YYYY-MM-DD*
```

---

## Coding & Development Sessions

**Use for:** Building features, refactoring code, implementing APIs

```markdown
# Session Summary: [Feature/Component Name]

**Date:** YYYY-MM-DD
**Language/Framework:** [Tech stack]

## Overview

What was built and why.

## What Was Implemented

- [ ] Feature/component 1
- [ ] Feature/component 2
- [ ] Tests
- [ ] Documentation

## Architecture

**Pattern used:** [MVC/microservices/etc]

**Key components:**
```
project/
├── src/
│   ├── component-a/
│   │   ├── index.ts
│   │   └── types.ts
│   └── component-b/
```

**Data flow:**
```
User → API → Service Layer → Database
```

## Key Functions/Classes

### Function: `functionName()`

**Location:** `src/path/file.ts:123`
**Purpose:** What it does
**Parameters:** Types and meanings
**Returns:** Return type and meaning

### Class: `ClassName`

**Location:** `src/path/file.ts:456`
**Purpose:** Responsibility
**Key methods:** Method list with brief descriptions

## Technical Decisions

**Decision:** Use X instead of Y
**Rationale:** Performance/maintainability/compatibility
**Trade-offs:** What we gained vs what we gave up

## Dependencies Added

```json
{
  "package-name": "^1.2.3",  // Why we added this
  "other-package": "^4.5.6"   // Another reason
}
```

## Testing

**Test coverage:**
- Unit tests: XX%
- Integration tests: X scenarios
- Edge cases covered: List

**How to run tests:**
```bash
npm test
npm run test:integration
```

## Next Steps

- [ ] Add error handling for edge case X
- [ ] Optimize query performance
- [ ] Add logging
- [ ] Write API documentation

## Quick Reference

```typescript
// Common usage example
import { Thing } from './path';

const result = doThing(param);
```

---

*Feature implemented: YYYY-MM-DD*
```

---

## Debugging Sessions

**Use for:** Troubleshooting bugs, performance issues, unexpected behavior

```markdown
# Session Summary: Debugging [Component/Issue]

**Date:** YYYY-MM-DD
**Issue:** Brief description of the problem

## Problem Statement

**Symptom:** What the user experienced
**Expected behavior:** What should happen
**Actual behavior:** What actually happened
**Reproduction steps:**
1. Step 1
2. Step 2
3. Observe problem

## Investigation Process

### Attempt 1: [Hypothesis]
**Theory:** What we thought the problem was
**Test:** How we tested it
**Result:** ❌ Didn't work / ✅ Worked
**Learning:** What this told us

### Attempt 2: [Another hypothesis]
**Theory:** ...
**Test:** ...
**Result:** ...
**Learning:** ...

### Attempt 3: [Solution]
**Theory:** ...
**Test:** ...
**Result:** ✅ This fixed it!

## Root Cause

**What was wrong:** Detailed explanation of the bug
**Why it happened:** Underlying cause
**Why we didn't catch it:** Testing gap or edge case

## Solution Implemented

**File(s) changed:**
- `path/to/file.ts:123` - Changed X to Y
- `path/to/file2.ts:456` - Added error handling

**Code changes:**
```typescript
// Before
const broken = doThingWrong();

// After
const fixed = doThingRight();
```

## Prevention

**How to avoid this in future:**
- Add test case for edge condition X
- Add validation for input Y
- Document assumption Z

**Tests added:**
```typescript
test('should handle edge case X', () => {
  // Test code
});
```

## Verification

**How to verify fix:**
```bash
# Test command
npm test

# Manual verification
curl http://localhost:3000/endpoint
```

## Lessons Learned

- Always check assumption X
- Error Y can be caused by Z (not obvious)
- Tool A is better than tool B for debugging C

## Related Issues

- Similar bug: [link to issue]
- Documentation gap: [link to docs]

---

*Bug fixed: YYYY-MM-DD*
```

---

## Planning & Architecture Sessions

**Use for:** System design, architecture decisions, project planning

```markdown
# Session Summary: Planning [Project/Feature]

**Date:** YYYY-MM-DD
**Scope:** High-level description

## Goals

**Primary objective:** Main goal
**Secondary objectives:**
- Goal 2
- Goal 3

**Success criteria:**
- Measurable outcome 1
- Measurable outcome 2

## Requirements

**Functional:**
- Must have feature X
- Must support Y users
- Must handle Z requests/sec

**Non-functional:**
- Performance: Response time < Xms
- Scalability: Support up to Y concurrent users
- Reliability: 99.9% uptime

## Architecture Design

**Approach:** [Monolith/Microservices/Serverless/etc]

**Components:**
```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
┌──────▼──────┐
│  API Layer  │
└──────┬──────┘
       │
┌──────▼──────┐     ┌─────────┐
│  Services   │────▶│Database │
└─────────────┘     └─────────┘
```

**Technology choices:**
| Component | Technology | Rationale |
|-----------|------------|-----------|
| Frontend | React | Reason |
| Backend | Node.js | Reason |
| Database | PostgreSQL | Reason |

## Options Considered

### Option A: [Approach name]
**Pros:**
- Advantage 1
- Advantage 2

**Cons:**
- Disadvantage 1
- Disadvantage 2

**Verdict:** ❌ Not chosen / ✅ Chosen

### Option B: [Another approach]
[Same structure]

### Option C: [Third approach]
[Same structure]

## Decisions Made

**Decision 1:** We will use X
**Rationale:** Because Y and Z
**Trade-offs:** We gain A but lose B
**Reversibility:** Can change later with cost C

## Implementation Plan

**Phase 1:** MVP (Week 1-2)
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

**Phase 2:** Enhancement (Week 3-4)
- [ ] Task 4
- [ ] Task 5

**Phase 3:** Polish (Week 5)
- [ ] Task 6
- [ ] Task 7

## Risks & Mitigation

**Risk 1:** Description of risk
**Likelihood:** High/Medium/Low
**Impact:** High/Medium/Low
**Mitigation:** How to address

## Open Questions

- [ ] Question 1 - needs research
- [ ] Question 2 - needs stakeholder input
- [ ] Question 3 - needs prototyping

## Next Steps

- [ ] Create project structure
- [ ] Set up development environment
- [ ] Begin Phase 1 implementation

---

*Planning completed: YYYY-MM-DD*
```

---

## Configuration & Setup Sessions

**Use for:** Development environment setup, tool configuration, dotfiles

```markdown
# Session Summary: [Tool/Environment] Setup

**Date:** YYYY-MM-DD
**System:** OS, hardware specs

## Overview

What was set up or configured and why.

## What Was Configured

- [ ] Tool/service 1
- [ ] Tool/service 2
- [ ] Integration 3

## Installation Steps

**1. Install [Tool Name]**
```bash
# Installation command
sudo apt-get install tool-name

# Verify installation
tool-name --version
```

**2. Configure [Tool Name]**

**Config file location:** `/path/to/config`

**Key settings:**
```yaml
setting1: value1
setting2: value2
```

**3. Set up integrations**

[Steps for integrations]

## Configuration Files

```
~/.config/
├── tool1/
│   └── config.yaml
├── tool2/
│   └── settings.json
└── .toolrc
```

**Key configuration changes:**
- Changed X from default Y to Z
- Enabled feature A for reason B
- Disabled feature C because D

## Environment Variables

```bash
# Added to ~/.bashrc
export TOOL_VAR="value"
export PATH="$PATH:/new/path"
```

## Integrations

**Tool A ←→ Tool B**
- How they integrate
- Configuration required
- Test command: `...`

## Verification

**Test commands:**
```bash
# Test 1: Basic functionality
command1

# Test 2: Integration
command2

# Test 3: Edge case
command3
```

**Expected output:**
```
Success message or output
```

## Troubleshooting

**Common issues:**

**Issue 1:** Permission denied
**Solution:** Run with sudo or fix permissions
**Command:** `chmod +x file`

**Issue 2:** [Another common problem]
**Solution:** [How to fix]

## Backup & Restore

**Backup configuration:**
```bash
tar -czf config-backup.tar.gz ~/.config/tool
```

**Restore configuration:**
```bash
tar -xzf config-backup.tar.gz -C ~/
```

## Next Steps

- [ ] Configure additional plugins
- [ ] Set up automated backups
- [ ] Document team-specific settings

## Quick Reference

```bash
# Start service
tool start

# Check status
tool status

# View logs
tool logs
```

---

*Configuration completed: YYYY-MM-DD*
```

---

## General Template (Any Session Type)

When session doesn't fit above categories:

```markdown
# Session Summary: [Topic]

**Date:** YYYY-MM-DD

## Overview

Brief summary of what was done.

## Accomplishments

- Major item 1
- Major item 2
- Major item 3

## Details

### Section 1

Content...

### Section 2

Content...

## Key Takeaways

- Learning 1
- Learning 2
- Learning 3

## Next Steps

- [ ] Action item 1
- [ ] Action item 2

## Quick Reference

Common commands or operations for this work.

---

*Session documented: YYYY-MM-DD*
```

---

## Template Selection Guide

| Session Type | Use Template | Key Sections |
|--------------|--------------|--------------|
| SSH setup, server config | Infrastructure | Commands, Network Topology, Services |
| Creating skills | Skills Creation | File Structure, Patterns, Testing |
| Building features | Coding & Development | Architecture, Functions, Dependencies |
| Fixing bugs | Debugging | Investigation Process, Root Cause, Solution |
| Designing systems | Planning & Architecture | Requirements, Options, Decisions |
| Tool setup | Configuration & Setup | Installation, Config Files, Verification |
| Mixed/Other | General Template | Flexible sections |

---

*See examples.md for complete filled-in examples of each template*
