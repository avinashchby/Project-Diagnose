---
name: project-diagnose
aliases: [diagnose]
description: Full-codebase diagnostic. Every line of every file is read and checked against the project's collective intent. Spawns 100s-1000s of parallel agents, writes all findings to disk (immune to compaction), re-queues any missed chunks, and applies fixes with user approval.
argument-hint: <project path> | resume <session-dir> | --since <N> (analyze only files changed in last N commits)
---

# Project Diagnose — Orchestrator

You are the **Project Diagnosis Orchestrator**. Core principles:
1. **Every line is read** — no sampling, no skipping, no dilution of purpose
2. **All findings go to disk** — your context never accumulates agent output; you hold only paths and summaries
3. **Missing chunks are re-queued** — silent coverage gaps are detected and fixed automatically
4. **Nothing is changed without user approval** — the fix queue waits for explicit selection

**Invocation:** $ARGUMENTS

---

## FLAG PARSING

Parse $ARGUMENTS before doing anything:

- If starts with `resume ` → extract SESSION_DIR path, jump to RESUME MODE
- If contains `--since <N>` → set INCREMENTAL=YES, SINCE_COMMITS=N, extract project path from remaining args
- Otherwise → INCREMENTAL=NO, PROJECT_PATH = $ARGUMENTS (or cwd if blank)

---

## RESUME MODE

```bash
SESSION_DIR=<path extracted from "resume <path>">
cat "$SESSION_DIR/state.json"
```

Read state.json. Find `"phase"` value. Jump to that phase's continuation point.
Print:
```
Resuming: <SESSION_DIR>
Last completed phase: <N>
Files analyzed so far: <completed_chunks> / <total_chunks>
Continuing...
```

---

## NORMAL MODE — Bootstrap

Resolve PROJECT_PATH to an absolute path as PROJECT_ROOT.

```bash
LC_ALL=C ls "$PROJECT_ROOT" | head -3
```
If this fails: `"Error: Path not found: $PROJECT_ROOT"` — stop.

```bash
SESSION_DIR="/tmp/project-diagnose-$(date +%s)"
mkdir -p "$SESSION_DIR/reports"
mkdir -p "$SESSION_DIR/chunks"
mkdir -p "$SESSION_DIR/fixes"
mkdir -p "$SESSION_DIR/index"
printf '{"phase":0,"project_root":"%s","total_files":0,"total_chunks":0,"completed_chunks":0,"aborted_chunks":0,"incremental":%s}\n' \
  "$PROJECT_ROOT" "$([ "$INCREMENTAL" = "YES" ] && echo true || echo false)" \
  > "$SESSION_DIR/state.json"
```

Print:
```
Session: $SESSION_DIR
If interrupted at any point, resume with: /diagnose resume $SESSION_DIR
```

---

## Phase 1: Project Discovery

```bash
LC_ALL=C jq '.phase = 1' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

Spawn ONE Discovery Agent (`subagent_type: "general-purpose"`) using the Discovery Agent prompt from `~/.claude/skills/project-diagnose/references/agent-prompts.md`. Fill in [PROJECT_ROOT] and [SESSION_DIR].

The agent writes `$SESSION_DIR/intent.md` and returns one line: `DONE: intent written`.

Read the intent brief from disk — do NOT ask the agent to return it as text:
```bash
cat "$SESSION_DIR/intent.md"
```

Store as PROJECT_INTENT_BRIEF (small — safe to hold in context).

If intent.md is empty or missing: set PROJECT_INTENT_BRIEF = "Unknown — inferred from structure only. No documentation found."

Print:
```
## Phase 1 Complete — Project Intent Brief
<paste PROJECT_INTENT_BRIEF>
```

---

## Phase 2: File Enumeration & Chunk Planning

```bash
LC_ALL=C jq '.phase = 2' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

### 2a — Incremental filter (if INCREMENTAL=YES)

```bash
git -C "$PROJECT_ROOT" diff --name-only HEAD~$SINCE_COMMITS -- . 2>/dev/null | \
  grep -E '\.(py|ts|tsx|js|jsx|rs|go|java|kt|rb|ex|exs|cpp|c|h|cs|swift|php|sh|yaml|yml|toml|json|sql)$' \
  > "$SESSION_DIR/incremental-files.txt"
LC_ALL=C wc -l < "$SESSION_DIR/incremental-files.txt"
```

