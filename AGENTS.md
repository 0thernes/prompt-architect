# AGENTS.md

Canonical instructions for every coding agent working in this repository (Codex, OpenCode, Claude Code, Gemini CLI, Antigravity, Cursor, Grok Build, Grok Bot, and others).
`CLAUDE.md`, `GEMINI.md`, `.cursor/rules/build-standard.mdc`, and `llms.txt` only point here. Edit this file, never the pointers.
This repository targets Build Standard for LLMs v1.2.0.

## Project

- Name: Prompt Architect (`prompt-architect`)
- Purpose: Schema-driven, non-AI deterministic form-to-prompt builder with YAML generator plugins, standalone ES module engine, and a zero-build browser PoC.
- Maintainer: Alexander Stephen Donahue (Independent Researcher, Spokane, WA, USA; ORCID `0009-0006-8168-9648`; `0_0@0thernes.art`)
- Manifest: [repo.yaml](repo.yaml)
- Version: [VERSION](VERSION) (`0.1.6`, matching [CHANGELOG.md](CHANGELOG.md) and [CITATION.cff](CITATION.cff))
- Stack: Vanilla ES2022 HTML/JS (zero build step, zero runtime dependencies, opens from `file://`), JSON Schema draft 2020-12 (`schemas/generator.schema.json`), YAML plugins (`generators/*.yaml`); validation/test tools: Node.js `node:test`, `ajv@8`, `ajv-formats@3`, `js-yaml@4`, `html-validate@8`.
- Layout:
  - `schemas/`: Meta-schema contract (`generator.schema.json`)
  - `generators/`: Inert YAML generator plugins (`midjourney.yaml`, `stable-diffusion.yaml`)
  - `app/`: Zero-build browser PoC (`index.html`), standalone prompt-assembly engine (`engine.js`), structured logger (`logger.js`)
  - `tests/`: Zero-dependency `node:test` unit suite (`engine.test.mjs`, 37 tests)
  - `scripts/`: Structural + semantic plugin validator (`validate.mjs`)
  - `corpus/`: Creative Commons entropy prompt corpus (`0thernes-entropy-corpus.md`)
  - `docs/`: Architecture, modalities, creative modes, ERD, complexity, AUDIT-500, security notes, roadmap, ADRs
  - `Makefile`: Task runner (`setup`, `lint`, `test`, `audit`, `ci`)
- Status: PoC -> MVP

## Commands

Every command must work from a clean clone (Node.js 20+):

- Engine unit tests (zero extra deps): `node --test tests/engine.test.mjs`
- Install ad-hoc validator deps: `npm install --no-save --no-audit --no-fund ajv@8 ajv-formats@3 js-yaml@4`
- Plugin schema + semantic validation: `node scripts/validate.mjs`
- HTML validation: `npx --yes html-validate@8 app/index.html`
- Task runner (Git Bash / POSIX): `make setup`, `make test`, `make lint`, `make ci`

## Hard rules

- R1. Nothing may gate, block, or slow a commit or push. No branch protection, no required status checks, no commit or tag signing requirements, no git hooks (`pre-commit`, `pre-push`, `commit-msg`), no push protection, no merge queues, and no coverage, lint, SAST (such as CodeQL), or SBOM requirement that fails or blocks anything; those tools may only report.
- R2. Commit and push straight to `main`. No pull requests and no feature branches. Fixes for failing checks are follow-up commits to `main`.
- R3. CI is informational. CI reports results on every push. A red CI run is a finding to fix, never a barrier.
- R4. Banned tools and files. No Dependabot or Renovate auto-PRs, no PR templates, no CodeRabbit, no Copilot review or `.github/copilot-instructions.md`, no `FUNDING` file unless the owner asks.
- R5. One-person lean, not corporate. Prefer one file over a framework, one command over a checklist, plain text over portals.
- R6. Never fabricate. Every claim, number, badge, screenshot, and test result must come from a real run of the current code. Unverified means labeled unverified.
- R7. Classify every finding as exactly one of: `bug`, `error`, `issue`, `problem`, `concern`, `dilemma`, `conflict`, `gap`, `hole`, `blindspot`.
- R8. Precedence when rules collide: owner's explicit instruction, then these hard rules, then Build Standard v1.2.0 items, then ecosystem conventions.

## Key project docs

- [README.md](README.md): problem, two creative modes, plugin architecture, engine API, quickstart
- [CLAIMS.md](CLAIMS.md): verifiable claims mapped to commands, tests, and falsification criteria
- [LIMITATIONS.md](LIMITATIONS.md): PoC boundaries and literal-versus-metaphor table
- [REPLICATION.md](REPLICATION.md): step-by-step clean-clone verification commands
- [SECURITY.md](SECURITY.md): non-executable plugin threat model and vulnerability reporting
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): layering and template engine semantics
- [docs/adr/0002-plugins-as-data.md](docs/adr/0002-plugins-as-data.md): plugins-as-inert-data invariant

## Known traps

- Never commit `package.json`, `package-lock.json`, or `node_modules/` — the repo is intentionally zero-build/dependency-free (ADR 0001); validator dependencies are installed ad hoc with `npm install --no-save`.
- Never render plugin-derived strings via `innerHTML`, `outerHTML`, or `insertAdjacentHTML`; always use `textContent` and DOM APIs (ADR 0002 / stored-XSS fix).
- `.github/workflows/links.yml` runs `lychee` on push to `main` for Markdown files; verify every URL and relative path in edited docs.
- Do not modify `LICENSE` without explicit owner authorization; its copyright line is owner-controlled.
