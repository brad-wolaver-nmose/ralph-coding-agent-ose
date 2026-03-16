# Ralph — Autonomous Coding Agent Loop

Ralph is a bash script that drives Claude CLI in a loop to autonomously implement or review a task list, one story at a time. You describe what you want to build in plain English; Ralph handles the rest.

The Ralph Wiggum Loop was popularized by Australian developer Geoffrey Huntley and named after the character from The Simpsons. If you're interested in Geoffrey's work with Ralph, see: https://ghuntley.com/loop/.

---

## How It Works

1. **Write a feature description** — plain English, no code required. Describe the problem you're solving, the behavior you want, any constraints. Save it as a `.md` or `.txt` file. This is your creative brief.
2. **Create a PRD** in `prd/PRD-TIMESTAMP.md` — run `/prd_create` inside a Claude Code session and point it at your feature file. It reads the file and walks you through a structured Q&A to produce user stories with acceptance criteria checkboxes.
3. **Run Ralph** — `./ralph.sh` calls Claude with a focused prompt on each iteration.
4. Claude implements the first unchecked story, marks it `[x]` when done, and logs progress.
5. Ralph independently verifies tests pass before accepting completion.
6. The loop continues until all stories are done or the iteration limit is reached.

Each Claude invocation starts fresh with no memory of previous iterations. Stories must be small enough to complete in a single context window (~10 minutes of AI work).

All generated source code is written to the `output_ralph/` directory, keeping it separate from Ralph's management files (PRDs, progress logs, etc.).

---

## New to the Terminal? Start Here.

Ralph runs in your terminal — a text window where you type commands directly. If you've never used one before, here's everything you need.

### Opening a terminal

