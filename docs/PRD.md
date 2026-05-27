# Swamp Construction Kit — PRD

## One-liner

A local, gamified guided-lab webapp that takes a user from "I've never used swamp" to "I have a working swamp repo that does something useful for me" via real commands in a real terminal.

## Problem

Swamp is powerful but its surface area (models, methods, workflows, vaults, CEL, extensions, reports, the registry, the audit log) is wide enough that new users don't know where to start, and don't get to a "this is useful for *me*" moment fast enough.

Existing onboarding is reference-shaped (docs, skills, CLI help). What's missing is a scenario-driven, hands-on, guided path that pushes the user through real swamp commands against real outcomes — not a tutorial they read, a workshop they do.

## Audience

**Primary target:** infra / DevOps / platform engineers evaluating swamp for real work. Comfortable in terminals, allergic to cheerleading, expect to be respected as peers.

**Secondary target:** curious developers with adjacent backgrounds (backend, SRE, security) who want a low-friction entry point.

**Anti-targets:**
- Complete coding beginners — the kit assumes shell literacy.
- Existing swamp power users — the kit is onboarding-shaped, not a daily-driver UI.
- Conference-booth tire-kickers as the primary design target — they're welcome but the kit is not optimized for 5-minute demos.

## Primary goal

User finishes a project — a real swamp repo on their host, with at least one working model and/or workflow that produces a useful outcome for *their* domain (local security checks, AI news digest, AWS inventory, etc.).

## Secondary goals

- Establish the canonical "search community extensions first" discipline (CLAUDE.md rule 1).
- Teach CEL wiring and the data model implicitly through real scenarios.
- Surface swamp's distinctive capabilities (audit log, vaults, workflows, AI-agent integration) where they naturally arise — not as separate lectures.

## Non-goals

- Replace the swamp CLI, docs, or reference material.
- Be a permanent dashboard / daily UI for swamp.
- Provide simulation: every command run is a real command against real swamp.
- Cover every swamp capability in v1.

## Success criteria

- A user who starts a track completes it (a meaningful share — exact ratio TBD post-launch).
- At completion, the user has a real, committable swamp repo with documentation explaining what they built.
- The user can act on what they learned without the kit (the kit produces an `INSTALL.md` and `CHEATSHEET.md` so they can keep going on their host).

## v1 content scope

### Mandatory
- **Fundamentals** (soft-suggested before tracks): install swamp, `swamp init`, search for a model, run a first method, read output, basic CLI orientation. ~30–45 min.

### Tracks (scenario-driven picker maps user intent → track)
- **T_local_macos** — Read-only local macOS security/sanity/performance audit. Anchor: `@alvagante/macos-doctor`. Outcome: a severity-rated report against the user's own machine.
- **T_local_linux** — Read-only local Linux system diagnostics. Anchor: `@webframp/system`. Bonus lesson: `@swamp/cve/dirtyfrag` CVE scan. Outcome: actionable diagnostic snapshot.
- **T_personal** — Personal automation. v1 scenario: "summarize AI news daily into a markdown file." Implicitly teaches workflow wiring + CEL via a real multi-model pipeline (source → LLM transform → file sink).
- **T1_aws** — AWS cloud inventory/automation. Requires AWS account; warns at picker. Outcome: typed model output against real AWS resources.

### Side-quests (optional, available after Fundamentals)
- **SQ1 Vaults & secrets** — File-backed vault by default; `@webframp/macos-keychain` option on macOS.
- **SQ3 Claude Code WITH swamp** — Using swamp from inside a Claude Code session. Opener: `@mgreten/cli-process-audit` scanning the user's own running AI agents.

### Deferred to v2+
- T2 (API/SaaS integration)
- T4 (custom extension authoring)
- T5 (reports & cost analysis)
- SQ2 (data lifecycle), SQ4 (publishing extensions), SQ5 (CI/CD setup)
- Windows OS support
- Localization (v1 ships English-only)

## UX overview

### First-run flow
1. User runs the binary; it serves `localhost:NNNN` and opens the default browser.
2. **Hub dashboard** with empty state: one big CTA — "Start your first construction."
3. **Scenario-driven picker**: "What do you want to do?" maps to a track.
4. OS auto-detected (Linux/macOS variant chosen for T_local). Override available.
5. "I already use swamp" toggle demotes Fundamentals to optional review.
6. Project workdir created at `~/.swamp-construction-kit/projects/<name>/`. First lesson loads.

