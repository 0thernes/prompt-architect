# Claims ledger

Every number or promise in the README and docs maps to the command that produces it, the test that checks it, and the observation that would prove us wrong. No row, no claim. (Build Standard B04, B05, B42.)

| ID | Claim (exact or scoped) | Where it appears | Command | Test | Refuted if | Last verified value | Date | Status |
|---|---|---|---|---|---|---|---|---|
| C01 | Standalone ES module `app/engine.js` passes 37 zero-dependency unit tests across 8 suites (`assemble`, `isVisible`, `isSet`, `omitIfDefault`, `dependsOn`, `maxLength`, `computedTokens`) | `README.md` (badges, Status, Quality gates) | `node --test tests/engine.test.mjs` | `tests/engine.test.mjs` | Any of the 37 tests fails, or tests require external npm packages | `tests 37, suites 8, pass 37, fail 0` | 2026-11-27 | verified |
| C02 | Reference YAML plugins (`midjourney.yaml`, `stable-diffusion.yaml`) pass Ajv Draft 2020-12 structural and semantic validation against `schemas/generator.schema.json` | `README.md` (Quickstart, Quality gates) | `node scripts/validate.mjs` | `scripts/validate.mjs` | Either plugin fails schema validation, references unknown tokens, or violates `parameterOrder` | `OK — 2 plugin(s) structurally and semantically valid.` | 2026-11-27 | verified |
| C03 | Zero-build browser shell `app/index.html` passes `html-validate@8` with zero errors | `README.md` (Quickstart, Quality gates) | `npx --yes html-validate@8 app/index.html` | `.htmlvalidate.json` | `html-validate` exits non-zero or emits HTML validity errors | Exit 0 (0 errors) | 2026-11-27 | verified |
| C04 | No unsafe `innerHTML` / `outerHTML` / `insertAdjacentHTML` sinks remain in `app/` after the AUDIT-500 stored-XSS fix | `CHANGELOG.md` (Unreleased), `SECURITY.md` | `git grep -nE "innerHTML|outerHTML|insertAdjacentHTML" app/` | Manual/static check + CodeQL | Any executable assignment to `innerHTML`, `outerHTML`, or `insertAdjacentHTML` is found in `app/` | 0 executable sinks in `app/` | 2026-11-27 | verified |
| C05 | Planned MVP/v1 features (8–10 curated plugins, presets, history, PWA, community registry, plugin signing, T1–T7 entropy palette UI) | `README.md` (Status and roadmap) | N/A (planned roadmap only) | None | Treating the current PoC as shipping more than 2 YAML plugins or a full T1–T7 Glyph Canvas palette proves scope was overstated | Currently PoC with 2 reference YAML plugins; MVP/v1 items not yet implemented | 2026-11-27 | unverified |

Status is one of: `verified`, `unverified`, `retracted`. Retractions stay in the table with the reason.
