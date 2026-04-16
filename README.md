# cc-reflexion

[![GitHub stars](https://img.shields.io/github/stars/alifanov/cc-reflexion?style=flat-square)](https://github.com/alifanov/cc-reflexion/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey?style=flat-square)](https://github.com/alifanov/cc-reflexion#platform-support)

A self-improvement skill for Claude Code. Run `/reflect` after a working session — it analyzes your session history and recommends concrete improvements across three areas.

## What it does

`/reflect` scans your project's session files and produces prioritized recommendations:

| Area | What gets improved |
|------|--------------------|
| **CLAUDE.md** | Corrections, preferences, guardrails, missing context |
| **Skills** (`/commands`) | Recurring multi-step workflows worth automating |
| **Subagents** (`/agents`) | Repeated Agent delegations worth specializing |

You review each finding and choose what to apply. Nothing is written without your approval.

## How it works

```
Your sessions  ──►  /reflect scans  ──►  Categorized findings  ──►  You approve  ──►  Files updated
```

Signal types detected:
- **Corrections** — "no, use X", "don't do Y", "that's wrong" → CLAUDE.md
- **Tool rejections** — explicit feedback when you denied a tool → CLAUDE.md
- **Retry loops** — same tool failing 2+ times in a row → Skill or CLAUDE.md context
- **Decision pivots** — Claude started wrong, you redirected → CLAUDE.md
- **Recurring workflows** — 2+ sessions with similar multi-step patterns → Skill
- **Repeated Agent calls** — same category delegated 2+ times → Subagent

## Installation

```bash
# Clone the repo
git clone https://github.com/alifanov/cc-reflexion.git

# Symlink the skill into Claude Code's global commands
ln -s "$(pwd)/cc-reflexion/commands/reflect.md" ~/.claude/commands/reflect.md
```

### Prerequisites

- [Claude Code](https://claude.ai/code) CLI installed
- Python 3.6+

## Usage

```
/reflect              # Analyze last 14 days of sessions
/reflect --days 30    # Analyze last 30 days
/reflect --dry-run    # Preview findings without writing anything
```

## Example output

```
════════════════════════════════════════════════════════════
REFLECT — 12 sessions · 14 days · 5 findings
════════════════════════════════════════════════════════════

CLAUDE.MD  (3 items)
────────────────────────────────────────────────────────────
  #1  [global]            Use uv for Python package management
                          why: user correction (3 sessions)
  #2  [project]           Load .env before running scripts
                          why: tool failure — env vars undefined
  #3  [global·guardrail]  Don't add docstrings unless asked
                          why: tool rejection with explicit feedback

SKILLS  (1 candidate)
────────────────────────────────────────────────────────────
  #4  /deploy-check    verify prod deployment
                       why: recurring workflow, 4+ tool calls (3 sessions)

SUBAGENTS  (1 candidate)
────────────────────────────────────────────────────────────
  #5  security-reviewer   security code review tasks
                          why: Agent delegated 4× with similar prompts

════════════════════════════════════════════════════════════
```

## File structure

```
cc-reflexion/
├── commands/
│   └── reflect.md                    # The /reflect skill
├── scripts/
│   ├── extract_session_learnings.py  # Extracts user messages from JSONL
│   ├── extract_tool_rejections.py    # Extracts tool rejection feedback
│   ├── extract_tool_errors.py        # Extracts repeated tool errors
│   ├── compare_detection.py          # Compares regex vs semantic detection
│   └── lib/
│       ├── reflect_utils.py          # Session parsing, pattern detection
│       └── semantic_detector.py      # AI-powered semantic analysis
└── tests/
```

## Tips

- **Run after sessions with corrections** — the more you corrected Claude, the more `/reflect` will find
- **Use `--dry-run` first** on a new project to see what would be added
- **Extend session retention** — Claude Code deletes sessions after 30 days by default. Extend it:
  ```json
  { "cleanupPeriodDays": 99999 }
  ```
  in `~/.claude/settings.json`

## License

MIT
