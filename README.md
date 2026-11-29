# Research Agents

Global rules (`AGENTS.md`) and a code-review checklist (`REVIEW.md`) for AI coding agents working on ML and systems research.

## Files

- **`AGENTS.md`** — Global behavior rules covering communication, shared-server hygiene, research code style, debugging, and experiment execution/review workflows.
- **`REVIEW.md`** — Concise pre-run code/diff review checklist enforced on every review.

## Core Philosophy

- **Research, not production**: Prefer flat, top-to-bottom linear scripts (Jupyter-notebook style) over `main()` wrappers, factories, defensive `try/except`, or single-use helper functions.
- **No silent fallbacks**: Crash fast during debugging/testing; during large runs, log the failure and skip the entire sample rather than substituting defaults or passing invalid intermediate outputs downstream.
- **Strict scope discipline (`Notice != Edit`)**: Edit only the files and changes explicitly requested—no scope creep or silent fixes to unrelated code.
- **Verify real artifacts**: Check raw outputs, data, and execution traces instead of trusting exit codes or summary metrics.
- **Experiment discipline**: Ask before launching formal runs; run long jobs in `tmux` monitored by a lightweight subagent; log to `wandb` and save outputs incrementally.
- **Dual pre-run review**: Review diffs against `REVIEW.md` using two reviewers, passing the user's original prompt **as-is** so reviewers can verify scope compliance and catch hidden errors.

## Usage

### Antigravity
Place the files at:
- `~/.gemini/config/AGENTS.md`
- `~/.gemini/REVIEW.md`

### Other Coding Agents
Copy `AGENTS.md` (or merge relevant sections) into your agent's global or project instruction file (e.g., `AGENTS.md`, `CLAUDE.md`), and update the path to `REVIEW.md` accordingly.

## Customization

Before using, update personal or machine-specific settings in `AGENTS.md`:
- Reply language (`Language`)
- Notification topic `<YOUR_NTFY_TOPIC>` (`AFK Handling`)
- Secondary reviewer CLI path and model names (`Pre-Run Review & Second Opinions`)
