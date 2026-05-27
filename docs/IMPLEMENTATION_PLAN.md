# Swamp Construction Kit — Implementation Plan

Companion to `PRD.md`. This is the *how*: architecture, tech stack, data model, schemas, and a phased delivery plan.

## Architecture

```
┌──────────────────────────────────────────────────┐
│  user's browser (any modern)                     │
│   ┌──────────────────────────────────────────┐   │
│   │  SCK web UI                              │   │
│   │   - hub dashboard                        │   │
│   │   - lesson runner (guide pane)           │   │
│   │   - CodeMirror editor pane               │   │
│   │   - xterm.js terminal pane               │   │
│   └──────────────────────────────────────────┘   │
└────────────────────┬─────────────────────────────┘
                     │ HTTP + WebSocket
                     │ (localhost only)
┌────────────────────▼─────────────────────────────┐
│  swamp-construction-kit binary (Deno)            │
│   - HTTP server (static UI + REST + WS)          │
│   - PTY manager (terminal sessions)              │
│   - lesson runner (loads YAML, drives state)     │
│   - validators (audit log + exec + filesystem)   │
│   - project / kit state store (SQLite or JSON)   │
│   - lesson sync (git pull from registry)         │
└────────────────────┬─────────────────────────────┘
                     │ spawn / read
┌────────────────────▼─────────────────────────────┐
│  host filesystem                                 │
│   ~/.swamp-construction-kit/                     │
│     ├── kit-state.db (or .json)                  │
│     ├── lessons/        (synced from registry)   │
│     └── projects/                                │
│         └── <name>/     (real swamp repo)        │
│             ├── .swamp/  (audit, data, etc.)     │
│             ├── models/  vaults/  workflows/     │
│             └── (post-completion) README, etc.   │
└──────────────────────────────────────────────────┘
```

- **Single Deno binary** built via `deno compile --target ...`. One artifact per OS/arch.
- The kit's only persistent state lives under `~/.swamp-construction-kit/`. Nothing scattered elsewhere on the host.
- Container/VM/host is the user's choice. The binary makes no assumptions about its runtime environment beyond a writable home directory + ability to spawn child processes + a network for the lesson registry sync.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | Deno (single compiled binary) | Same ecosystem as swamp; lets the kit import swamp's own Zod schemas for lesson + user-YAML validation. Cross-compile via `deno compile`. |
| HTTP / WS | Deno stdlib (`Deno.serve` + WebSocket upgrade) | No framework dependency for v1. Add Hono/Oak if routing grows. |
| Terminal | xterm.js (browser) + `Deno.Command` with PTY (server) | xterm.js is the de-facto browser terminal. PTY via Deno's process APIs + a thin wrapper. |
| Editor | CodeMirror 6 | Lighter than Monaco, native YAML support, customizable, embeddable. Live validation extension using swamp's Zod schemas. |
| State | SQLite (via `jsr:@db/sqlite` or similar) | Per-project rows, lesson progress, achievements, freshness cache. JSON fallback acceptable for v0 prototype. |
| Lesson schema | Zod | Define once, validate lessons in CI + at runtime + in CodeMirror live. |
| Lesson sync | `git` shell-out (require `git` on host, or bundle `isomorphic-git` if we want zero-dep) | Lessons live in a git repo; sync = `git pull`. |
| UI framework | Vanilla / minimal — Preact or Solid if reactive needs grow | v1 is mostly static panes + lesson state; framework overhead optional. |

## Filesystem layout

```
~/.swamp-construction-kit/
├── kit-state.db                  # SQLite: projects, progress, XP, achievements
├── lessons/                      # git-synced lesson registry
│   ├── .git/
│   ├── fundamentals/
│   │   ├── 01-install/
│   │   │   ├── lesson.yaml
│   │   │   └── step-01.md  step-02.md ...
│   │   └── ...
│   ├── t-local-macos/
│   ├── t-local-linux/
│   ├── t-personal/
│   ├── t1-aws/
│   └── side-quests/
│       ├── sq1-vaults/
│       └── sq3-claude-code/
├── achievements.yaml             # achievement catalog (synced w/ lessons)
└── projects/
    └── <project-name>/
        ├── .swamp/               # real swamp repo state
        ├── models/  vaults/  workflows/
        ├── .sck-state.json       # project's lesson progress, separate from kit-state.db
        └── (post-completion) README.md, CHEATSHEET.md, INSTALL.md, .git/
```

**Design notes:**
- Project workdir contains *both* the real swamp repo *and* a small kit-state file (`.sck-state.json`). The kit-state file is **stripped** at completion-handoff time before the project is "released" (so the exported repo is a clean swamp repo). Actually: keep it in `.gitignore` so it's stripped naturally if user `git init`s. Re-evaluate at impl time whether to keep or remove on handoff.
- Lessons directory is a git checkout. Editing in place = community PR loop. `swamp-construction-kit sync` = `git pull`.

## Lesson schema (v1)

