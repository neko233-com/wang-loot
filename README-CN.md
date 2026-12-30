# wang-loot

[English](README.md) | 简体中文

Wang 确定性权重掉落表：Park-Miller 伪随机、每次掉落数量范围与保底计数。纯 Wang，运行时零依赖。

## 能力
- `NewRng(seed)`、`rng.NextInt()`（MINSTD LCG，原地更新状态）、`rng.NextFloat()`
- `NewTable()` (seed 1) or `NewSeededTable(seed)`、`table.AddDrop( id, weight, min, max, guaranteeEvery)`（带参数校验）
- `table.Roll()` 返回 `Reward { Id, Count, Guaranteed }`；`table.RollMany(n)`
- `table.TotalWeight()`、`table.MissesFor(id)`
- 保底：`GuaranteeEvery > 0` 的掉落连续未命中达到上限时强制命中（多个同时满足按声明顺序）；命中重置计数，其它计数 +1
- 零权重永不选中；空表或全零权重返回空奖励并累加 `TotalRolls`

## 测试
```bash
wang test tests/Loot.test.wang
wang test --native tests/Loot.test.wang
wang test tests/Resources.test.wang
wang test tests/Fixture.test.wang
```

## 资源
- `src/resources/manifest.json`、`src/resources/default-loot.json`；`src/Resources.wang`：`ManifestJson`、`ValidateManifest`、`ValidateTable`
- 测试夹具：`tests/resources/sample-loot.json`。

Table 自有种子与 RNG 状态，使用实例方法 AddDrop/Roll/RollMany；独立 Rng 也使用实例方法。MINSTD 非零状态范围内拒绝采样，避免取模偏差；总权重及数量范围最多 2,147,483,646。计数饱和至 Int64 最大值。此为游戏确定性随机数，不用于密码学或博彩认证。
