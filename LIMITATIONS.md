# Limitations

Honest limits of Prompt Architect (`0.1.6` PoC). Overclaiming costs more credibility than any limitation. (Build Standard B41.)

## Not implemented / not tested

- **Only 2 reference YAML plugins exist today:** `generators/midjourney.yaml` and `generators/stable-diffusion.yaml`. Coverage of video, 3D, audio/music, and world-builder tools described in `docs/MODALITIES.md` is planned for MVP/v1, not shipped.
- **No automated browser/DOM test suite:** `tests/engine.test.mjs` thoroughly tests `app/engine.js` in Node.js (37 tests), and `html-validate` checks HTML structure, but `app/index.html` runtime form rendering, clipboard writing, and Glyph Canvas interactions are not exercised by Playwright or jsdom tests.
- **Glyph Canvas entropy affordances (T1–T7):** The seven-technique taxonomy is documented in `docs/CREATIVE-MODES.md` and `corpus/0thernes-entropy-corpus.md`, while dedicated UI builders (negative-constraint stacker, keyword-avalanche palette, contradiction toggle, inverse-dual flip) remain roadmap items.
- **No dynamic YAML file loader in `file://` PoC:** Because browsers block `fetch()` of local files under `file://`, the PoC app embeds or manually loads plugin definitions rather than dynamically discovering `generators/*.yaml` from disk.
- **No `package-lock.json`:** By design (ADR 0001), no `package.json` or lockfile is committed; `ajv@8`, `ajv-formats@3`, `js-yaml@4`, and `html-validate@8` are pinned only to major versions at validation time.

## Platforms

| OS | Status |
|---|---|
| Linux | Tested in GitHub Actions CI (`ubuntu-latest`, Node 20) |
| Windows | Tested locally on Windows x64 (Node v25.8.2: 37/37 `node --test`, 2/2 plugins valid, `html-validate` exit 0) |
| macOS | Untested in CI |

## Sample sizes and statistics

No statistical claims. The `AUDIT-500` score (`425/500`, dated 2026-06-12 in `docs/AUDIT-500.md`) is an internal self-inspection rubric score, not an external audit.

## Literal versus metaphor

| Term used | Literal meaning in current PoC code | Metaphor or boundary? |
|---|---|---|
| "Universal prompt builder" | Schema-driven form and template engine (`app/engine.js`) designed to support arbitrary YAML plugins | Currently ships 2 image-generator plugins (`midjourney`, `stable-diffusion`); other modalities are planned |
| "Form-to-prompt compiler" | Single-pass mustache-like string template substitution with `dependsOn`, `omitIfDefault`, and `computedTokens` | Deterministic string assembler, not a traditional programming-language compiler |
| "Glyph Canvas / entropy mode" | Freeform Unicode text composition surface without schema or template constraints | Artistic framing for exploratory prompt composition; does not call AI models or guarantee specific latent-space behavior |
| "Non-AI" | Zero model/API calls at runtime; deterministic local template assembly | Builds prompts intended to be pasted manually into external AI generators |

## Known issues and owner-only items

- `LICENSE` currently references a legacy LLC name in its copyright line; modifying `LICENSE` is reserved for the repository owner.
- `SECURITY.md` still contains an outdated parenthetical note mentioning "the single `innerHTML` use" even though `CHANGELOG.md` confirms the stored-XSS remediation removed all `innerHTML` sinks in `app/`.

## Corrections to past claims

- **2026-11-27:** Corrected `README.md` license badge and license section, which previously stated MIT while `LICENSE` is a Proprietary All-Rights-Reserved license. Removed R4-banned `.coderabbit.yaml`, `.github/dependabot.yml`, `.github/PULL_REQUEST_TEMPLATE.md`, and R1-banned `.pre-commit-config.yaml`; made CodeQL workflow report-only (`continue-on-error: true`).
