# Project Diagnosis Report Schema

All agents MUST output their findings in this exact schema. Deviations will break synthesis.

---

## ProjectIntentBrief (output by Discovery Agent)

```markdown
## Project Intent Brief

**Project Name:** <name>
**Primary Purpose:** <1 sentence — the north star all files are measured against>
**Tech Stack:** <comma-separated>
**Key Entry Points:** <main files, binaries, or services>
**Key Components:** <bullet list of 3-7 major subsystems inferred from docs>
**Intended Users / Audience:** <who this is for>
**Known Constraints / Goals:** <performance targets, compliance, scale goals if mentioned>
**Red Flags in Docs:** <contradictions, outdated docs, missing sections, or "None">
**Runtime Observability:** Log locations, logging framework, error tracking service, log level config, recent error patterns (or "No logs found")
```

---

## FileEnumeration (output by File Enumerator & Chunk Planner Agent)

```markdown
## File Enumeration

**Total source files found:** <N>
**Total chunks:** <N>
**Chunking breakdown:** semantic: <N>, token-estimated: <N>

**Skipped paths (binary / generated / vendor):**
- <path> — <reason>
```

---

## ChunkReport (output by each File Chunk Analysis Agent)

One report per chunk. Written to `$SESSION_DIR/reports/<CHUNK_ID>.md`.

```markdown
## ChunkReport: <FILE_PATH> lines <START_LINE>–<END_LINE>

**Chunk:** <CHUNK_ID>
**Strategy:** semantic | token
**Lines:** <START_LINE>–<END_LINE>
**Chunk Purpose:** <1-2 sentences>
**Intent Alignment:** ALIGNED | PARTIAL | DRIFTED | UNCLEAR
**Working as Intended:** YES | PARTIAL | NO | UNKNOWN

**Issues:**
- [SEVERITY] <issue title> — line <N> — <description>

**Recommended Fix:**
- <fix title> [PRIORITY] — <what to do>

**Runtime Evidence:** <summary of log entries referencing this file, or "None">
```

Severity / Priority levels: `CRITICAL | HIGH | MEDIUM | LOW`

---

## LogChunkReport (output by each Log Analysis Agent)

One report per log file. Written to `$SESSION_DIR/reports/log-<LOG_ID>.md`.

```markdown
## LogChunkReport: <LOG_FILE_PATH>

**Log ID:** <LOG_ID>
**Format:** <detected format>
**Lines Analyzed:** <N>
**Time Range:** <earliest timestamp> to <latest timestamp> (or "No timestamps")

**Errors:** (<N> total)
- <error pattern> — <count> occurrences — first at <timestamp/line>

**Stack Traces:** (<N> found)
- <exception type> at <project source file>:<line> — <brief message>

**Recurring Patterns:**
- <pattern template> — <count>x

**Timing Anomalies:**
- <gap duration> gap at <timestamp> — possible crash/restart

**Warnings:** <count>
- <warning summary>

**Healthy Signals:**
- <what was working>

**Performance Signals:**
- <signal type>: <detail>
```

---

## ProjectDiagnosisReport (final unified report, assembled by orchestrator)

```markdown
# Project Diagnosis Report

**Project:** <name>
**Diagnosed at:** <timestamp>
**Total files analyzed:** <N>
**Total chunks analyzed:** <N>
**Coverage:** <N>%
**Total issues found:** <N>

---

## Project Intent Brief
<paste ProjectIntentBrief here>

---

## Executive Summary
<3-5 sentences: overall health, biggest risks, one-line verdict>

**Health Score:** <0-100> — <CRITICAL / POOR / FAIR / GOOD / EXCELLENT>
Health formula: start at 100, deduct CRITICAL×15 + HIGH×5 + MEDIUM×2 + LOW×0.5, floor at 0.
LOG-CONFIRMED issues get double severity weight in the health score formula.

---

## Runtime & Log Analysis

**Log files analyzed:** <N>
**Time span covered:** <earliest> to <latest>

| Log File | Time Range | Errors | Warnings | Healthy Signals |
|----------|-----------|--------|----------|-----------------|

### What Was Working
<rollup of healthy signals across all logs>

### What Was Failing
<rollup of errors, merged with code issues where stack traces match source files>

### Runtime Timeline
<chronological key events across all logs>

**Log-confirmed issues:** <N> code issues have matching log evidence (tagged [LOG-CONFIRMED] in Fix Queue)

---

## Intent Alignment Summary
| Alignment | File Count | % of Codebase |
|-----------|-----------|---------------|
| ALIGNED   | <N>       | <N>%          |
| PARTIAL   | <N>       | <N>%          |
| DRIFTED   | <N>       | <N>%          |
| UNCLEAR   | <N>       | <N>%          |

### Drifted Files (require attention)
| File | Purpose Found | Why It Drifts |
|------|--------------|---------------|

---

## Critical Issues (must fix)
- [CRITICAL] <issue> — <file>:<line> — <description>

## High Issues
- [HIGH] ...

## Medium Issues
- [MEDIUM] ...

## Low Issues
- [LOW] ...

---

## Fix Queue

Each entry is numbered for user selection in Phase 5.

| # | Priority | File | Fix Title | Auto-fixable? | Log Evidence |
|---|----------|------|-----------|---------------|--------------|
| 1 | CRITICAL | ...  | ...       | YES/NO        | [LOG-CONFIRMED] or — |
...

Entries with matching log evidence are tagged `[LOG-CONFIRMED]` in the Log Evidence column.

**Auto-fixable=YES:** bounded code change (remove dead code, fix import, remove hardcoded secret, add missing test).
**Auto-fixable=NO:** architectural change, dependency upgrade, or fix requiring design decision.

---

## Full Chunk Coverage
<All ChunkReport summaries grouped by file, separated by --- >
```

---

## FixReport (output by each Fix Agent)

```markdown
## FixReport: <fix title>

**Fix #:** <number>
**File:** <path>
**Priority:** CRITICAL / HIGH / MEDIUM / LOW

### Scope
- Files modified: <count>
- Files created: <count or "none">

### Changes Made
- <file>: <what was changed — 1 sentence per file>

### Verification
<compiler/test command + result, or "No tests found">

### Result
SUCCESS | PARTIAL | FAILED

### Notes
<caveats, follow-up required, or "None">
```
