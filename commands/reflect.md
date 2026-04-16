---
description: Analyze recent sessions and propose improvements to CLAUDE.md, skills, and subagents
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion, TodoWrite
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

Scan session history directly (no queue, no hooks). Find three types of improvements, then offer to create them.

---

### Step 1: Initialize task tracking

Use TodoWrite with tasks:
1. "Find session files"
2. "Extract signals from sessions"
3. "Categorize: CLAUDE.md / Skills / Subagents"
4. "Present unified summary"
5. "Apply approved items"

---

### Step 2: Find session files for the current project

**ONLY** scan the session folder that corresponds to the "Current project" path above. Do not read sessions from any other project folder.

**2a. Find the project session folder:**

Run these separately (do NOT combine into a compound command):
```bash
ls ~/.claude/projects/ | grep -i "$(basename $(pwd) | tr '_' '-')"
```
If no match, try without the transform:
```bash
ls ~/.claude/projects/ | grep -i "$(basename $(pwd))"
```

If still no match, report "No session history found for this project" and exit.

**2b. List recent session files (non-agent, by recency):**
```bash
ls -lt ~/.claude/projects/[PROJECT_FOLDER]/*.jsonl 2>/dev/null | grep -v '/agent-'
```

Apply `--days N` filter by checking file mtime. Default: 14 days.

---

### Step 3: Extract signals

For each session file, extract using Python utilities from `/Users/vampire/code/cc-reflexion/scripts/`:

**User messages (corrections, preferences):**
```bash
python3 /Users/vampire/code/cc-reflexion/scripts/extract_session_learnings.py SESSION_FILE
```

**Tool rejections (high-confidence corrections):**
```bash
python3 /Users/vampire/code/cc-reflexion/scripts/extract_tool_rejections.py SESSION_FILE
```

**Retry patterns and tool failures** — look for the same tool called 2+ times in a row with errors, or an assistant block immediately followed by a corrected re-attempt. Extract these as-is from the JSONL: they signal a missing skill or missing CLAUDE.md context.

**Decision pivots** — look for sequences where several tool calls happen, then a user message clearly changes direction ("actually, let's do X instead", "forget that, start over"). These signal either a missing skill or a gap in CLAUDE.md context that caused the wrong initial approach.

**Agent tool invocations (for subagent detection):**

Agent calls appear in JSONL as `tool_use` entries with `name: "Agent"`. Extract their descriptions:
```bash
python3 - << 'PYEOF'
import json, sys
from pathlib import Path
f = Path("SESSION_FILE")
for line in f.read_text().splitlines():
    if not line.strip(): continue
    try:
        e = json.loads(line)
    except Exception:
        continue
    if e.get("type") != "assistant": continue
    content = e.get("message", {}).get("content", [])
    if not isinstance(content, list): continue
    for item in content:
        if isinstance(item, dict) and item.get("type") == "tool_use" and item.get("name") == "Agent":
            inp = item.get("input", {})
            desc = inp.get("description") or inp.get("prompt", "")[:120]
            if desc:
                print(desc)
PYEOF
```

Always filter `isMeta: true` entries — they are command expansions, never user corrections.

---

### Step 4: Categorize findings with root-cause mapping

**Think semantically, not with regex.** For every finding, identify the root cause and map it to the artifact type that fixes it:

| Root cause | Maps to |
|---|---|
| User correction / preference / guardrail | CLAUDE.md |
| Tool failure or retry loop | CLAUDE.md (missing context) or Skill (missing workflow) |
| Decision pivot after wrong initial approach | CLAUDE.md (missing context to start right) |
| Recurring multi-step workflow (2+ sessions) | Skill |
| Repeated Agent delegation (2+ times, same category) | Subagent |

#### CLAUDE.md candidates
Sources:
- User corrections ("no, use X", "don't do Y", "stop doing Z")
- Tool rejections — always high-confidence, always include
- Explicit preferences ("remember:", "always X")
- Guardrails ("don't add X unless I ask", "only change what I asked")
- Tool failures that reveal missing project context (env vars, paths, service URLs)
- Decision pivots caused by Claude starting with the wrong approach

For each: determine target:
- Model names, general "always/never" patterns → **global** (`~/.claude/CLAUDE.md`)
- Project paths, specific tools, DB names → **project** (`./CLAUDE.md`)
- "Don't X unless asked" constraints → **global guardrail**

