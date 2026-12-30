---
name: wang-loot
description: "Use seeded deterministic weighted loot and pity counters in Wang gameplay simulation."
---

<!-- wang-library-agent-skill:v1 -->
# wang-loot

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-loot`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Historical reviewed source revision: `a194b89f22617dfb37e10c108063f55094c615c6` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency alias: WangJson, exact v3 pinned commit 773cb30ac82968053c8108b3193bffce6f522b84. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Loot = { git = "https://github.com/neko233-com/wang-loot", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Loot;`. Do not silently update an existing lock.

## Choose the API

`NewRng`, `NewTable`, `AddDrop`, `Roll`, `MissesFor`

- Supply fixed seed for replay, validate weights/ranges and inspect guarantee counters; test small deterministic roll sequences.

## Boundaries

- Deterministic game RNG is not cryptographic or gambling fairness certification.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Fixture.test.wang`, `tests/Loot.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Fixture.test.wang --strict -j 1` and `wang test tests/Fixture.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

The Table owns its seed/state; use instance AddDrop/Roll/RollMany. Rng is a separate owning utility. A rejection draw from the nonzero MINSTD state range avoids modulo reduction bias; accepted positive total weight and count span are at most 2,147,483,646. This is deterministic game logic, not cryptographic or gambling certification. Zero weights are never chosen, counters saturate at Int64 max.

Canonical migration acceptance: exact compiler SHA-256 f8303db48a093b74e3ba1adf12b2ecd46d1b04853b11157df075572e2818b3c2, Mac arm64 source VM, strict ownership zero, 10/10 tests including resource validation with normal installed v3 WangJson lock. Other backends not rerun. The optional package-graph query E_GIT_PACKAGE_SCOPE is not a supported receipt.
