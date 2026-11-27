# Replication protocol

How anyone can reproduce the verified engine tests, schema/plugin validation, and HTML checks of Prompt Architect (`0.1.6`) on a clean clone. (Build Standard B43, B44.)

## Requirements

- Hardware: Any standard CPU, < 256 MB RAM.
- OS: Linux, Windows, or macOS.
- Toolchain: Node.js 20+ (tested in CI on Node 20 and locally on Windows Node `v25.8.2`).

## Steps

```bash
git clone https://github.com/0thernes/prompt-architect.git
cd prompt-architect
node --test tests/engine.test.mjs
npm install --no-save --no-audit --no-fund ajv@8 ajv-formats@3 js-yaml@4
node scripts/validate.mjs
npx --yes html-validate@8 app/index.html
```

To inspect the PoC web application directly: open `app/index.html` in a modern browser (no server or build step required).

## Expected results

| Command | Expected outcome | Tolerance | Typical runtime |
|---|---|---|---|
| `node --test tests/engine.test.mjs` | 37 tests, 8 suites, 37 pass, 0 fail | Exact | < 1 s |
| `node scripts/validate.mjs` | `OK — 2 plugin(s) structurally and semantically valid.`, exit 0 | Exact | < 1 s |
| `npx --yes html-validate@8 app/index.html` | Exit 0, 0 HTML validation errors | Exact | ~2 s |

## Reporting

Open an issue using the forms in `.github/ISSUE_TEMPLATE/` with your OS, Node version, and exact command output, classified as `bug`, `error`, or `problem`.

## Replication log

| Date | Who (person or independent agent) | Machine and OS | Version | Outcome | Link |
|---|---|---|---|---|---|
| 2026-11-27 | Automated hardening audit agent | Windows x64, Node v25.8.2 | 0.1.6 | Pass: 37/37 `node --test` passing, 2/2 plugins valid via `scripts/validate.mjs`, `html-validate@8 app/index.html` exit 0 | `tests/engine.test.mjs`, `scripts/validate.mjs` |
