# Team AI Coding Setup & Workflow Guide (Claude Code, Antigravity, Codex, Copilot, OpenCode)

Welcome! This guide sets up your AI coding assistant so it writes code that actually matches our codebase, tests its own work, and doesn't waste time guessing.

### Supported Harnesses
- **Claude Code** (`.claude/agents/`, `.claude/commands/`, `.claude/skills/`)
- **Antigravity CLI** (`.agents/agents/`, `.agents/skills/`)
- **OpenAI Codex CLI** (`.codex/config.toml`, `.codex/agents/`, `.agents/skills/`)
- **GitHub Copilot** (`.github/agents/*.agent.md`, `.github/prompts/*.prompt.md`, `.github/skills/`)
- **OpenCode** (`.opencode/agents/`, `.opencode/commands/`, `.opencode/skills/`)

### What You Get
1. **Browser, Design & Docs Tools (installed once / via skill):**
   - **Playwright (MCP):** Lets the AI open your running app in a real browser and run E2E tests.
   - **Figlens (Offline `.fig` Skill + optional MCP):** Lets the AI read saved local `.fig` files (`File > Save local copy`) directly via `@runkids/figlens` — no Figma account, Dev Mode seat, or API token required.
   - **Internal Atlassian (`internal-atlassian-mcp`):** Lets the AI read internal Confluence pages (requirements, TSDs, API contracts) using your Atlassian username/password (prompted during `--mcp` install, stored only in your local user MCP config).
2. **Your AI Team (installed inside each project repo):**
   - **Grill-Me (`/grill-me`):** Clarifies gaps before coding, writes a resumable vertical-slice checklist spec (`.agents/specs/<feature>.md`), asks if you want to start implementing (**Yes/No** → **Unit / E2E / Both** → **Test URL**), and seamlessly launches automatic slice-by-slice implementation.
   - **Architect (`architect`):** Strictly read-only orchestrator — runs pre-flight checks (`git status` + E2E URL reachability), executes or resumes unchecked slices sequentially, delegates code & report writes to `coder`/`tester`, and verifies `git diff`.
   - **Coder (`coder`):** Implements each slice (plus unit tests when requested), runs type-check/lint/unit tests, appends Unit test scenarios to `.agents/reports/<feature>-test-report.md`, and checks off completed slices.
   - **Tester (`tester`):** Writes and runs **Playwright E2E tests** (`.spec.ts`), runs visual comparison against local `.fig` frames when present, appends E2E/Visual scenarios to `.agents/reports/<feature>-test-report.md`, and checks off verified slices.
   - **Retro (`/retro`):** Saves lessons learned into `AGENTS.md` / `docs/agents/` so the AI doesn't repeat the same mistake twice.

> **Language support:** `grill-me`, `architect`, `coder`, and `retro` are **programming-language agnostic** — they inspect your repo's `AGENTS.md` / `CLAUDE.md` / `.github/copilot-instructions.md` and manifests (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.) and run whatever test/check commands your project uses. Only `tester` (Playwright E2E) and the optional MCPs are web/UI-specific.

---

## Step 1: Check Prerequisites

Open your terminal and check you have **Node.js 20 or newer**:

```bash
node -v
```

