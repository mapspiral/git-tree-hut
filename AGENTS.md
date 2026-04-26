# Git Tree Hut — Agent Instructions

Cross-platform desktop application for browsing local Git repositories.
Stack: **Tauri v2 + React 18 + TypeScript 5 + Rust** — macOS and Linux.

---

## Operating model

All feature work is **spec-driven** and moves through a fixed pipeline:

```
backlog → spec-ready → arch-ready → impl-ready → tests-ready → review-approved → released
```

Each stage is enforced by a GitHub issue label. Never skip a stage.
Each stage is handled by a dedicated agent via a slash command.

| Stage | Command | Agent |
|---|---|---|
| Write spec | `/plan <issue>` | `planner` |
| Design architecture | `/arch <issue>` | `architect` |
| Implement | `/implement <issue>` | `implementer` |
| Test | `/test <issue>` | `tester` |
| Review | `/review <issue>` | `reviewer` |
| Release | `/release <version>` | `release-engineer` |
| Backlog status | `/backlog` | `build` |

---

## Repository layout (target state)

```
git-tree-hut/
├── src/                    # React/TypeScript frontend
│   ├── components/         # UI components (one folder per component)
│   ├── lib/
│   │   └── commands.ts     # ALL Tauri invoke() calls live here only
│   └── main.tsx
├── src-tauri/              # Rust/Tauri backend
│   ├── src/
│   │   ├── main.rs         # Tauri builder + command registration
│   │   ├── commands/       # One module per feature area
│   │   └── domain/         # Business logic, no Tauri imports
│   ├── Cargo.toml
│   └── tauri.conf.json
├── docs/
│   ├── specs/              # One .md spec per issue, written by planner
│   └── adr/                # Architecture decision records, written by architect
├── .opencode/
│   ├── agents/             # Role agent definitions
│   └── commands/           # Slash command definitions
├── .github/workflows/      # CI and release workflows
├── opencode.json           # Project OpenCode config
├── AGENTS.md               # This file
└── CHANGELOG.md
```

---

## Key non-obvious facts

### IPC boundary
- `src/lib/commands.ts` is the **only** file that may call `invoke()`. Components import from there.
- All Tauri commands return `Result<T, String>` — never `anyhow::Error` at the boundary.
- Never `unwrap()` or `expect()` in a command handler path.

### Git operations
- All Git work uses the `git2` crate. Never shell out to `git` with user-supplied input.
- Path inputs from the user are untrusted — validate before passing to `git2`.

### Build commands
```bash
# Frontend
pnpm tsc --noEmit          # Type-check (no output)
pnpm vitest run            # Run TS tests
pnpm prettier --write src/ # Format

# Rust (run from src-tauri/)
cargo check                # Fast compile check
cargo test                 # Run tests
cargo clippy -- -D warnings  # Lint (must be warning-free)
cargo fmt                  # Format

# Full dev build
pnpm tauri dev             # Starts both frontend dev server and Tauri
```

### Release
- Releases are triggered by pushing a `v*.*.*` tag to `main`.
- Three files must have matching versions: `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`, `package.json`.
- The GitHub Actions `release.yml` workflow uses `tauri-action` to produce binaries — never upload binaries manually.

### Specs and ADRs
- Every spec lives in `docs/specs/<issue-number>-<slug>.md`.
- Every ADR lives in `docs/adr/<issue-number>-<slug>.md`.
- These files are updated in-place as the feature progresses; don't create duplicates.

### Agents
- Agents are defined in `.opencode/agents/*.md`.
- `planner`, `architect`, `tester`, `reviewer`, `release-engineer` are all `subagent` mode.
- The `reviewer` agent has `edit: deny` — it never modifies files.

### Labels required on GitHub
The pipeline depends on these labels existing in the repo:
`backlog`, `spec-ready`, `arch-ready`, `impl-ready`, `tests-ready`, `review-approved`, `changes-requested`, `bug`, `enhancement`, `milestone:v0.1`

### Platform targets
- macOS: `aarch64-apple-darwin` + `x86_64-apple-darwin` (universal binary via `tauri-action`)
- Linux: `x86_64-unknown-linux-gnu`
- Windows is **not** a target.

---

## Starting a new feature session

1. Run `/backlog` to see current pipeline state.
2. Pick the highest-priority issue in the earliest stage.
3. Run the corresponding command (e.g. `/plan 5`).
4. The agent will tell you what it did and what comes next.

Do not start implementation without a spec. Do not merge without `review-approved`.
