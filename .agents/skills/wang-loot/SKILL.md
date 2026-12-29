---
name: wang-loot
description: "Use seeded deterministic weighted loot and pity counters in Wang gameplay simulation."
---

<!-- wang-library-agent-skill:v1 -->
# wang-loot

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-loot`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `a194b89f22617dfb37e10c108063f55094c615c6` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `loot = { git = "https://github.com/neko233-com/wang-loot", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import loot;`. Do not silently update an existing lock.

## Choose the API

`NewRng`, `NewTable`, `AddDrop`, `Roll`, `MissesFor`

- Supply fixed seed for replay, validate weights/ranges and inspect guarantee counters; test small deterministic roll sequences.

## Boundaries

- Deterministic game RNG is not cryptographic or gambling fairness certification.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Fixture.test.wang`, `tests/Loot.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Fixture.test.wang --strict -j 1` and `wang test tests/Fixture.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
