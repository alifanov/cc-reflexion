# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Project Overview

cc-reflexion is a single-command self-improvement skill for Claude Code. Run `/reflect` after a working session — it analyzes session history and recommends improvements across three areas: CLAUDE.md entries, skills (`/commands`), and subagents (`/agents`).

## Architecture

```
commands/reflect.md    → The /reflect skill (symlink to ~/.claude/commands/reflect.md)
```

No hooks. No queue. No external scripts. `/reflect` reads session JSONL files directly using an inline Python snippet and presents findings for human review.

## Data Flow

1. `/reflect` finds session files in `~/.claude/projects/[PROJECT_FOLDER]/*.jsonl`
2. Runs inline Python parser per file → extracts corrections, rejections, agent calls, retry loops
3. Analyzes output semantically → categorizes into CLAUDE.md / Skills / Subagents
4. Presents unified findings with `AskUserQuestion` multiSelect
5. Writes approved items to the appropriate files

## Session File Format

JSONL at `~/.claude/projects/[PROJECT_FOLDER]/`:
- User messages: `{"type": "user", "message": {"content": [{"type": "text", "text": "..."}]}, "isMeta": false}`
- Tool rejections: `{"type": "user", "message": {"content": [{"type": "tool_result", "is_error": true, "content": "..."}]}}`
- Agent calls: `{"type": "assistant", "message": {"content": [{"type": "tool_use", "name": "Agent", "input": {"description": "..."}}]}}`
- Always filter `isMeta: true` — these are command expansions, not user messages

## Memory Targets

| Target | Path |
|--------|------|
| Global CLAUDE.md | `~/.claude/CLAUDE.md` |
| Project CLAUDE.md | `./CLAUDE.md` |
| Skill files | `.claude/commands/*.md` or `~/.claude/commands/*.md` |
| Agent files | `.claude/agents/*.md` or `~/.claude/agents/*.md` |
