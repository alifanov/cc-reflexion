---
description: Analyze recent sessions and propose improvements to CLAUDE.md, skills, and subagents
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
---

## Arguments
- `--days N`: Analyze sessions from last N days (default: 14)
- `--dry-run`: Show findings without writing anything

## Context
- Current project: !`pwd`
- Project CLAUDE.md: @CLAUDE.md
- Global CLAUDE.md: @~/.claude/CLAUDE.md
- Existing project skills: !`ls .claude/commands/*.md 2>/dev/null | xargs -I{} basename {} .md | tr '\n' ' '`
- Existing global skills: !`ls ~/.claude/commands/*.md 2>/dev/null | xargs -I{} basename {} .md | tr '\n' ' '`
- Existing project agents: !`ls .claude/agents/*.md 2>/dev/null | xargs -I{} basename {} .md | tr '\n' ' '`
- Existing global agents: !`ls ~/.claude/agents/*.md 2>/dev/null | xargs -I{} basename {} .md | tr '\n' ' '`

## Your Task

**Scope: current project only.** Only scan sessions from the project directory shown in "Current project" above. Never scan sessions from other projects.

Scan session history directly. Find three types of improvements, then offer to create them.

---

### Step 1: Find session files for the current project

**1a. Find the project session folder:**

```bash
ls ~/.claude/projects/ | grep -i "$(basename $(pwd) | tr '_' '-')"
```
If no match:
```bash
ls ~/.claude/projects/ | grep -i "$(basename $(pwd))"
```

If still no match, report "No session history found for this project" and exit.

**1b. List recent session files (non-agent, by recency):**
```bash
ls -lt ~/.claude/projects/[PROJECT_FOLDER]/*.jsonl 2>/dev/null | grep -v '/agent-'
```

Apply `--days N` filter by checking file mtime. Default: 14 days.

---

### Step 2: Extract signals

For each session file, run this inline parser to pre-filter signal lines before analysis. Replace `SESSION_FILE` with the actual path:

```bash
python3 - SESSION_FILE << 'PYEOF'
import json, sys
from pathlib import Path

path = Path(sys.argv[1])
out = {'corrections': [], 'rejections': [], 'agent_calls': [], 'retry_tools': []}
prev_tool = None

for line in path.read_text(errors='replace').splitlines():
    if not line.strip():
        continue
    try:
        e = json.loads(line)
    except Exception:
        continue
    if e.get('isMeta'):
        continue
    t = e.get('type')
    content = e.get('message', {}).get('content', [])
    if not isinstance(content, list):
        continue
    if t == 'user':
        for item in content:
            if not isinstance(item, dict):
                continue
            if item.get('type') == 'text':
                text = item.get('text', '').strip()
                if text:
                    out['corrections'].append(text)
            if item.get('type') == 'tool_result' and item.get('is_error'):
                c = item.get('content', '')
                if isinstance(c, list):
                    c = ' '.join(x.get('text', '') for x in c if isinstance(x, dict))
                if c:
                    out['rejections'].append(c)
    elif t == 'assistant':
        for item in content:
            if not isinstance(item, dict):
                continue
            if item.get('type') == 'tool_use':
                name = item.get('name', '')
                if name == 'Agent':
                    inp = item.get('input', {})
                    desc = inp.get('description') or inp.get('prompt', '')[:120]
                    if desc:
                        out['agent_calls'].append(desc)
                if name == prev_tool:
                    out['retry_tools'].append(name)
                prev_tool = name

print(json.dumps(out, ensure_ascii=False, indent=2))
PYEOF
```

This outputs structured JSON with four signal types. Analyze the output semantically:

- **`corrections`** — all user messages; look for: "no, use X", "don't do Y", "actually", "that's wrong", "remember:", "always/never X"
- **`rejections`** — tool rejections; always high-confidence corrections, always include
- **`agent_calls`** — Agent invocations; group by semantic similarity across sessions
- **`retry_tools`** — tools that were called twice in a row (retry loop signal)

Also look for **decision pivots**: user messages that clearly redirect after several tool calls ("forget that", "start over", "actually let's do X").

---