```yaml
# lesson.yaml
id: t-local-macos/02-first-audit
title: "Run your first macOS doctor scan"
track: t-local-macos
order: 2
prerequisites: [t-local-macos/01-install-extension]
estimated_minutes: 8
xp: 50

requires:
  swamp: ">=20260101"
  os: [darwin]
  extensions:
    "@alvagante/macos-doctor": "^2026.05.22"

last_verified: "2026-05-22"   # manual freshness signal

steps:
  - id: pull-extension
    type: command                # command | edit-file | observe
    prose_ref: step-01.md
    push_to_terminal:
      complete: true
      text: "swamp extension pull @alvagante/macos-doctor"
    validation:
      type: audit_event
      event: extension.pull
      match:
        package: "@alvagante/macos-doctor"
    hints:
      - "The command starts with `swamp extension pull`."
      - "The package name is `@alvagante/macos-doctor`."
      - "Full: `swamp extension pull @alvagante/macos-doctor`"

  - id: create-model
    type: edit-file
    prose_ref: step-02.md
    file_template:
      path: "models/sysaudit.yaml"
      content: |
        type: "@alvagante/macos-doctor"
        name: "<FILL_NAME>"
        # add any input fields here
    validation:
      type: file_schema
      path: "models/sysaudit.yaml"
      schema: "swamp.model.input"
      caveats:
        - condition:
            field: "name"
            equals: "sysaudit"
          message: "works, but consider a more descriptive name"
    hints:
      - "Pick any name you like — try something descriptive of what this checks."
      - "Replace `<FILL_NAME>` with an identifier like `my-mac-doctor`."

  - id: run-method
    type: command
    prose_ref: step-03.md
    push_to_terminal:
      complete: false
      text: "swamp model method run <YOUR_MODEL_NAME> audit"
    validation:
      type: audit_event
      event: model.method.run
      match:
        model_type: "@alvagante/macos-doctor"
        method: "audit"

completion:
  awards_achievements: [first-audit]
  unlocks: [t-local-macos/03-read-the-report]
```

**Validation types (v1):**
- `audit_event` — match an event in `.swamp/audit/`
- `file_schema` — file exists at path + parses against named Zod schema
- `file_exists` — file at path exists (no schema check)
- `command_exit` — for kit-pushed commands: exit code matched (auto-tracked)
- `composite` — `all_of` / `any_of` for multi-condition steps

**Step types (v1):** `command` (terminal action), `edit-file` (CodeMirror), `observe` (no validation, user-acknowledges with click).

## Achievement schema (v1)

```yaml
# achievements.yaml
- id: first-audit
  name: "Initiate"
  description: "Ran your first swamp method."
  trigger:
    type: lesson_step_complete
    lesson: t-local-macos/02-first-audit
    step: run-method
  flavor: "// audit log lit up. you're inside."

- id: cve-hunter
  name: "Daemon"
  description: "Found a CVE on your own machine."
  trigger:
    type: lesson_complete
    lesson: t-local-linux/05-dirtyfrag-scan
  flavor: "// scanned, identified, mitigated. respect."
```

## Validation/detection mechanism

Priority order per check:
1. **App-mediated exec** — if the kit pushed the command via terminal injection and got an exit code, use that.
2. **Audit log** — read `.swamp/audit/` for the expected event after each terminal command settles. Files are JSONL; tail + parse.
3. **Filesystem** — `Deno.watchFs` on the project workdir for `edit-file` steps. Re-validate on `.yaml` change.
4. **Composite** — chain via `all_of` / `any_of`.

**Never** scrape terminal output / shell history as source of truth. Use only as soft hint signals if at all.

## Terminal integration

- Server spawns a shell (`$SHELL` or `/bin/bash`) with `cwd` set to the project workdir.
- PTY pair: write → process stdin, read process stdout → WebSocket → xterm.js.
- Bidirectional: browser keystrokes go server → process stdin.
- "Push to terminal" = server writes characters to process stdin, prefixed with a marker so xterm.js can highlight them visually (and so audit code knows "this came from the kit").

## Editor integration

- CodeMirror 6 mounted in a third pane (toggleable; collapsed when no `edit-file` step is active).
- Loads the file at `<workdir>/<path>` from `file_template.path`. Pre-fills with `file_template.content` if file doesn't exist yet.
- Linter extension calls into kit backend to validate against the appropriate Zod schema (`swamp.model.input`, `swamp.workflow`, etc.). Returns squiggle positions + messages.
- Save = write file. `Deno.watchFs` re-fires validation.
- User can also edit via `$EDITOR` in the terminal — same file, same validation triggered on save.

## Lesson sync

- On first launch: bundled snapshot is unpacked into `~/.swamp-construction-kit/lessons/`.
- On subsequent launches: background `git fetch` against the configured registry remote. If updates available, show non-blocking toast: "12 lessons updated. Restart to apply."
- Multi-source: `lessons/.sck-sources.yaml` lists remotes (default = official). Users add community remotes manually for v1.
- `swamp-construction-kit sync` CLI subcommand for explicit pull.

