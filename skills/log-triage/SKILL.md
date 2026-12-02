---
name: log-triage
description: Run builds, test suites and other commands with long output (Unreal UnrealBuildTool/UAT, GameMaker Igor, Gradle, MSBuild/dotnet, cmake, npm/pytest/cargo, packaging, shader compiles) without flooding the context. Saves the full log to a file, keeps the real exit code, then reads only the failure lines with surrounding context. Use before running any build, cook, package or full test run, or when output is expected to exceed ~100 lines.
---

# Log triage

Goal: keep long command output out of the conversation **without losing information**.
The full log always stays on disk, so nothing is thrown away.

## Procedure

1. **Run with output redirected to a file and keep the exit code.**
   ```bash
   LOG="${TMPDIR:-/tmp}/build-$(date +%s).log"
   <command> > "$LOG" 2>&1; ec=$?
   echo "exit=$ec lines=$(wc -l < "$LOG") log=$LOG"
   ```
   Never pipe the command into `tail`/`head` directly: that hides the real exit code.
   Use the exit code, not the log text, to decide success or failure.
2. **If exit=0:** report success. Read at most `tail -n 20 "$LOG"` for a summary line.
   Skim for warnings only if the user cares about them.
3. **If exit≠0:** find the failures, with line numbers.
   ```bash
   grep -n -i -E 'error|fatal|failed|exception|traceback|assert|undefined reference|cannot find' "$LOG" | head -40
   ```
   Then read the region around the **first** error (root causes come first, later errors are
   often follow-ups):
   ```bash
   sed -n "$((N-10)),$((N+25))p" "$LOG"     # N = line number of the first real error
   ```
   Also read `tail -n 30 "$LOG"` for the final summary.
4. **If the cause is still unclear,** read more of the log (a larger window, or the whole file).
   Do not guess from the filtered view. Quality of the diagnosis matters more than saved tokens.
5. **Re-running after a fix:** run the same command again the same way. Do not re-read the old log.

## Rules

- Do not truncate by default when the command is short (<100 lines expected). This skill is for long output.
- Never report success based on log text alone. Check the exit code.
- Mention the log path in your answer so the user can open the full file.
- Keep the log if the failure is not understood yet. Delete old logs only when asked.
- Engine hints: Unreal errors often appear as `error C####` / `LogCompile` / `Error:` with the
  first one being the cause. GameMaker (Igor) prints `ERROR` / `Compile Failed`; Gradle prints
  `FAILED` and `What went wrong:`; pytest prints `FAILED`/`short test summary`.