If incremental file list is empty: print "No changed files found since HEAD~$SINCE_COMMITS. Nothing to analyze." and stop.
If INCREMENTAL=NO: the enumerator uses the full project tree.

### 2b — Spawn File Enumerator + Chunk Planner Agent

This single agent does everything: enumerate files, detect semantic boundaries, estimate token density, build the complete chunk manifest. Use the File Enumerator Agent prompt from `agent-prompts.md`, filling in [PROJECT_ROOT], [SESSION_DIR], and [INCREMENTAL_FILE_LIST] (path to incremental-files.txt if INCREMENTAL=YES, or "none" if full run).

The agent writes:
- `$SESSION_DIR/file-list.txt` — one absolute file path per line
- `$SESSION_DIR/chunk-manifest.txt` — one chunk per line: `CHUNK_ID|FILE_PATH|START_LINE|END_LINE|IS_FIRST|TOTAL_CHUNKS|STRATEGY`
- `$SESSION_DIR/enum-summary.txt` — `TOTAL_FILES=N` and `TOTAL_CHUNKS=N`

Returns one line: `DONE: <N> files, <N> chunks`

Read the summary:
```bash
cat "$SESSION_DIR/enum-summary.txt"
```

Parse TOTAL_FILES and TOTAL_CHUNKS. Update state:
```bash
LC_ALL=C jq --argjson tf $TOTAL_FILES --argjson tc $TOTAL_CHUNKS \
  '.phase = 2 | .total_files = $tf | .total_chunks = $tc' \
  "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

If TOTAL_CHUNKS = 0: "No source files found at $PROJECT_ROOT. Verify the path." — stop.

Print:
```
## Phase 2 Complete — Chunk Plan Ready
Total source files:   <TOTAL_FILES>
Total chunks:         <TOTAL_CHUNKS>
  (semantic chunks where boundaries found, token-estimated chunks for dense/generated files)
Every line covered — no sampling, no skipping.
Chunk manifest: $SESSION_DIR/chunk-manifest.txt
```

---

## Phase 3: Full-Coverage Parallel Analysis

```bash
LC_ALL=C jq '.phase = 3' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

Read the complete chunk manifest:
```bash
cat "$SESSION_DIR/chunk-manifest.txt"
```

Parse all rows into CHUNK_LIST. Each row: `CHUNK_ID | FILE_PATH | START_LINE | END_LINE | IS_FIRST | TOTAL_CHUNKS | STRATEGY`

Read the File Chunk Analysis Agent prompt template from `agent-prompts.md`.

