# Project-Diagnose

Full-codebase diagnostic that reads every line, checks it against the project's collective intent, and gives you a prioritized fix queue — with parallel agents and zero context loss.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Compatible](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI%20%7C%20Copilot-green)

## What It Does

Project-Diagnose spawns hundreds to thousands of parallel analysis agents across your entire codebase, reading every single line without sampling or skipping. Each agent checks its assigned code against a synthesized "project intent brief" — a precise statement of what the project exists to do — and flags anything that's broken, drifted, or misaligned. It also analyzes log files and runtime history found in the project — extracting error patterns, stack traces, healthy signals, and performance warnings — then cross-references log evidence with code issues to confirm bugs and prioritize fixes. All findings are written to disk so context compaction can never cause data loss. After analysis, the orchestrator synthesizes everything into a scored report and presents a numbered fix queue where you approve exactly which fixes get applied, each implemented by its own parallel fix agent.

## When to Use This

- A codebase has grown organically and you suspect dead code, drifted modules, or forgotten tech debt
- You've inherited a project and need a complete picture of what it does and where it deviates from intent
- After a major refactor, to verify no regressions or broken imports slipped through
- You want a health score and prioritized fix list before a production release
- A long-running session was interrupted mid-diagnosis and you need to resume without re-analyzing completed chunks
- You've landed a batch of PRs and want an incremental scan of only the changed files (`--since N`)

## Key Features

- Every line is read — no sampling, no dilution, no skipped files
- Hundreds to thousands of parallel agents launched in auto-calibrating waves
- All findings written to disk — immune to context compaction; fully resumable
- Missing chunk re-queuing — up to 3 retries before a chunk is marked as an agent error
- Auto-calibrating wave size — starts at 25, scales up to 50 if healthy, reduces to 10 if abort rate exceeds 10%
- Intent-alignment scoring — each chunk rated ALIGNED / PARTIAL / DRIFTED / UNCLEAR against the project's stated purpose
- Log and runtime history analysis — reads log files, extracts error patterns, maps stack traces to source, identifies what was working vs failing
- Log-confirmed issues — code bugs with matching log evidence get tagged [LOG-CONFIRMED] and prioritized higher in the fix queue
- Health score formula — 100 minus weighted issue counts (CRITICAL×15, HIGH×5, MEDIUM×2, LOW×0.5); LOG-CONFIRMED issues get double weight
- Hive memory persistence — drifted files and health scores saved for regression detection on future runs

## Quick Start

### Install (copy to your agent's skills directory)

```bash
# Claude Code
cp -r ~/Claude\ Code\ Skills/Project-Diagnose ~/.claude/skills/

# Or symlink for auto-updates
ln -s ~/Claude\ Code\ Skills/Project-Diagnose ~/.claude/skills/Project-Diagnose
```

### For other agents
```bash
# Cursor
cp -r ~/Claude\ Code\ Skills/Project-Diagnose .cursor/skills/

# Codex CLI
cp -r ~/Claude\ Code\ Skills/Project-Diagnose .codex/skills/

# Gemini CLI
cp -r ~/Claude\ Code\ Skills/Project-Diagnose .gemini/skills/
```

## Usage Examples

```
/diagnose ~/projects/my-api
```

```
/diagnose ~/projects/my-api --since 5
```

```
/diagnose resume /tmp/project-diagnose-1718123456
```

```
/diagnose src/payments
```

```
/diagnose .
```

## Skill Structure

```
Project-Diagnose/
├── SKILL.md           (559 lines — orchestrator instructions: flag parsing, 7-phase pipeline + log analysis, error handling)
└── references/
    ├── agent-prompts.md   (462 lines — prompt templates for Discovery, Enumerator, Chunk Analysis, Log Analysis, and Fix agents)
    └── report-schema.md   (223 lines — output schemas for all agent types and the final ProjectDiagnosisReport)
```

Total: 1244 lines across 3 files.

## License

MIT