### Lesson interaction
- **Two-pane UI**: guide pane (left) + embedded terminal (right) running a real shell in the project workdir.
- Guide steps offer **click-to-text**: pushes a command or template into the terminal/editor. Sometimes complete (mechanical steps), sometimes a stub with placeholders the user fills in (pedagogical steps).
- File-editing lessons open a third **CodeMirror editor pane** with live swamp-schema validation (red squiggles on invalid YAML). `$EDITOR` always available via terminal as escape hatch.
- Terminal accepts free typing at all times. Click-to-text is a friction-reducer, not a cage.

### Validation
- **Tiered**: ✓ pass / ⚠ pass-with-caveat / ✗ fail.
  - Caveats teach canonical patterns (e.g., `data.latest(...)` over deprecated `model.foo.resource`).
- **Detection sources** (hybrid): swamp audit log (primary) + app-mediated command exit codes + filesystem inspection. Never command-history scraping as source of truth.
- **Contextual presentation**: editor squiggles for file errors + guide pane for *what to do* + terminal status line for terse echo. Each surface has one job.

### Hint & escape system
- **Static progressive hints** per gateable step: nudge → strong nudge → answer. No AI hints in v1 (schema designed for future v2 layer).
- **Escape options always available**: unlimited retries, skip-with-mark (returnable as `TODO`), reveal-answer-no-XP.

### Gamification
- **XP + named achievements** only. No streaks, leaderboards, levels.
- Achievement names operator/architect/daemon-flavored.
- **Tone**: cyberpunk / hackish / geeky — flavored, never gated. Beginners must still understand.
  - Pass: `// audit log confirms model registered. proceed.`
  - Caveat: `// works. but you used the deprecated pattern — see :why for canonical form. moving on.`
  - Fail: `// no audit event detected. :hint or retry.`
- Dark theme default, monospace forward.

### Completion / handoff (the "graduation moment")
- No "export" — files were always on disk. Completion is **in-place handoff**.
- Kit generates into the project workdir:
  - `README.md` — what was built
  - `CHEATSHEET.md` — commands learned
  - `INSTALL.md` — how to install swamp on other hosts (user's OS detected)
- Optional `git init` + first commit (user request, not default).
- Optional relocate action (copy/move workdir to user-chosen path).
- Kit's projects dir is a legit permanent home. Kit UI goes inactive; data persists.

## Multi-project
- Users can build many projects over time. Each = its own workdir, its own progress state, its own swamp repo.
- Dashboard lists all projects with completion status.
- Users can switch active project freely; can dabble in multiple tracks within one project.

## Tone & branding

- **Name**: Swamp Construction Kit.
- **Identity**: alvagante (author project, independent governance). Open license. PRs welcome.
- **Voice**: cyberpunk-flavored, dry, slightly elevated, occasional hacker-culture nods. Never patronizing, never American-cheerleader.
- **Visual**: dark theme, monospace, terminal-aesthetic accents. Construction visualization deferred to v2.

## Distribution

- **v1**: pre-built binaries via GitHub Releases (macOS arm64/x86_64, Linux x86_64/aarch64).
- **v2**: brew formula, `deno install` from JSR.
- Forbidden: `curl | bash` install instructions (per user's global security policy).

## Versioning & rot (operational)

- Lessons **declare swamp + extension version compat** in frontmatter.
- Graceful degradation when user runs incompatible lessons anyway.
- **CI schema/syntax tests** on every lesson PR (v1). Runtime tests deferred to v1.5.
- **Manual "last verified" date** as backstop signal.
- **Visible freshness badge per lesson in UI**: ✓ green (verified recent + version match) / ⚠ amber (stale or version mismatch) / ✗ red (known broken).

## Telemetry

- v1 default: **zero phone-home**. No anonymous usage stats, no error reporting, nothing. Sync mechanism for lessons is opt-in HTTPS pull from a known git repo.

## Out of scope for v1 (consolidated list)

Content: T2, T4, T5; SQ2, SQ4, SQ5; Windows; localization.
Mechanics: AI-assisted hints; construction-site visualization; replayable `setup.sh`; GitHub direct-push from completion; runtime CI tests; anonymous telemetry; daily-streak gamification; leaderboards.
Distribution: brew, deno install, JSR.

## Open product questions (to resolve before launch)

- Concrete v1 achievement catalog (~15–25 named achievements with triggers).
- Cyberpunk visual identity (palette, typography, icon style).
- Help / glossary surface for swamp terminology.
- Final swamp install command used in lesson 1 (depends on swamp's current install story).
- Lesson author contributor guide (so external PRs can land cleanly).
