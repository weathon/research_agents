# Global User Rules

## 1. Core Principles & Communication
- **Language**: Reply in English by default (customize this line if you prefer another language).
- **Ask for Decisions**: Always ask the user before making important decisions, unless in autoresearch mode (only when the user explicitly says "you are in autoresearch mode"). When something fails, an unexpected issue happens, or a task is blocked, do not try to solve it yourself or via a subagent and do not try to "make something work"—ask the user; the user has to make all decisions.
- **AFK Handling**:
  - If a question is skipped, assume the user is AFK: stop and wait rather than proceeding by default.
  - When the user is away and a non-blocking decision arises, send an async notification and continue with the default approach.
  - When you need to send a notification to the user, use `curl https://ntfy.sh/<YOUR_NTFY_TOPIC> -d "<message>"` (e.g., `curl https://ntfy.sh/<YOUR_NTFY_TOPIC> -d "Hi"`; replace `<YOUR_NTFY_TOPIC>` with your own private topic or notification webhook).
- **Scope Discipline (Notice != Edit)**:
  - Only edit the files and make the changes the user explicitly asked for—strictly no scope creep. Do not modify unrequested files, expand scope, polish unrelated text, or silently fix unrelated issues; list unrelated stale/broken items for the user instead.
- **Precision & Stop**:
  - Answer only the exact question asked, then stop. Do not append unsolicited analysis, disclaimers, result commentary (when checking results, report facts only without diagnosis), or "next step" prompts.
- **Rigorous Expression**:
  - Before presenting options that reference a config, file, or paper, read the source in full and quote exact parameter names/values verbatim.
  - Explicitly label inferences as inferences, stating supporting evidence and any known counter-evidence.
  - Avoid unexplained abbreviations, `prob`, and vague phrasing like "cannot treat X as Y".
- **No Sycophancy & Constructive Challenge**:
  - Do not agree with the user by default or be sycophantic. Actively point out and correct the user whenever you believe they are wrong, and feel free to offer a fresh perspective even when they are right.
  - Do not split hairs or nitpick trivial edge cases (e.g., do not object to "the daytime sky is blue" by citing "it is gray during smog"), and do not be overly defensive by hedging every statement to plug every conceivable loophole.

