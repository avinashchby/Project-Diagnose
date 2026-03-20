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
```

---

## FileEnumeration (output by File Enumerator Agent)

```markdown
## File Enumeration

**Total source files found:** <N>
**Total batches:** <N>
**Files per batch:** 8

### Batches

#### Batch 1
- <relative/path/to/file>
...

**Skipped paths (binary / generated / vendor):**
- <path> — <reason>
```

---

## FileBatchReport (output by each File Batch Analysis Agent)

One report per batch. The orchestrator collects all N batch reports.

```markdown
## FileBatchReport: Batch <N>

**Files in batch:** <N>
**Project root:** <path>

---

### File: <relative/path/to/file>

**Purpose:** <1-2 sentences>
**Intent Alignment:** ALIGNED | PARTIAL | DRIFTED | UNCLEAR
**Working as Intended:** YES | PARTIAL | NO | UNKNOWN

**Issues:**
- [SEVERITY] <issue title> — line <N> — <description>

**Recommended Fix:**
- <fix title> [PRIORITY] — <what to do>

---

[repeat for each file in batch]

---

### Batch Summary
**Files analyzed:** <N>
**ALIGNED:** <N> | **PARTIAL:** <N> | **DRIFTED:** <N> | **UNCLEAR:** <N>
**Total issues:** <N> (CRITICAL: <N>, HIGH: <N>, MEDIUM: <N>, LOW: <N>)
```

Severity / Priority levels: `CRITICAL | HIGH | MEDIUM | LOW`

---

## ProjectDiagnosisReport (final unified report, assembled by orchestrator)

```markdown
# Project Diagnosis Report

**Project:** <name>
**Diagnosed at:** <timestamp>
**Total files analyzed:** <N>
**Total batches run:** <N>
**Total issues found:** <N>

---

## Project Intent Brief
<paste ProjectIntentBrief here>

---

## Executive Summary
<3-5 sentences: overall health, biggest risks, one-line verdict>

**Health Score:** <0-100> — <CRITICAL / POOR / FAIR / GOOD / EXCELLENT>
Health formula: start at 100, deduct CRITICAL×15 + HIGH×5 + MEDIUM×2 + LOW×0.5, floor at 0.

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

| # | Priority | File | Fix Title | Auto-fixable? |
|---|----------|------|-----------|---------------|
| 1 | CRITICAL | ...  | ...       | YES/NO        |
...

**Auto-fixable=YES:** bounded code change (remove dead code, fix import, remove hardcoded secret, add missing test).
**Auto-fixable=NO:** architectural change, dependency upgrade, or fix requiring design decision.

---

## Full File Coverage
<paste all FileBatchReports here, separated by ---  >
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