### Step 3: Categorize findings

**Think semantically, not with regex.** For every finding, identify the root cause:

| Root cause | Maps to |
|---|---|
| User correction / preference / guardrail | CLAUDE.md |
| Tool failure or retry loop | CLAUDE.md (missing context) or Skill (missing workflow) |
| Decision pivot after wrong initial approach | CLAUDE.md (missing context to start right) |
| Recurring multi-step workflow (2+ sessions) | Skill |
| Repeated Agent delegation (2+ times, same category) | Subagent |

**CLAUDE.md target:**
- Model names, general "always/never" patterns → **global** (`~/.claude/CLAUDE.md`)
- Project paths, specific tools, DB names → **project** (`./CLAUDE.md`)
- "Don't X unless asked" constraints → **global guardrail**

Skip anything already covered in existing CLAUDE.md files (loaded in Context above).
Skip skill/subagent candidates already in existing skills/agents.

---

### Step 4: Present unified summary

```
════════════════════════════════════════════════════════════
REFLECT — [N] sessions · [M] days · [K] findings
════════════════════════════════════════════════════════════

CLAUDE.MD  ([X] items)
────────────────────────────────────────────────────────────
  #1  [global]            Use uv for Python package management
                          why: user correction (3 sessions)
  #2  [project]           Load .env before running scripts
                          why: tool failure — env vars undefined (repeated)
  #3  [global·guardrail]  Don't add docstrings unless asked
                          why: tool rejection with explicit feedback

SKILLS  ([Y] candidates)
────────────────────────────────────────────────────────────
  #4  /deploy-check    "check deploy / verify prod"
                       why: recurring workflow, 4+ tool calls (3 sessions)

SUBAGENTS  ([Z] candidates)
────────────────────────────────────────────────────────────
  #5  security-reviewer   security code review tasks
                          why: Agent delegated 4× with similar prompts

════════════════════════════════════════════════════════════
```

Omit any category with 0 findings. If `--dry-run`, exit here.

Use AskUserQuestion with multiSelect to let the user choose what to apply.

---

### Step 5: Apply selected items

#### CLAUDE.md items

Read the target file, then Edit to insert under the appropriate section (create if missing):

- `## LLM / Model Preferences` — model names, versions
- `## Tool Usage` — APIs, MCP tools
- `## Project Conventions` — coding style, patterns
- `## Guardrails` — "don't do X" constraints
- `## Environment` — venv, .env, paths

Format: single bullet, imperative, concise. Example: `- Use uv instead of pip for Python projects`

#### Skill files

Create `.claude/commands/<name>.md` (project) or `~/.claude/commands/<name>.md` (global).

```markdown
---
description: [one-line description]
allowed-tools: [tools observed in the workflow]
---

## Context
[relevant project context if needed]

## Your Task

[What this skill does, derived from the observed pattern]

### Steps
1. [Step inferred from session observations]
2. ...

### Guardrails
[Any corrections observed during this workflow]

---
*Generated by /reflect from [N] session patterns*
```

#### Subagent files

Create `.claude/agents/<name>.md` (project) or `~/.claude/agents/<name>.md` (global).

```markdown
---
description: [one-line description]
tools: [tools this agent needs]
---

[What this agent specializes in, derived from observed usage]

## Focus
[Specific focus area, inferred from Agent invocations]

## Key Instructions
- [Instruction from observed usage pattern]
- ...

---
*Generated by /reflect from [N] Agent invocations*
```

---

### Step 6: Confirm

```
════════════════════════════════════════════════════════════
DONE — [N] items applied
════════════════════════════════════════════════════════════
  ✓ ~/.claude/CLAUDE.md       +2 entries  ([X] lines total)
  ✓ ./CLAUDE.md               +1 entry    ([Y] lines total)
  ✓ .claude/commands/         deploy-check.md
  ✓ .claude/agents/           security-reviewer.md
  — Skipped: [K]
════════════════════════════════════════════════════════════
```

If any modified CLAUDE.md exceeds 150 lines, warn:
```
⚠️  ~/.claude/CLAUDE.md is [N] lines — consider splitting into ~/.claude/rules/ files.
```
