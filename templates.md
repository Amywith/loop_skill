# Loop Engineer — 输出模板

> 主 Agent 用「下发包 / 派发单 / 交付」；子 Agent 用「BUILDER_OUTPUT / CRITIQUE」。

---

## 1. 定框（主 Agent → 用户可见）

```markdown
## 定框

- **目标**：[...]
- **约束**：[...]
- **假设**：[...]
- **任务域**：[内容 / 策略 / 软件 / 研究 / 通用]
- **完成标准**：
  - [ ] SC1: [...]
  - [ ] SC2: [...]
- **预计轮次**：{max_rounds}
```

---

## 2. DISPATCH 下发包（主 Agent → 子 Agent）

```markdown
# DISPATCH — Loop Engineer 任务下发包

## 元信息
- dispatch_id: {uuid}
- round: {n}
- domain: {内容|策略|软件|研究|通用}
- max_rounds: {2-4}
- test_cases: [TC-C01, TC-C02, ...]

## 用户原始需求
{用户原话}

## 定框
- **目标**：[...]
- **约束**：[...]
- **假设**：[...]
- **完成标准**：
  - [ ] SC1: [...]
  - [ ] SC2: [...]

## 本轮建造者模式
- `initial` | `revise`

## 主 Agent 附言（可选）
[≤3 句边界提醒]
```

---

## 3. 派发单（主 Agent 内部记录）

### 3a. 建造者 · 初产

```markdown
## 派发 — 第 {n} 轮 · 建造者 · initial

Task:
  description: "Loop {n} — 建造者 initial"
  subagent_type: generalPurpose
  readonly: false
  输入: DISPATCH（全文）
  输出期望: BUILDER_OUTPUT
```

### 3b. 批判者

```markdown
## 派发 — 第 {n} 轮 · 批判者

Task:
  description: "Loop {n} — 批判者"
  subagent_type: generalPurpose
  readonly: true
  输入:
    - DISPATCH（全文）
    - BUILDER_OUTPUT（全文）
  输出期望: CRITIQUE
```

### 3c. 建造者 · 修订

```markdown
## 派发 — 第 {n} 轮 · 建造者 · revise

Task:
  description: "Loop {n} — 建造者 revise"
  subagent_type: generalPurpose
  readonly: false
  输入:
    - DISPATCH（全文）
    - CRITIQUE（全文）
  输出期望: BUILDER_OUTPUT（修订版）
```

---

## 4. BUILDER_OUTPUT（子 Agent 建造者 → 主 Agent）

```markdown
# BUILDER_OUTPUT — 第 {n} 轮

## 模式
initial | revise

## 规划
- [...]

## 产出
[完整正文 / 方案 / 代码]

## 自检
| SC | 状态 | 说明 |
|----|------|------|
| SC1 | ✅/❌ | ... |
```

---

## 5. CRITIQUE（子 Agent 批判者 → 主 Agent）

```markdown
# CRITIQUE — 第 {n} 轮

## 用例跑批
| 用例 ID | 结果 | 证据 |
|---------|------|------|

## 发散扫描
| 维度 | 发现 | 严重度 |
|------|------|--------|

## 重构建议
[...]

## 敌人攻击
[...]

## 批判表
| # | 维度/SC | 问题 | 严重度 | 建议改法 |

## 判定
- 实质问题数：{n}
- 建议：建造者修订 | 可收敛
```

---

## 6. 主 Agent 判定记录（内部）

```markdown
## 判定 — 第 {n} 轮

- 实质问题：{n}
- round / max_rounds：{n} / {max}
- 决策：[派发建造者 revise / 收敛 / 重派批判者 / 触顶收敛]
```

---

## 7. 最终交付（主 Agent → 用户）

```markdown
## [交付物标题]

[从最终 BUILDER_OUTPUT.产出 提取，不含规划/自检]

---

### 这一轮循环抓出了什么

1. [从各轮 CRITIQUE 提炼的关键改动]
2. [...]

> 循环 {n} 轮，{max_rounds} 轮上限。{若触顶：以下风险未穷尽：...}
```

---

## 8. 单轮流转速查

```
DISPATCH ──▶ 建造者(initial) ──▶ BUILDER_OUTPUT
                                        │
DISPATCH + BUILDER_OUTPUT ──▶ 批判者 ──▶ CRITIQUE
                                        │
                    ┌───────────────────┘
                    ▼
              主 Agent 判定
                    │
         ┌──────────┴──────────┐
         ▼                       ▼
   建造者(revise)            整理交付
   DISPATCH+CRITIQUE              │
         │                        ▼
         └──▶ BUILDER_OUTPUT'    用户
```