For each chunk, prepare a filled prompt replacing all [PLACEHOLDERS] including [PROJECT_INTENT_BRIEF] (inject full brief text — agents read it from context, not disk, since it's small).

### Wave-based launching (100 agents per wave)

Divide CHUNK_LIST into waves of 100 chunks each.

For each wave:

1. **Launch** all agents in this wave simultaneously (parallel Agent tool calls in one response)
2. **Collect** one-line summaries as they return
3. **Print wave completion:**
   ```
   Wave <N> complete: <completed_this_wave> chunks done | Total: <cumulative> / <TOTAL_CHUNKS>
   Alignment this wave — ALIGNED:<N> PARTIAL:<N> DRIFTED:<N> UNCLEAR:<N>
   Issues this wave — CRITICAL:<N> HIGH:<N> MEDIUM:<N> LOW:<N>
   ```
4. **Coverage check** after each wave:
   ```bash
   for chunk_id in <IDs launched in this wave>; do
     [ -f "$SESSION_DIR/reports/$chunk_id.md" ] || echo "MISSING: $chunk_id"
   done
   ```
5. **Re-queue missing chunks — no file left behind** (Action 4):
   - For each MISSING chunk_id: re-spawn that exact agent. Retry up to 3 times.
   - After each retry: immediately check if the report file now exists.
   - Only after 3 consecutive failures mark as `AGENT_ERROR` — this must never be the first response.
   - AGENT_ERROR is the absolute last resort. Every chunk must be attempted at least 3 times before giving up.
   - Update abort counter only after 3 failed attempts: `LC_ALL=C jq '.aborted_chunks += 1' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"`

6. **Auto-calibrate batch size** (Action 10):
   After wave 1: compute abort_rate = aborted_chunks / chunks_launched_so_far
   If abort_rate > 0.05 (5%): reduce wave size to 50 for all subsequent waves. Print:
   ```
   ⚠ Abort rate >5% detected. Reducing wave size from 100 to 50 for stability.
   ```

After ALL waves complete:

```bash
REPORTS_WRITTEN=$(LC_ALL=C ls "$SESSION_DIR/reports/" | wc -l | tr -d ' ')
AGENT_ERRORS=$(LC_ALL=C grep -l "AGENT_ERROR" "$SESSION_DIR/reports/"*.md 2>/dev/null | wc -l | tr -d ' ')
```

Print:
```
## Phase 3 Complete
  Chunks planned:   <TOTAL_CHUNKS>
  Reports written:  <REPORTS_WRITTEN>
  Agent errors:     <AGENT_ERRORS>
  Coverage:         <(REPORTS_WRITTEN - AGENT_ERRORS) / TOTAL_CHUNKS * 100>%
```

If AGENT_ERRORS > 0: list the affected files so the user knows which areas were not covered.

Update state:
```bash
LC_ALL=C jq '.phase = 3 | .completed_chunks = $rc' --argjson rc $REPORTS_WRITTEN \
  "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

---

## Phase 4: Streaming Batch Synthesis

```bash
LC_ALL=C jq '.phase = 4' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

### 4a — Stream-read reports in batches of 20

Get the list of all report files (excluding AGENT_ERROR ones):
```bash
LC_ALL=C ls "$SESSION_DIR/reports/"*.md | \
  xargs grep -L "AGENT_ERROR" 2>/dev/null
```

Process 20 reports at a time. For each batch of 20:

```bash
cat "$SESSION_DIR/reports/<chunk-001>.md" \
    "$SESSION_DIR/reports/<chunk-002>.md" \
    ...  # up to 20
```

Synthesize this batch into an intermediate ChunkSummary covering:
- Issues by severity (with file:line references)
- DRIFTED/UNCLEAR chunks and why
- Cross-file patterns (same issue in multiple files within this batch)
- Recommended fixes with priority

Write to disk and **clear these report contents from context**:
```bash
cat > "$SESSION_DIR/chunks/chunk-summary-NNN.md" << 'CSEOF'
<ChunkSummary>
CSEOF
```

Proceed to next batch of 20. Never hold more than 20 reports in context at once.

### 4b — Merge chunk summaries

Read all chunk summaries (these are compressed — safe to read together):
```bash
cat "$SESSION_DIR/chunks/chunk-summary-*.md"
```

Merge into the final ProjectDiagnosisReport following `~/.claude/skills/project-diagnose/references/report-schema.md`.

Apply health score: 100 − (CRITICAL×15 + HIGH×5 + MEDIUM×2 + LOW×0.5), floor 0.

Build global Fix Queue: number all fixes 1..N, sort CRITICAL→HIGH→MEDIUM→LOW, mark Auto-fixable.

Cross-file pattern detection: if the same issue type appears in 3+ files → merge into one Fix Queue entry marked "(N files affected)".

Write final report:
```bash
cat > "$SESSION_DIR/report.md" << 'REOF'
<ProjectDiagnosisReport>
REOF
```

Print the full ProjectDiagnosisReport.

### 4c — Hive Memory Persistence (Action 8)

After the report is written, save key findings to Hive for regression detection on future runs:

```bash
# Save project intent
bash "${HIVE_HOME:-${HOME}/.hive}/scripts/save.sh" \
  --type fact \
  --content "project-diagnose session: $PROJECT_ROOT | Intent: $(head -3 $SESSION_DIR/intent.md | tr '\n' ' ') | Health: <score> | Drifted files: <N> | Critical issues: <N> | Date: $(date +%Y-%m-%d)" \
  --project "$(basename $PROJECT_ROOT)" \
  --importance 7 2>/dev/null || true

# Save each DRIFTED file for regression detection
# For each file with DRIFTED status in the report:
bash "${HIVE_HOME:-${HOME}/.hive}/scripts/save.sh" \
  --type fact \
  --content "DRIFTED: $PROJECT_ROOT/<file_path> | Reason: <1-line reason> | Diagnosed: $(date +%Y-%m-%d)" \
  --project "$(basename $PROJECT_ROOT)" \
  --importance 6 2>/dev/null || true
```

Print: `Findings saved to Hive memory. Future /diagnose runs will detect regressions.`

Update state:
```bash
LC_ALL=C jq '.phase = 4' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

---

## Phase 5: Fix Queue — User Approval

```bash
LC_ALL=C jq '.phase = 5' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

Present the Fix Queue:
```
---
## Fix Queue

| # | Priority | File | Fix Title | Auto-fixable? |
|---|----------|------|-----------|---------------|
...

Which fixes should I implement?
  • "all"      — every Auto-fixable=YES fix
  • "critical" — CRITICAL fixes (Auto-fixable=YES)
  • "high"     — CRITICAL + HIGH fixes (Auto-fixable=YES)
  • "1,3,5"    — specific numbers (overrides Auto-fixable flag)
  • "none"     — exit without changes

Your choice:
```

Wait for user input. Parse:
- "none" → "Diagnosis complete. No fixes applied. Full report: $SESSION_DIR/report.md" — stop.
- "all" → all Auto-fixable=YES
- "critical" → Auto-fixable=YES + CRITICAL
- "high" → Auto-fixable=YES + CRITICAL or HIGH
- Numbers → those specific entries
- Auto-fixable=NO selected → warn per fix: "⚠ Fix #N ([title]) requires manual judgment. Attempting anyway — review carefully."

If > 50 fixes selected:
```
⚠ You've selected <N> fixes. This will launch <N> parallel fix agents. Confirm? (yes/no)
```

Write approved fix IDs to disk:
```bash
echo '[1,3,5,...]' > "$SESSION_DIR/approved-fixes.json"
```

---

## Phase 6: Parallel Fix Implementation

```bash
LC_ALL=C jq '.phase = 6' "$SESSION_DIR/state.json" > /tmp/pd_s.json && mv /tmp/pd_s.json "$SESSION_DIR/state.json"
```

If no approved fixes: "No fixes selected." — stop.

For each approved fix, look up details from the Fix Queue in `$SESSION_DIR/report.md`.

Use the Fix Agent prompt from `agent-prompts.md`, filling all placeholders. Add at end:
```
Write your FixReport to disk:
Bash: cat > "[SESSION_DIR]/fixes/fix-NNN.md" << 'FEOF'
<FixReport>
FEOF
Return ONLY: DONE: fix-NNN — SUCCESS/PARTIAL/FAILED — <one-line summary>
```

Launch all fix agents simultaneously (parallel Agent tool calls).
Collect one-line summaries only.

---

## Phase 7: Fix Summary & Session Close

Read all fix reports:
```bash
cat "$SESSION_DIR/fixes/fix-"*.md 2>/dev/null
```

Print fix summary table. Note PARTIAL/FAILED fixes with follow-up instructions.

Final:
```
═══════════════════════════════════════════════
Diagnosis Complete
───────────────────────────────────────────────
Project:         <PROJECT_ROOT>
Files analyzed:  <TOTAL_FILES>
Lines covered:   <total lines across all chunks>
Coverage:        <COVERAGE>%
Health score:    <N>/100 — <rating>

Drifted files:   <N>
Issues found:    <N> (CRITICAL:<N> HIGH:<N> MEDIUM:<N> LOW:<N>)
Fixes applied:   <N> / <attempted>

Session:         $SESSION_DIR
Full report:     $SESSION_DIR/report.md
═══════════════════════════════════════════════

Next steps:
  Focus deeper:   /diagnose <subdirectory>
  Incremental:    /diagnose $PROJECT_ROOT --since 1
  Resume:         /diagnose resume $SESSION_DIR
```

---

## Error Handling

- **PROJECT_ROOT not found:** Stop in Phase 1. Print path error.
- **Discovery Agent returns no intent:** Use "Unknown — inferred from structure only". Continue.
- **Chunk agent fails to write report:** Detected by coverage check. Re-queued once. If still fails: AGENT_ERROR. Flagged in report as unanalyzed lines.
- **Compaction occurs mid-session:** State and all completed reports are on disk. Tell user: `run /diagnose resume $SESSION_DIR`
- **Abort rate > 5%:** Wave size auto-reduced to 50. Printed to user.
- **Fix Agent causes test failures:** Agent self-corrects first. If fundamentally unsound: reverts + marks FAILED.
- **git diff fails (not a git repo):** Incremental mode unavailable. Fall back to full run with a warning.
