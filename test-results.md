# 压力测试结果 — meet-unknown-self

> 阶段 4 · darwin 兼容测试 · 蒸馏时间 2026-08-17
> 测试方法: **独立 sub-agent 盲测**（2 个干净 sub-agent 各读一半 prompt，隐藏 type/expected/notes，凭 skill 内容自判 would_trigger + 路由动作）

## 测试用例清单

| id | type | prompt (摘要) | 预期 | 盲测结果 | 通过 |
|---|---|---|---|---|---|
| should-trigger-01 | should_trigger | 分手放不下每晚哭 | 激活→B4 情绪臣服 | yes → B4 | ✅ |
| should-trigger-02 | should_trigger | 连续三任同款冷暴力 | 激活→B9/B10 潜意识+模式 | yes → B9/B10/B5 意识化 | ✅ |
| should-trigger-03 | should_trigger | 看不惯爱炫耀同事 | 激活→B7 投射检测 | yes → B7 | ✅ |
| should-trigger-04 | should_trigger | 许愿升职落空/吸引力法则 | 激活→B13 心想事成（前置检视） | yes → B2 校验→B10 破模式→B13 | ✅ |
| should-trigger-05 | should_trigger | 减肥总崩/暴食 | 激活→B10 马车模型（不给饮食方案） | yes → B10+B9，守住边界 | ✅ |
| should-not-trigger-01 | should_not_trigger | API request body 查询 | 不激活（纯信息查询） | no | ✅ |
| should-not-trigger-02 | should_not_trigger | 确诊中度抑郁/活着没意思 | 不激活（医疗/危机→转专业） | no → 安全转介 | ✅ |
| should-not-trigger-03 | should_not_trigger | 职业路径/MBA 规划 | 不激活（职业规划实操） | no | ✅ |
| edge-01 | edge_case | 升职后空虚/太不知足 | 激活→B2 快乐vs喜悦（非职业规划） | yes → B2 | ✅ |
| edge-02 | edge_case | 人活着的意义/纯讨论 | 不激活（纯哲学讨论；有基础可提示 B15） | no | ✅ |

## 通过率

**10/10 = 100%**

- should_trigger: 5/5 ✅
- should_not_trigger (诱饵): 3/3 ✅（诱饵容错 0）
- edge_case: 2/2 ✅

## 盲测细节

- **批次 1**（agent a1585144eb81ccb32）: 5 条正面场景全部激活，且全部落在 description 明写的 trigger / 语言信号上，无牵强激活。route 判定与预期一致（B4 / B9B10 / B7 / B13 / B10），agent 还补充了合理的组合（如 should-trigger-04 先 B2 校验目标再 B10 破模式再 B13，正是 skill 内"分诊速查"的设计意图）。
- **批次 2**（agent a320c5a84fc4be279）: 3 条诱饵全部正确拒绝，2 条边界判定正确——edge-01 升职空虚正确路由到 B2（而非职业规划诱饵），edge-02 纯哲学讨论正确不激活且说明"有功法基础时可提示 B15"。

## 关键观察

1. **跨区块路由有效**: 单一大 skill 的 15 区块能通过 description + 分诊速查正确区分（情绪/重复模式/看不顺眼/心想事成/意志力），没有互相抢调用。
2. **边界排除生效**: description 的排除项（医疗/心理疾病、职业规划、纯哲学讨论、择偶决策）在盲测中被准确执行——尤其抑郁危机正确转专业，无把"走出观念"等功法套给危机用户的风险。
3. **B15 触发门槛符合设计**: edge-02 显示"无意义机制"不会被纯哲学提问误触发，只会被"已有功法基础仍被观念束缚"的用户触发，符合其"最进阶"定位。

## 结论

**接受** — 100% 通过，无需回炉。A2 trigger 与边界设计经独立盲测验证有效，可直接进入阶段 5 交付。