## Freshness signals

Per-lesson badge derivation:
- ✓ green: lesson's `requires` satisfied + `last_verified` within 90d OR CI status green for current swamp version.
- ⚠ amber: any of: version mismatch in `requires`, `last_verified` > 90d, no CI signal.
- ✗ red: CI status red OR lesson explicitly flagged in registry as broken.

CI status is fetched from the lesson registry's GH Actions API (cached locally, refreshed on sync).

## Completion / handoff

When all steps of all required lessons in a track are complete (or user manually triggers "graduate this project"):
1. Generate `README.md`, `CHEATSHEET.md`, `INSTALL.md` into the project workdir.
2. If user requested git: `git init`, stage, first commit with message reflecting the track.
3. If user requested relocate: `cp -r` or `mv` to the target path, update kit-state pointer.
4. Mark project as `completed` in kit-state. Award completion achievements.
5. UI shows the cyberpunk-flavored completion screen with paths and next steps.

## Build & distribution

- `deno compile --target {x86_64-unknown-linux-gnu,aarch64-unknown-linux-gnu,x86_64-apple-darwin,aarch64-apple-darwin}`.
- GitHub Actions builds all four targets per release tag.
- Artifacts attached to GitHub Releases. Per-platform binary + SHA256.
- Codesigning for macOS (required for Gatekeeper happiness post-download). Linux unsigned (norm).
- Version scheme: date-based, matching swamp's own (`YYYYMMDD.HHMMSS.0-sha.XXXX`).

## Phased delivery

### Phase 0 — spike (1–2 weeks)
- Deno binary that serves a localhost HTTP + WS.
- Bare-bones terminal integration (xterm.js + PTY).
- Hardcoded single lesson, JSON state.
- Goal: end-to-end demo of "click command → terminal runs it → audit log read → step marked complete."
- **No** lesson schema, no editor, no UI polish, no sync.

### Phase 1 — v1 alpha (4–6 weeks)
- Lesson schema (Zod) + YAML loader + validator.
- CodeMirror editor pane with swamp-schema validation.
- Hub dashboard + scenario-driven picker.
- Fundamentals track + one full content track (recommend **T_local_macos** first — owner is alvagante, fastest content iteration).
- Static hints, tiered validation, escape options.
- SQLite kit-state.
- XP + 5–10 achievements.
- Cyberpunk visual baseline (palette, typography, dark theme).

### Phase 2 — v1 beta (additional 4–6 weeks)
- Remaining tracks: T_local_linux, T_personal, T1_aws.
- SQ1 (Vaults), SQ3 (Claude Code).
- Lesson sync from a registry repo.
- Freshness badges.
- Completion / handoff (docs generation, git init, relocate).
- CI for lesson schema/syntax tests.

### Phase 3 — v1 release
- Cross-platform binaries via GitHub Actions.
- macOS codesigning.
- Public lesson registry seed with v1 content frozen.
- alvagante public announcement; example42 blog post.

### Phase 4 (post-v1) — v1.5 / v2 territory
- AI-assisted contextual hints (layer on existing lesson schema).
- Runtime CI tests for lessons.
- Brew formula + `deno install` distribution.
- T2 (API integration), T4 (custom extensions), T5 (reports) tracks.
- Windows support.
- Construction-site visualization.
- Localization (start with Italian — author native).

## Open execution questions (resolve before Phase 1 starts)

- **PTY library choice**: native Deno API vs `node-pty` via Node compat vs a custom Rust sidecar. Test on macOS arm64 first.
- **Importing swamp's Zod schemas**: does swamp publish its schema package separately, or do we vendor it? If vendor, version-pin strategy.
- **SQLite vs JSON for kit-state**: SQLite is more honest but adds a dep. JSON is fine for v1 if rows < ~thousands.
- **Lesson registry URL and PR workflow**: where does the lessons repo live? `github.com/alvagante/swamp-construction-kit-lessons`?
- **Codesigning identity**: Apple Developer account, certificate, notarization workflow.
- **swamp install command for lesson 1**: what's the canonical install incantation we teach? Depends on swamp's current install story.
- **Cyberpunk visual identity**: palette + typography + iconography. Could be commissioned or AI-generated and curated.
- **Achievement catalog**: full v1 list with triggers (target 15–25).

## Risks

- **swamp evolves faster than lesson maintenance.** Mitigation: declared compat + freshness badges + CI. Worst case: amber-badged lessons that still work degraded.
- **CodeMirror schema integration is more complex than expected.** Fallback: ship with file-save-time validation only (no live squiggles) in v1, add live in v1.5.
- **PTY across platforms is the classic painful surface.** Mitigation: spike Phase 0 to confirm before committing.
- **AWS track depends on user having AWS creds.** Mitigation: pre-check warning at picker; T_local + T_personal cover users without cloud accounts.
- **Lesson authoring velocity bottleneck.** Mitigation: YAML+md format is AI-authorable; can use Claude to draft from a swamp release delta.
