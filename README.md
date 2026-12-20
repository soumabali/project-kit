<div align="center">

# project-kit

**Turn Claude Code into a disciplined engineering team for any project, on any stack.**

Plan → build test-first → review → ship. It resumes where it stopped, guards your secrets, and can run unattended.

[![Release](https://img.shields.io/badge/release-v1.7.0-blue)](https://github.com/soumabali/project-kit/releases/tag/project-kit--v1.7.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757)](https://code.claude.com/docs/en/plugins)
[![Stacks](https://img.shields.io/badge/stacks-18%2B-purple)](#works-with-your-stack)

</div>

---

## The problem

Claude Code writes code fast. On a real project, speed alone isn't enough:

- 🧠 **It forgets.** A new session starts from zero, and yesterday's decisions are gone.
- 🎲 **It guesses.** Missing requirements get filled with assumptions, and the API, UI, and database drift apart.
- ✅ **It says "done" too early.** "Tests pass" without running them; a screen that looks nothing like the design.
- 🔓 **It can leak.** A real key in a fixture, a `.env` printed to the log, a force-push to main.

## What project-kit does

| | |
|---|---|
| 📁 **One structure for every project** | Ideas, PRDs, phases, tasks, progress, and docs each have a fixed home. Claude reads only the task in hand, not the whole repo. |
| 🔁 **Resumable work** | Every session opens with the status, the active task, and `git status`. Stop anytime; the next session picks up from the files. |
| 🧪 **Done means proven** | Test-first, real database and E2E tests, and evidence for every acceptance criterion: screenshots or command output you can check. |
| 🎨 **UI that matches the design** | A linted `DESIGN.md`, screenshots at every breakpoint compared with the reference, and a check against the "AI-generated" look. |
| 🔐 **Security by default** | Hooks block secrets in any write, force-pushes, and skipped hooks. Sensitive tasks go through a security gate with negative tests. |
| 🤖 **Runs unattended** | Works with `--dangerously-skip-permissions` and Claude Code's auto mode. Claude decides conservatively, logs each decision, and parks what only you can approve. |

## Quick start

```text
/plugin marketplace add soumabali/project-kit
/plugin install project-kit@project-kit
```

Then, in any new or existing repository:

```text
/project-kit:kickoff
```

Kickoff detects your apps, asks one batch of questions, writes the project layer, and sets up the foundation:
local environment, real tests, secret scanning, and CI. From then on, just say what you want built.

## How it works

```
 idea ──▶ PRD ──▶ prototype ──▶ phase contract ──▶ tasks
                                                     │
      ┌──────────────────────────────────────────────┘
      ▼
  test fails ──▶ smallest change passes ──▶ real E2E ──▶ independent review ──▶ done, with evidence
```

- **One writer, independent reviewers.** One agent writes each task and its tests, so decisions stay consistent.
  Four read-only reviewer agents (code, tests, security, UI) check the diff with a fresh context.
- **Small, on-demand context.** A short CLAUDE.md, plus rules that load only when Claude opens a matching file:
  Laravel rules for Laravel files, UI rules for UI files.
- **Process that fits the project.** Choose a rigor: `prototype` for demos and tenders, `standard` for client work,
  `production` for long-lived systems. Security rules apply at every level.

## Commands

| Command | Use it to |
|---|---|
| `/project-kit:kickoff` | Start a new project or adopt an existing repo |
| `/project-kit:task` | Pick the next task, create one, start it, finish it, see the board |
| `/project-kit:prototype` | Click through a feature's flows in HTML before any code |
| `/project-kit:design-intake` | Turn a Figma file, mockups, a site, or nothing into a linted `DESIGN.md` |
| `/project-kit:ui-verify` | Compare screens with the design at every breakpoint |
| `/project-kit:e2e` | Add real tests: Playwright, API, Flutter, real database |
| `/project-kit:security-gate` | Run a threat sketch, scanners, and an independent security review |
| `/project-kit:release` | Version, tag, and ship to staging, then production |
| `/project-kit:rigor` · `autonomy` | Choose how much process, and whether Claude asks or decides |

Also: `mcp-build`, `plugin-build`, `add-stack`, `sync`, and `doctor`. Claude starts most of them on its own when
the work calls for them.

## Run it unattended

```bash
claude --permission-mode auto          # recommended: Claude Code's classifier still reviews each command
claude --dangerously-skip-permissions  # full YOLO: the kit's hooks are the last check
```

In auto autonomy, Claude doesn't stop to ask. It picks the most conservative option, records the decision in the
task file, and keeps each finished task on its own branch. Deploys, production data, pushing, and secrets stay
blocked until you approve them.

## Works with your stack

Laravel · PHP · Ruby on Rails · .NET · Go · Rust · Flutter · Java/Kotlin Spring · Python (Django, FastAPI, Flask) ·
Node.js/TypeScript · Next.js · Nuxt · Vite (React, Vue, Svelte) · React Native · HTML/CSS · MCP servers ·
Claude Code plugins · Playwright

Several apps in one repo each get their own rules. For anything else, `/project-kit:add-stack` writes rules from the
framework's official docs.

## How it compares

Different tools solve different layers. Each row below links to the tool's own description.

| Tool | Built around |
|---|---|
| [superpowers](https://github.com/obra/superpowers) | A skills library: brainstorming, planning, TDD, systematic debugging, and subagent-driven development with review |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Engineering skills from Matt Pocock's own setup: TDD in vertical slices, PRDs, issues, triage, git guardrails |
| [Spec Kit](https://github.com/github/spec-kit) | Spec-driven development: a spec, then a plan, then tasks |
| **project-kit** | A per-project layer: structure, stack rules, task tracking, and enforced guards |

What project-kit adds to a repository. The guards, session hook, stack rules, and installer are covered by
`tests/run.sh`:

- **A project layer** written into your repo: CLAUDE.md, a fixed folder for each kind of document, task files,
  and `STATUS.md`, which the session hook prints at every start.
- **Rules for 18 stacks** that load only when Claude opens a matching file.
- **Guards that run as hooks**: secrets in any write, force-pushes, skipped hooks, and destructive commands, also
  inside `bash -c`, `pwsh -Command`, `nu -c`, and `cmd /c`.
- **Unattended mode** tied to Claude Code's auto and bypass modes: destructive local commands run, while deploys,
  publishing, and commands that print secrets are denied.
- **Three rigor levels** that change which tests, reviews, and docs a task needs.

It is built to run alongside superpowers: kickoff suggests the skills that fit, and nothing requires it.

## FAQ

**Will it slow me down?** Use `prototype` rigor for demos and spikes: fewer tests and reviews, and the same
security rules. A quick fix needs only green checks and one log line.

**Do I need other plugins?** No. Everything works on its own. Optional companions, such as superpowers or
impeccable, add depth; kickoff suggests only the ones your project needs.

**Does it change my code layout?** No. Existing apps stay where they are; kickoff detects them.

**What runs on my machine?** Four small Node.js hooks (session start, prompt, before a tool, after an edit) and the
`kit.mjs` helper. The hooks make no network calls of their own and send no telemetry.

## Learn more

- [Full guide](docs/guide.md): project structure, rigor, autonomy, guards, and every command
- [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

MIT © soumabali