*(If it's below `v20`, install Node 20+ via `nvm` or the Node.js website.)*

Make sure you also have at least one assistant installed:
- **Claude Code** (`claude --version`),
- **Antigravity CLI** (`agy --version`),
- **OpenAI Codex CLI** (`codex --version`),
- **GitHub Copilot** (`copilot --version` or VS Code Copilot), or
- **OpenCode** (`opencode --version`)

---

## Step 2: Run the Setup Command

Open your terminal, `cd` into your project folder, and run **one** of these commands:

### Option A: Full setup (First time on a new laptop)
Installs the Playwright, offline Figlens, and `internal-atlassian-mcp` MCPs globally + adds the AI team & skills to your current project. It will prompt you for your Atlassian/Confluence MCP URL, username, and password (password input is hidden; leave the URL blank to skip `internal-atlassian-mcp`):

```bash
npx github:ayubial/ai-kit --mcp

# Or pre-fill the MCP URL via flag (will still prompt securely for username/password)
npx github:ayubial/ai-kit --mcp --atlassian-url https://your-internal-host/mcp-atlassian/mcp
```
*(For CI/non-interactive use, `--atlassian-user` and `--atlassian-pass` are also supported, though interactive prompts are recommended so passwords don't stay in shell history.)*

### Option B: Project setup only (Recommended if you already have MCPs or only want skills)
Installs the AI agents, commands, and skills (including the `figlens` CLI skill) into the current project:

```bash
npx github:ayubial/ai-kit
```

### Option C: Install for specific assistant(s)
By default, `ai-kit` sets up **all** supported assistants (`claude`, `antigravity`, `codex`, `copilot`, `opencode`). Use `--target` to pick one or a comma-separated list:

```bash
# Antigravity only (project agents + skills)
npx github:ayubial/ai-kit --target antigravity

# Claude Code only (with Playwright + Figlens MCP)
npx github:ayubial/ai-kit --target claude --mcp

# Codex CLI only (project agents + skills)
npx github:ayubial/ai-kit --target codex

# GitHub Copilot only (agents + prompts + skills)
npx github:ayubial/ai-kit --target copilot

# OpenCode only (agents + commands + skills)
npx github:ayubial/ai-kit --target opencode

# Multiple targets together
npx github:ayubial/ai-kit --target codex,copilot,opencode --mcp
```

### Want to preview first without changing anything?
```bash
npx github:ayubial/ai-kit --dry-run
```

### Want to update an existing project to the latest version?
Add `--force` to overwrite old agent files:
```bash
npx github:ayubial/ai-kit --force
```

---

## Step 3: Verify Everything Works

1. **Restart** your terminal / AI assistant in the project folder.
2. **Check MCP tools (if you ran `--mcp`):**
   - **Claude Code:** run `claude mcp list` → you should see `playwright`, `figlens`, and `internal-atlassian-mcp`.
   - **Antigravity:** type `/mcp` → you should see `playwright`, `figlens`, and `internal-atlassian-mcp`.
   - **Codex CLI:** run `codex mcp list` (or `/mcp` inside a session) → you should see `playwright`, `figlens`, and `internal-atlassian-mcp`.
   - **GitHub Copilot:** type `/mcp` in Copilot CLI (or check `~/.copilot/mcp-config.json`) → you should see `playwright`, `figlens`, and `internal-atlassian-mcp`.
   - **OpenCode:** run `opencode mcp list` (or check `~/.config/opencode/opencode.json`) → you should see `playwright`, `figlens`, and `internal-atlassian-mcp`.
3. **Check Agents:**
   - **Claude Code:** type `/architect` or `/grill-me` inside a session.
   - **Antigravity:** type `@architect`, `@coder`, `@tester`, or `/grill-me`.
   - **Codex CLI:** reference `@architect` / `@coder` / `@tester` or invoke skills (`$grill-me`, `$architect-workflow`, `$retro`).
   - **GitHub Copilot:** use `/agent` (or `@architect`, `@coder`, `@tester`) and `/grill-me` / `/architect` / `/retro`.
   - **OpenCode:** use `@architect` / `@coder` / `@tester` and `/grill-me` / `/architect` / `/retro`.

---

## Step 4: How to Use It (Daily Workflow)

> **Golden Rule:** Don't ask the AI to build a huge feature in one giant prompt. Let `grill-me` break it into small vertical slices first — then let the workflow implement, verify, and report every slice automatically.

```text
Idea / Confluence / .fig
   └─▶ grill-me (clarify gaps → save checklist spec in .agents/specs/<feature>.md)
         └─▶ Handoff prompts: Implement now? (Yes/No) → Unit / E2E / Both → Test URL (if E2E)
               └─▶ Pre-flight checks (git status + E2E URL reachability)
                     └─▶ architect → coder → tester (loop every unchecked slice [ ] → [x])
                           └─▶ .agents/reports/<feature>-test-report.md (all Unit/E2E/Visual scenarios)
                                 └─▶ /retro (optional: capture lessons in AGENTS.md)
```

### Step 4.1 — Clarify & Auto-Implement (`grill-me` — Recommended Default)
Before writing any code, let the AI interview you on gaps only (loading states, errors, API shapes, permissions).

`grill-me` **auto-triggers** when you share a Confluence URL, API contract, `.fig` design file, or a feature request with unstated edge cases—or you can invoke it explicitly:

- **Claude Code / GitHub Copilot / OpenCode:** Just paste your feature / Confluence / `.fig`, or run `/grill-me Add a "Cancel Order" button on the order detail page`
- **Antigravity:** Just paste your feature / Confluence / `.fig`, or run `/grill-me Add a "Cancel Order" button on the order detail page` (or say `Use the grill-me skill: ...`)
- **Codex CLI:** Just paste your feature / Confluence / `.fig`, or run `$grill-me Add a "Cancel Order" button on the order detail page`

| Prompt type | Auto-triggers `grill-me`? | Example |
| :--- | :--- | :--- |
| **Confluence URL + `.fig` file** | **Yes** | `Implement this: https://.../wiki/... and .agents/designs/checkout.fig` |
| **`.fig` design file** | **Yes** | `Build the promo modal from .agents/designs/promo.fig in apps/web` |
| **New feature with open edge cases** | **Yes** | `Add a "Cancel Order" button on the order detail page` |
| **Existing spec file (start/resume)** | **No** (goes to `architect`) | `Resume .agents/specs/cancel-order.md` |
| **Clear bug fix or small refactor** | **No** (goes to `architect`/`coder`) | `Fix null check on user.phone in src/utils/format.ts line 42` |

**Seamless handoff after answering questions:**
1. The AI saves a vertical-slice checklist spec to `.agents/specs/<feature>.md` (`- [ ] Slice 1`, `- [ ] Slice 2`, ...).
2. It asks whether to proceed with implementation right away (**Yes / No**).
3. If **Yes**, it asks whether to create **Unit testing**, **E2E testing**, or **Both**.
4. If **E2E testing** or **Both** is selected, it asks for the **test URL** (e.g., `http://localhost:3000`).
   - *Make sure your app's dev server (e.g., `npm run dev`) is running in another terminal tab — `tester` will not start it for you.*
5. It runs **pre-flight checks** (`git status --short` + E2E URL reachability), then transitions into `architect` → `coder` → `tester` and implements **every unchecked slice sequentially**:
   - Each verified slice is checked off (`- [x]`) in `.agents/specs/<feature>.md`, so interrupted runs can resume cleanly later.
   - `coder` and `tester` append structured scenario results (`PASS` / `FAIL`) to `.agents/reports/<feature>-test-report.md` (covering Unit, E2E, or Both).
   - If the spec came from a local `.fig` file and E2E is enabled, `tester` exports the `.fig` frame reference, captures a Playwright screenshot, compares them, and logs a `Visual` check row in the test report.

> **Small or unambiguous task?** You can skip `/grill-me` and go straight to `architect` if the requirements are already crystal clear (e.g., a straightforward bug fix, refactor, or single small slice with no open design questions). Still use `/grill-me`—even on small tasks—when there are unstated edge cases (UI states, error handling, permissions, API shapes) or when starting from a `.fig` design or Confluence link.

---

### Step 4.2 — Manual Start or Resume (`architect` → `coder` → `tester`)
Use `architect` directly whenever you:
- Answered **No** after `grill-me` and want to implement the spec later,
- Need to **resume** an interrupted multi-slice run (`architect` automatically skips already-checked `- [x]` slices), or
- Skipped `grill-me` for a small, clear task.

If E2E testing is included, **start your app's dev server first** (e.g., `npm run dev`) in another terminal tab.

- **Claude Code:**
  ```text
  /architect Implement all remaining unchecked slices from .agents/specs/<feature>.md.
  Include both Unit and E2E testing against http://localhost:<port>.
  ```

- **Antigravity:**
  ```text
  @architect resume .agents/specs/<feature>.md and implement all remaining unchecked slices.
  Delegate coding + unit tests to @coder and Playwright E2E testing (http://localhost:<port>) to @tester.
  ```

- **Codex CLI:**
  ```text
  $architect-workflow Resume .agents/specs/<feature>.md and implement all remaining unchecked slices.
  Delegate coding + unit tests to @coder and Playwright E2E testing (http://localhost:<port>) to @tester.
  ```

- **GitHub Copilot:**
  ```text
  /architect Resume .agents/specs/<feature>.md and implement all remaining unchecked slices.
  Delegate coding + unit tests to @coder and Playwright E2E testing (http://localhost:<port>) to @tester.
  ```

- **OpenCode:**
  ```text
  /architect Resume .agents/specs/<feature>.md and implement all remaining unchecked slices.
  Delegate coding + unit tests to @coder and Playwright E2E testing (http://localhost:<port>) to @tester.
  ```

**What happens behind the scenes:**
1. `architect` (read-only) runs pre-flight checks (`git status` + E2E URL reachability), reads `AGENTS.md` / `CLAUDE.md` / `.github/copilot-instructions.md`, skips completed `[x]` slices, and drafts a strict contract for each remaining slice.
2. `coder` implements the slice, runs type-checks/lint/unit tests, appends **Unit** test scenarios to `.agents/reports/<feature>-test-report.md`, checks off `- [x]` in the spec (if no E2E follows), and returns a compact scenario summary.
3. `architect` inspects `git diff` to verify scope, conventions, and backward compatibility.
4. `tester` writes and runs the Playwright E2E test (plus `.fig` visual comparison if a `.fig` reference exists, up to 2 fix cycles with `coder`), appends **E2E** / **Visual** scenarios to `.agents/reports/<feature>-test-report.md`, and checks off `- [x]` in `.agents/specs/<feature>.md`.

**Generated artifacts per feature:**
- **Spec & progress checklist:** `.agents/specs/<feature>.md` (`- [ ]` / `- [x]` per slice)
- **Consolidated test report:** `.agents/reports/<feature>-test-report.md` — Markdown table (`Slice | Test Type | Scenario | Status | Notes`) covering all **Unit**, **E2E**, and **Visual** tests with overall `PASS` / `FAIL` totals.

---

### Step 4.3 — Start from Confluence & Offline Figma (`.fig`) (Optional)
1. In Figma, click **File → Save local copy...** and save the `.fig` file locally (e.g. `.agents/designs/feature.fig`, and add `*.fig` to `.gitignore` so large binary files aren't committed).
2. Pass your Confluence requirement/API contract URLs and `.fig` path directly in chat (`grill-me` auto-triggers on Confluence URLs / `.fig` files, or you can invoke `/grill-me` / `$grill-me` explicitly):
   ```text
   /grill-me
   Requirement: <Confluence URL>
   API Contract: <Confluence URL>
   Design: .agents/designs/feature.fig (Frame: <frame name or node-id>)
   Target: <target-path>
   ```
   The assistant will fetch the Confluence docs (if Confluence MCP is configured), inspect the `.fig` file offline via `figlens`, cross-check against the codebase, ask only about unresolved gaps, save `.agents/specs/<feature>.md` (with `.fig` frame/node IDs), and prompt you to launch implementation + testing. When E2E is enabled, `tester` also compares Playwright screenshots against the exported `.fig` reference frame.

---

### Step 4.4 — Save Lessons Learned (`/retro`)
Did the AI make a silly mistake (like importing from the wrong folder or using an old helper)? Once your feature works, run:

- **Claude Code:** `/retro`
- **Antigravity:** `Run the retro skill on this session`
- **Codex CLI:** `$retro`
- **GitHub Copilot:** `/retro`
- **OpenCode:** `/retro`

It will propose a 1–2 line update to `AGENTS.md` (or `docs/agents/`) so **everyone on the team** benefits next time.

---

## Troubleshooting

| Problem | How to fix it |
| :--- | :--- |
| **`npx` asks to install or hangs** | Check you are on Node >= 20 (`node -v`) and connected to your office VPN/proxy if required. |
| **MCP tool shows "Failed"** | Restart your AI assistant completely. |
| **`figlens` can't find a frame or `.fig` file** | Verify the `.fig` path exists (exported via Figma **File → Save local copy...**) and run `npx @runkids/figlens tree <file.fig> --depth 2`. |
| **`tester` says "connection refused" or pre-flight URL check fails** | Start your app's dev server (`npm run dev`) in another terminal tab before running E2E tests. |
| **Multi-slice run stopped midway** | Re-run `architect` pointing at `.agents/specs/<feature>.md` — already-completed `[x]` slices are skipped automatically. |
| **Agents don't appear** | Make sure you opened your assistant inside the project root (the folder containing `.claude/`, `.agents/`, `.codex/`, `.github/`, or `.opencode/`). |