#### Skill candidates
Sources:
- 2+ sessions with similar multi-step workflows
- Same intent expressed in different words ("deploy", "push to prod", "ship it")
- Sequences where 4+ tool calls were needed for the same recurring task type
- Retry loops where a tool kept failing — the fix steps are the skill

Skip anything already in existing skills (listed in Context above).

#### Subagent candidates
Sources:
- Agent tool calls across sessions grouped by semantic similarity of `description`
- 2+ invocations for the same category of task → candidate
- Example categories: "security review", "PR summary", "research", "test analysis"

Skip anything already in existing agents (listed in Context above).

---

### Step 5: Present unified summary

Show all findings in one block. Each finding includes a **why** label showing the root cause:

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
  #5  /db-migrate      database migration workflow
                       why: retry loop — same steps failed and re-run (2 sessions)

SUBAGENTS  ([Z] candidates)
────────────────────────────────────────────────────────────
  #6  security-reviewer   security code review tasks
                          why: Agent delegated 4× with similar prompts
  #7  pr-summarizer       PR description generation
                          why: Agent delegated 2× with identical structure

════════════════════════════════════════════════════════════
```

Omit any category with 0 findings.

Use AskUserQuestion with multiSelect:
```json
{
  "questions": [{
    "question": "Select items to apply:",
    "header": "Reflect",
    "multiSelect": true,
    "options": [
      {"label": "#1 CLAUDE.md: Use uv (global)",           "description": "Add to ~/.claude/CLAUDE.md"},
      {"label": "#2 CLAUDE.md: Load .env (project)",       "description": "Add to ./CLAUDE.md"},
      {"label": "#3 CLAUDE.md: No docstrings (guardrail)", "description": "Add to ~/.claude/CLAUDE.md"},
      {"label": "#4 Skill: /deploy-check",                 "description": "Create .claude/commands/deploy-check.md"},
      {"label": "#5 Skill: /db-migrate",                   "description": "Create .claude/commands/db-migrate.md"},
      {"label": "#6 Subagent: security-reviewer",          "description": "Create .claude/agents/security-reviewer.md"},
      {"label": "#7 Subagent: pr-summarizer",              "description": "Create .claude/agents/pr-summarizer.md"},
      {"label": "Apply all",                               "description": "Create/update everything above"}
    ]
  }]
}
```

If `--dry-run`, print the summary and exit without prompting.

---

### Step 6: Apply selected items

#### CLAUDE.md items

Read the target file, then Edit to insert the entry under the appropriate section. Create the section if missing. Standard section headers:

- `## LLM / Model Preferences` — model names, versions
- `## Tool Usage` — APIs, MCP tools
- `## Project Conventions` — coding style, patterns
- `## Guardrails` — "don't do X" constraints
- `## Environment` — venv, .env, paths

Format: single bullet, imperative, concise. Example: `- Use uv instead of pip for Python projects`

#### Skill files

Create `.claude/commands/<name>.md` (project) or `~/.claude/commands/<name>.md` (global).
Create `.claude/commands/` if it doesn't exist.

Template:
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

[Any corrections observed during this workflow, if any]

---
*Generated by /reflect from [N] session patterns*
```

#### Subagent files

Create `.claude/agents/<name>.md` (project) or `~/.claude/agents/<name>.md` (global).
Create `.claude/agents/` if it doesn't exist.

Template:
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

## Output Format

[How results should be reported, if consistent across invocations]

---
*Generated by /reflect from [N] Agent invocations*
```

---

### Step 7: Confirm

```
════════════════════════════════════════════════════════════
DONE — [N] items applied
════════════════════════════════════════════════════════════
  ✓ ~/.claude/CLAUDE.md       +2 entries  ([X] lines total)
  ✓ ./CLAUDE.md               +1 entry    ([Y] lines total)
  ✓ .claude/commands/         deploy-check.md  db-migrate.md
  ✓ .claude/agents/           security-reviewer.md
  — Skipped: [K]
════════════════════════════════════════════════════════════
```

After writing, count lines in each modified CLAUDE.md. If any file exceeds 150 lines, warn:
```
⚠️  ~/.claude/CLAUDE.md is [N] lines — consider splitting into
    ~/.claude/rules/ files to keep individual files focused.
```
