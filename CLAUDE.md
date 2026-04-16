# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

cc-reflexion (formerly claude-reflect) is a two-stage self-learning system for Claude Code:
1. **Capture Stage** (automatic): Hooks detect correction patterns in user prompts and queue them
2. **Process Stage** (manual): `/reflect` command processes queued learnings with human review and writes to CLAUDE.md files

The skills are globally available via symlinks in `~/.claude/commands/`. Hooks are registered directly in `~/.claude/settings.json` (not via a plugin).

## Architecture

```
commands/reflect.md          → Single unified skill (/reflect)
                               Symlinked to ~/.claude/commands/reflect.md
hooks/hooks.json             → Legacy reference only (hooks are NOT active)
scripts/                     → Python extraction utilities (called directly by /reflect)
scripts/lib/                 → Shared utilities (reflect_utils.py, semantic_detector.py)
scripts/legacy/              → Deprecated bash scripts (for reference)
tests/                       → Test suite (python -m unittest discover -s tests/)
```

### Data Flow

No hooks, no queue. `/reflect` is invoked manually and reads sessions directly:

1. `/reflect` → finds session files in `~/.claude/projects/[PROJECT_FOLDER]/*.jsonl`
2. Calls `scripts/extract_session_learnings.py` and `scripts/extract_tool_rejections.py`
3. Scans for Agent tool invocations (subagent detection)
4. Presents unified findings: CLAUDE.md items · Skills · Subagents
5. User selects what to create/update

### Memory Targets (Full Hierarchy)

| Target | Path | Type |
|--------|------|------|
| Global CLAUDE.md | `~/.claude/CLAUDE.md` | `global` |
| Project CLAUDE.md | `./CLAUDE.md` | `root` |
| CLAUDE.local.md | `./CLAUDE.local.md` | `local` |
| Subdirectory | `./**/CLAUDE.md` | `subdirectory` |
| Project Rules | `./.claude/rules/*.md` | `rule` |
| User Rules | `~/.claude/rules/*.md` | `user-rule` |
| Auto Memory | `~/.claude/projects/<project>/memory/*.md` | `auto-memory` |
| Skill Files | `.claude/commands/*.md` | skill |
| Agent Files | `.claude/agents/*.md` | agent |

### Key Files

- `scripts/lib/reflect_utils.py` — Session parsing, regex pattern detection, memory hierarchy discovery
- `scripts/lib/semantic_detector.py` — AI-powered semantic analysis via `claude -p`
- `scripts/extract_session_learnings.py` — Extracts user messages from session JSONL files
- `scripts/extract_tool_rejections.py` — Extracts tool rejection feedback from sessions
- `scripts/extract_tool_errors.py` — Extracts repeated tool execution errors
- `scripts/compare_detection.py` — Compares regex vs semantic detection on session data

## Development Commands

```bash
# Test session extraction
python3 scripts/extract_session_learnings.py ~/.claude/projects/[PROJECT]/*.jsonl --corrections-only

# Run tests
python -m unittest discover -s tests/ -v
```

## Pattern Detection (`scripts/lib/reflect_utils.py`)

Regex patterns used during session scanning:
- **Corrections**: "no, use X", "don't use", "stop using", "that's wrong", "actually", "use X not Y"
- **Guardrails**: "don't add X unless", "only change what I asked", "leave X alone"
- **Explicit**: "remember:" prefix (always a learning)
- **CJK**: Japanese (いや、違う、間違って), Chinese (不是、错了), Korean (아니、틀렸)

`scripts/lib/semantic_detector.py` provides AI validation via `claude -p --output-format json` — higher accuracy, multi-language, cleaner extracted learnings. Falls back to regex if CLI unavailable.

## Session File Format

Session files are JSONL at `~/.claude/projects/[PROJECT_FOLDER]/`:
- User messages: `{"type": "user", "message": {"content": [{"type": "text", "text": "..."}]}, "isMeta": false}`
- Tool rejections: `{"type": "user", "message": {"content": [{"type": "tool_result", "is_error": true, "content": "...the user said:\n[feedback]"}]}}`
- Always filter `isMeta: true` to exclude command expansions
