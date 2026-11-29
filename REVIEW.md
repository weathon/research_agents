# Code Review Checklist (`~/.gemini/REVIEW.md`)

Use this checklist for every code/diff review. Report concrete issues with exact `file:line` references; avoid nitpicking.

## Required Input
- The main agent must pass the **user's original prompt as-is (verbatim)** to the review agent. If it is missing, flag it and request it before approving.

## Review Requirements

1. **Scope — Only Requested Edits Saved (Blocking)**
   - Compare the full diff and modified file list against the user's original prompt (as-is).
   - Verify that **only** the files and edits the user explicitly asked for are modified and saved.
   - Flag any scope creep: edits to unrequested files, unsolicited refactoring/cleanup, unrelated text polishing, or silently fixing unrelated issues.

2. **No Silent Fallbacks or Hidden Errors (Blocking)**
   - Check for any silent fallback, swallowed exception, broad `try/except`, default/placeholder substitution, or hidden error that could mask a failure or change the result.
   - Ensure errors fail loudly during debugging/testing, and during formal runs failed samples are logged and skipped as a whole rather than passing invalid/fallback outputs downstream.

3. **Regular Bug Review (Blocking)**
   - Perform a regular review to find bugs: check for logic errors, wrong assumptions, data/shape/schema mismatches, edge cases, and concurrency or persistence issues that affect correctness.

4. **Simplicity & Flat Linear Flow (Blocking)**
   - Flag unnecessary abstractions, over-engineering, defensive scaffolding, or non-linear splitting of single-use steps into functions/closures (for research scripts, prefer flat top-to-bottom linear flow).