- **macOS:** Press `Cmd+Space`, type "Terminal", press Enter. Or use VS Code's built-in terminal (`Ctrl+`` `).
- **Windows:** Install [Windows Terminal](https://aka.ms/terminal) from the Microsoft Store, plus Git Bash or WSL2 (recommended — PowerShell alone won't work with Ralph).
- **Linux:** Press `Ctrl+Alt+T` on Ubuntu/Debian, or right-click the desktop → "Open Terminal".

### Essential commands

```bash
pwd              # Where am I? Prints current directory path
ls               # List files and folders here
ls -la           # List everything, including hidden files, with details
cd projects      # Move into the 'projects' folder
cd ..            # Go up one folder
cd ~             # Go to your home directory
mkdir ralph-demo # Create a new folder named ralph-demo
cp file.txt copy.txt  # Copy a file
mv old.txt new.txt    # Rename (or move) a file
rm file.txt           # Delete a file (no undo — be careful)
cat file.txt          # Print a file's contents to the terminal
nano feature.md       # Open a file in a terminal editor (save: Ctrl+O → Enter; exit: Ctrl+X)
code .           # Open current folder in VS Code
```

### A note on paths

On macOS and Linux, folders are separated by `/` (forward slash); on Windows, by `\` (backslash). The symbol `~` is shorthand for your home directory (`/Users/yourname` on Mac, `/home/yourname` on Linux). A path starting with `/` or `~` is *absolute* — it works from anywhere. A path without a leading slash is *relative* — it's interpreted from wherever you currently are. When in doubt, `pwd` shows you where you are.

### VS Code: your best friend here

Download VS Code free at https://code.visualstudio.com — works on Mac, Windows, and Linux.

- **Open a folder:** File → Open Folder (or drag the folder onto the VS Code icon)
- **Create a new file:** Click the New File icon in the Explorer panel (left sidebar)
- **Built-in terminal:** View → Terminal, or `Ctrl+`` ` — this is a real terminal; you can run Ralph from here

On macOS, after installing VS Code: press `Cmd+Shift+P`, type "shell command", and click **Install 'code' command in PATH**. This lets you type `code .` from any terminal to open that folder in VS Code.

---

## Setting Up Your Environment

### Step 1: Get an Anthropic account

Sign up at https://claude.ai.

**Plan recommendations:**
- *Claude Pro* ($20/mo) — works for light use; will hit rate limits on longer Ralph runs
- *Claude Max 5×* ($100/mo) — recommended for most Ralph projects
- *Claude Max 20×* ($200/mo) — for intensive all-day coding sessions

See current plans: https://claude.ai/upgrade

### Step 2: Install VS Code

Download from https://code.visualstudio.com and run the installer for your OS.

After installing on macOS: open VS Code → `Cmd+Shift+P` → type "shell command" → click **Install 'code' command in PATH**.

### Step 3: Install Node.js

Claude Code CLI requires Node.js. Download the LTS version from https://nodejs.org — it installs both `node` and `npm`.

Verify the install:
```bash
node --version
npm --version
```

Both should print version numbers. (macOS alternative if Homebrew is installed: `brew install node`.)

### Step 4: Install Claude Code CLI

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:
```bash
claude --version
```

Authenticate by running `claude` and following the browser prompt to sign in with your Anthropic account.

Docs: https://docs.anthropic.com/en/docs/claude-code

### Step 5: Install jq

`jq` is a JSON processor required by `ralph.sh`.

```bash
# macOS (with Homebrew)
brew install jq

# macOS (without Homebrew — install Homebrew first)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
# then: brew install jq

# Ubuntu / Debian / WSL2
sudo apt-get install jq

# Windows (Git Bash)
# Download from https://jqlang.github.io/jq/download/
```

Verify: `jq --version`

### Step 6: Set up a git repository

Ralph uses git to roll back failed changes, so a git repo is required.

```bash
# Starting fresh
mkdir my-project
cd my-project
git init

# Cloning an existing repo
git clone https://github.com/YOUR-USERNAME/your-repo.git
cd your-repo
```

Install git if needed: https://git-scm.com/downloads

### Step 7: Copy ralph.sh into your project

```bash
cp /path/to/ralph.sh ./ralph.sh
chmod +x ralph.sh    # Make it executable
```

Also copy `.claude/commands/prd_create.md` and `.claude/commands/code_review.md` into the same folder structure in your project if you want the slash commands.

---

## Requirements

- [Claude Code CLI](https://github.com/anthropics/claude-code) installed and authenticated
- `jq` installed
- A git repository (Ralph uses `git checkout`/`git clean` to roll back failed changes)

See **Setting Up Your Environment** above for full installation instructions.

---

## Files

| File | Description |
|------|-------------|
| `ralph.sh` | Main script — autonomous coding agent loop |
| `archive/` | Older versions (`ralph_enhanced.sh`, `ralph_fixed.sh`, etc.) |
| `.claude/commands/prd_create.md` | Claude slash command: interactive PRD generator |
| `.claude/commands/code_review.md` | Claude slash command: generates a code review checklist for Ralph to execute |

---

## Quickstart

### 1. Describe What You Want to Build

Before generating a PRD, write a plain-English description of what you want to build. Don't worry about structure — this is your creative brief, not a technical spec. Save it as a `.md` or `.txt` file anywhere in your project.

**What to include:**
- The problem you're solving (one paragraph)
- The behavior you want (bullet points work well)
- Any specific constraints, technology choices, or things it must *not* do
- Whatever feels natural — `/prd_create` will ask follow-up questions to fill in the gaps

**Example (`my-feature.md`):**
```
I want to add a daily weather summary email to the app.

The email should go out each morning at 7am with yesterday's high/low temperatures,
total rainfall, and a simple "conditions" label (sunny, cloudy, rainy).
Users can opt in or out in their profile settings. Emails should stop
immediately when a user opts out — no delay.
```

Then pass it to `/prd_create`:
```
/prd_create my-feature.md
```

### 2. Create a PRD

Use the `/prd_create` slash command inside a Claude Code session (opened in your project directory) to generate a structured PRD. There are three ways to invoke it:

---

**Option A — Pass a file path** (recommended if you wrote a feature description)

```
/prd_create path/to/my-feature.md
```

Claude reads the file and jumps straight to a guided Q&A — no copy-pasting needed.

---

**Option B — Interactive (no arguments)**

```
/prd_create
```

Claude asks you to describe your feature in the conversation, then walks you through a guided Q&A (minimum 7 questions, grouped by topic). Best for thinking out loud.

---

**Option C — Inline text**

```
/prd_create Add a dark mode toggle that persists in localStorage
```

Claude treats the text as your initial description and goes straight to questions.

---

All three options follow the same structured Q&A and produce the same output: `prd/PRD-YYYYMMDD-HHMM.md` saved in your project directory, with `prd/`, `progress/`, `state/`, `log/`, `code_review/`, and `output_ralph/` directories created automatically.

---

**Writing a PRD manually** is also supported. Each user story needs unchecked acceptance criteria:

```markdown
### US-001: Add status column to database
**Description:** As a developer, I need a status field on tasks.

**Acceptance Criteria:**
- [ ] Add `status` column with values 'pending' | 'active' | 'done'
- [ ] Migration runs successfully
- [ ] Typecheck passes
```

### 3. Run Ralph

```bash
./ralph.sh [--model MODEL] [ITERATIONS] [SLEEP] [DOC_PATH] [MAX_TASK_TRIES] [TEST_CMD]
```

All arguments are optional:

| Argument | Default | Description |
|----------|---------|-------------|
| `--model MODEL` | claude default | Claude model to use (see **Choosing a Model** below) |
| `ITERATIONS` | `10` | Max loop iterations before stopping |
| `SLEEP` | `2` | Seconds to wait between iterations |
| `DOC_PATH` | most recent file in `prd/` | Path to your task list file |
| `MAX_TASK_TRIES` | `3` | Times to retry a failing task before skipping |
| `TEST_CMD` | auto-detect | Command to run tests (e.g. `pytest`, `npm test`) |

**Examples:**

```bash
# Use all defaults (auto-detects most recent prd/*.md, auto-detects tests)
./ralph.sh

# 20 iterations, explicit PRD path
./ralph.sh 20 2 prd/PRD-20260227-1430.md

# Specify a model
./ralph.sh --model claude-sonnet-4-6 20 2 prd/PRD-20260227-1430.md

# Haiku for faster/cheaper runs on simple tasks
./ralph.sh --model claude-haiku-4-5-20251001 10 2 prd/PRD-20260227-1430.md

# Explicit test command
./ralph.sh 20 2 prd/PRD-20260227-1430.md 3 "npm test"
```

### 4. Monitor Progress

Ralph creates timestamped files in dedicated directories each run:

- `progress/progress-TIMESTAMP.txt` — human-readable log written by Claude each iteration
- `state/state-TIMESTAMP.json` — current task and attempt count (deleted on completion)
- `log/log-TIMESTAMP.jsonl` — structured event log for the full run

---

## Choosing a Model

Pass `--model` to control which Claude model Ralph uses. If omitted, Claude Code uses its default (currently Sonnet-class).

| Model | Flag value | Best for |
|-------|-----------|----------|
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Most Ralph projects — balanced speed, quality, and cost |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Simple tasks, fast iteration, lower cost; least likely to hit rate limits |
| Claude Opus 4.6 | `claude-opus-4-6` | Complex or ambiguous tasks that need deeper reasoning |

### Model recommendations by task and account type

| Task | Pro account | Max account |
|------|-------------|-------------|
| Git operations (add, commit, push) | Haiku or Sonnet | Haiku or Sonnet |
| Developing your input prompt / task list | Opus (high-complexity reasoning) | Opus |
| Running `/prd_create` | Opus | Opus |
| Ralph coding run | Sonnet (Sonnet 4.6 current as of Mar 2026) | Opus (token budget allows it) |
| Code review | Sonnet 4.6 | Opus |

**Pro tip — use `/plan` mode when drafting your input prompt.** Anthropic's own developers use plan mode for all coding work; it's the right tool for thinking through requirements before writing anything. Switch to normal mode before running `/prd_create` or `/code_review` — those commands can sometimes get stuck in plan mode.

---

## Code Review Workflow

Ralph can also perform systematic code reviews. The process has two phases:

### Phase 1: Generate and run the review

```bash
# In Claude, generate the checklist
/code_review

# Then run Ralph against it
./ralph.sh 65 2 code_review/CODE_REVIEW_CHECKLIST-20260227-1430.md
```

This creates `code_review/REVIEW_FINDINGS-TIMESTAMP.md` with categorized findings (type safety, PRD compliance, error handling, security, code quality).

### Phase 2: Fix findings (optional)

```bash
# In Claude, generate a fix PRD from the findings
/code_review --generate-fixes

# Then run Ralph against it
./ralph.sh 30 2 code_review/CODE_FIXES_PRD-20260227-1430.md
```

---

## Story Sizing — The Number One Rule

**Each story must be completable in one context window.**

Ralph spawns a fresh Claude instance per iteration with no memory of previous work. If a story is too large, Claude runs out of context mid-task and produces broken or incomplete code.

**Right-sized:**
- Add a database column and migration
- Add a single UI component to an existing page
- Update a server action with new logic

**Too big — must split:**

| Too Big | Split Into |
|---------|-----------|
| "Build the dashboard" | Schema, queries, UI components, filters |
| "Add authentication" | Schema, middleware, login UI, session handling |
| "Refactor the API" | One story per endpoint or pattern |

**Rule of thumb:** If you can't describe the change in one sentence without using "and", it's too big.

---

## How Ralph Handles Failures

- If a task fails, Claude logs the error and a different approach to the progress file
- Ralph retries up to `MAX_TASK_TRIES` times per task
- On each retry, Claude is told which attempt it is and instructed to try a different approach
- If a task exceeds max tries, Ralph skips it, rolls back code changes in `output_ralph/`, and continues
- Skipped tasks are reported in the final summary

### Rate Limit Handling

If you hit your Claude usage limit mid-run, Ralph detects the "You've hit your limit" message and automatically pauses. It parses the reset time from the error (e.g., "resets 12pm"), calculates the wait, and sleeps in 5-minute intervals with countdown updates. When the limit resets, Ralph resumes exactly where it left off — no retries are consumed and no progress is lost.

This makes Ralph well-suited for **Pro account users** with limited token quotas: you can kick off a run, step away from the keyboard (AFK), and Ralph will work through tasks until it hits the limit, wait it out, and pick back up automatically — no manual intervention needed. A Pro account is enough; you don't need a Max account to run Ralph end-to-end.

**Max account users** benefit too. Max accounts carry larger rate limits, but long or complex runs can still hit them. Ralph handles those the same way — it pauses and resumes without losing your place.

---

## Stopping Ralph

Press **Ctrl+C** to interrupt Ralph at any time. If Ralph is in the middle of a Claude invocation, it may take a minute or two for the current Claude process to finish before the script exits — this is normal. Just hold tight after pressing Ctrl+C and it will stop.

---

## Runtime Files

Ralph creates these files at runtime (one set per run, never overwritten):

```
output_ralph/                     # Generated source code — written by Claude during ralph runs
  src/                            # (structure mirrors your project)

prd/                              # PRD files — created by /prd_create
  PRD-20260227-1430.md

code_review/                      # Review artifacts — created by /code_review
  CODE_REVIEW_CHECKLIST-20260227-1430.md
  REVIEW_FINDINGS-20260227-1430.md
  CODE_FIXES_PRD-20260227-1430.md

progress/                         # Human-readable progress logs
  progress-20260227-1430.txt

state/                            # Ralph state (deleted on clean completion)
  state-20260227-1430.json

log/                              # Structured event logs
  log-20260227-1430.jsonl

.ralph_test_output.txt            # Last test run output (temporary)
```

---

## Recommended `.gitignore` entries

```
state/
log/
.ralph_test_output.txt
```

`prd/`, `progress/`, `code_review/`, and `output_ralph/` are worth keeping in version control — they serve as a useful implementation history.
# ralph-coding-agent-ose