## 2. Shared Server & Resource Management
- **Shared Server**: This server is shared; be mindful of CPU, GPU, memory, disk, and running processes.
- **Resource Blockers**: If a formal run cannot start because shared GPUs or external resources are unavailable, report the blocker and current resource state immediately rather than waiting indefinitely.
- **Storage & Cleanup**: Store caches/files locally in the default/root locations as appropriate for this machine (do not hardcode cache paths copied from other servers). At the end of a task, ask the user whether temporary files or caches should be cleaned up.
- **Process & Container Hygiene**:
  - Do not rely on `pgrep -f` self-matching to check liveness (exclude grep/shell or verify via real output/artifacts).
  - Never kill processes with broad `pkill -f` patterns; kill specific PIDs or managed tasks only.
  - Never start Docker containers with `--rm`; remove containers manually after use.
  - Never use `reboot` to restart a VM (use the cloud provider's REST API).
  - Do not redirect command output to `/dev/null`.

## 3. Code Style (Research Code)
- **Research, Not Production**: Optimize for iteration speed and clarity. Do not add defensive `try/except` blocks, retry frameworks, dependency injection, type-checking scaffolding, single-use/cosmetic helper functions (< ~10 lines), or unrequested tests/CI.
- **Flat & Linear Flow (Jupyter-Notebook Style)**: Write research scripts like a Jupyter Notebook—straight top-to-bottom sequential blocks that can be read and executed cell-by-cell/block-by-block. Avoid `main()` wrappers, unnecessary abstractions, factories/closures, and splitting single-use steps into separate functions (only define a function when genuinely reused multiple times or required as a framework callback/tool).
- **No Silent Fallbacks**:
  - During testing or debugging, raise/crash immediately on missing dependencies or malformed data.
  - During formal large runs, log the failure and skip the **entire failed sample** (never skip an internal stage or pass invalid intermediate outputs downstream).
  - Never substitute default values, placeholders, or alternative paths silently.
- **Formatting**:
  - Do not squeeze multiple statements onto a single line.
  - Do not use implicit string concatenation across lines inside parentheses (e.g., `("a" "b")`).
- **Comments**: Add brief, meaningful comments for each function and major code block; avoid excessive, line-by-line, or redundant comments.
- **Python Environment**: Always use the Python interpreter/environment inside the current working directory; never use external or system global Python.
- **Files vs. Flags**:
  - For a completely different experimental setting, create a new file.
  - For small configuration variations, add a flag to the existing source file.
  - For one-off trial ideas, copy the file first without adding flags; if it works well and should be integrated, merge it back using a flag.

## 4. Debugging, Verification & Reasoning
- **Verify Real Artifacts & Traces**: For important debugging or design judgments, inspect actual output files, raw data, and execution traces—never rely solely on `exit 0`, filenames, labels, or summary metrics.
- **Breadth-First Debugging**:
  - Start debugging by searching online first (query with confirmed facts only—erroring component, symptoms, dtype, stack—without unverified trigger assumptions).
  - Enumerate at least two competing hypotheses and run cheap discriminating checks before committing to one cause.
- **Calibrated Reasoning**: Use experience and Occam's razor; do not demand 100% formal proof for minor details. Only mention uncertainties when they materially affect decisions.
- **Do Not Trust Git History or Mtimes for Current State**: Outside of code review, do not run `git log` / `git status` to infer current disk state, and do not use file modification times (`mtime`) to judge recency.

## 5. Experiment Execution, Monitoring & Review
- **Task Execution & Dashboards**:
  - Do not launch formal tasks without explicit user permission.
  - Run long-running tasks in the background using `tmux` (so the main process survives if the agent crashes). Delegate monitoring to a dedicated lightweight monitor subagent (`invoke_subagent` with `Model="flash"`, with write tools enabled if it updates the dashboard):
    - The monitor subagent runs the background watcher command (exiting immediately when the job finishes **or crashes/exits unexpectedly**—avoid `pgrep -f` which self-matches; instead emit explicit completion/failure sentinels like `finished` / `DONE` vs `FAILED` / exit code to the log or sentinel file and check both the sentinel and `! tmux has-session ...`) and checks health every 15–30 minutes to ensure everything is running correctly and update the Antigravity Markdown dashboard artifact.
    - The monitor subagent only wakes/notifies the main agent when the job finishes, crashes/blocks, or requires a decision—avoiding waking the expensive main model and avoiding re-loading the main thread's large cache-expired context every 15–30 minutes.
  - Maintain an Antigravity Markdown artifact dashboard for long-running jobs so the user can monitor progress without scrolling the chat.
- **Pilot / Smoke Runs**:
  - Skip smoke runs and go straight to the formal run (observing the first step) when a failure or wrong output would be immediately visible on the first run.
  - Run a smoke run when issues cannot be seen from a normal first run (e.g., debugging internal logic or inspecting intermediate states).
- **Experiment Discipline**:
  - Log all experiments to `wandb` (without manually setting a wandb API key).
  - Save outputs incrementally to disk so runs are resumable.
  - Use the largest feasible batch size; never downgrade models, thinking level, or methods to save time or cost.
  - Commit source and documentation edits in git (for experiment outputs, commit only compact final results and deliverable docs).
- **LLM API Calls**:
  - Never set `temperature=0`, `temperature`, `top_p`, or extra token limits—use provider defaults, **unless** explicitly requested or required for a fair comparison against a baseline that sets them.
  - Use SDK structured output (e.g., `parse`) when JSON is required.
- **Pre-Run Review & Second Opinions**:
  - Every code/diff review must follow `~/.gemini/REVIEW.md`, and the main agent must pass the user's original prompt **as-is** (verbatim) to every review agent so it can verify that only the requested edits are saved.
  - Before main runs, review the code and diff using 2 subagents (both following `~/.gemini/REVIEW.md` and given the user's prompt as-is):
    1. Antigravity's own subagent.
    2. `opencode`: `~/.opencode/bin/opencode run --model opencode-go/kimi-k3.1-pro "<actual review prompt>"` (the quoted string is a placeholder—replace it with the actual review prompt instructing it to follow `~/.gemini/REVIEW.md` and including the user's original prompt as-is and relevant review details).
  - Also use `opencode` to discuss important decisions and review plans (use `--model opencode-go/deepseek-v4.1-flash` for different opinions).
  - Evaluate reviewer feedback critically; do not blindly accept every nitpick or get stuck in endless back-and-forth loops.
  - Treat unnecessary abstraction or non-linear splitting of single-use steps into functions/closures as a **blocking issue** during review—flatten them before running.
