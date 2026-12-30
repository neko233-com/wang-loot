# wang-loot

English | [简体中文](README-CN.md)

Deterministic weighted loot tables for Wang with seeded Park-Miller RNG, per-drop count ranges and pity/guarantee counters. Pure Wang algorithm; resource validators use the exact WangJson lock.

## Features
- `NewRng(seed)`, `rng.NextInt()` (MINSTD LCG, mutates state), `rng.NextFloat()`
- `NewTable()` (seed 1) or `NewSeededTable(seed)`, `table.AddDrop( id, weight, min, max, guaranteeEvery)` with validation
- `table.Roll()` -> `Reward { Id, Count, Guaranteed }`; `table.RollMany(n)`
- `table.TotalWeight()`, `table.MissesFor(id)`
- Guarantee: when a drop with `GuaranteeEvery > 0` reaches that many consecutive misses it is forced (first eligible drop wins); a hit resets its counter, other counters increment
- Zero-weight drops are never selected; empty or all-zero tables return an empty reward and increment `TotalRolls`

## Test
```bash
wang test tests/Loot.test.wang
wang test --native tests/Loot.test.wang
wang test tests/Resources.test.wang
wang test tests/Fixture.test.wang
```

## Resources
- `src/resources/manifest.json`, `src/resources/default-loot.json`; `src/Resources.wang`: `ManifestJson`, `ValidateManifest`, `ValidateTable`
- Test fixtures in `tests/resources/sample-loot.json`.

The Table owns its seed/state; use instance AddDrop/Roll/RollMany. Rng is a separate owning utility. A rejection draw from the nonzero MINSTD state range avoids modulo reduction bias; accepted positive total weight and count span are at most 2,147,483,646. This is deterministic game logic, not cryptographic or gambling certification. Zero weights are never chosen, counters saturate at Int64 max.
