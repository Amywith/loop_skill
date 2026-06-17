# Loop Engineer — 参考手册

> 三层 Agent 编排：主 Agent 协调，子 Agent 建造者产出，子 Agent 批判者挑刺。

---

## 架构

```
┌─────────────────────────────────────────────────────────┐
│  主 Agent（协调者）                                       │
│  定框 → DISPATCH → 派发 → 判定收敛 → 整理交付              │
└───────────┬─────────────────────────────┬───────────────┘
            │ DISPATCH                    │ BUILDER_OUTPUT
            ▼                             ▼
┌───────────────────────┐     ┌───────────────────────────┐
│ 子 Agent 建造者        │     │ 子 Agent 批判者            │
│ 输入：DISPATCH         │     │ 输入：DISPATCH             │
│       (+ CRITIQUE 修订)│     │       + BUILDER_OUTPUT     │
│ 输出：BUILDER_OUTPUT   │────▶│ 输出：CRITIQUE             │
└───────────────────────┘     └───────────────────────────┘
            ▲                             │
            │ DISPATCH + CRITIQUE         │
            └─────────────────────────────┘
                    （修订循环）
```

| Agent | 载体 | 读写 |
|-------|------|------|
| 主 Agent | 当前会话 | 协调 + 面向用户 |
| 子 Agent 建造者 | Task | 可写文件/产出 |
| 子 Agent 批判者 | Task | `readonly: true` |

---

## 数据流

### DISPATCH（主 Agent → 所有子 Agent）

全程不变的下发包，包含：用户原需求、定框、SC、任务域、test_cases、round、max_rounds、建造者模式。

### BUILDER_OUTPUT（建造者 → 主 Agent + 批判者）

建造者每轮产出：规划 + 正文 + SC 自检。

### CRITIQUE（批判者 → 主 Agent → 建造者修订轮）

批判者产出：用例跑批 + 发散扫描 + 重构建议 + 敌人攻击 + 批判表 + 判定。

**修订轮建造者只收到：** DISPATCH + CRITIQUE（不收到用户闲聊、主 Agent 推理）。

---

## 单轮时序

```
1. 主 Agent：定框 → 生成 DISPATCH → 用户可见简短定框
2. Task 建造者(initial)：DISPATCH → BUILDER_OUTPUT
3. Task 批判者：DISPATCH + BUILDER_OUTPUT → CRITIQUE
4. 主 Agent 判定
   ├─ 有实质问题 → Task 建造者(revise)：DISPATCH + CRITIQUE → BUILDER_OUTPUT'
   │                 → Task 批判者：DISPATCH + BUILDER_OUTPUT' → CRITIQUE'
   │                 → 重复判定
   └─ 无实质问题 → 主 Agent 整理交付
```

---

## 上下文隔离

| 隔离目的 | 做法 |
|---------|------|
| 建造者 ↔ 批判者 | 不同 Task，不共享会话历史 |
| 子 Agent ↔ 用户 | 子 Agent 不收到用户闲聊，只收 DISPATCH |
| 建造者 ↔ 批判过程 | 修订轮只收 CRITIQUE 结构化输出 |

---

## 批判质量 Rubric

| 等级 | 标准 |
|------|------|
| 实质 | 具体位置 + 缺陷 + 关联 SC；不改则失败 |
| 边缘 | 改了更好，不阻断 SC |
| 空话 | 「需要加强」类 → 无效批判 |

### 批判不合格（主 Agent 重新派发批判者）

- 用例跑批未完成
- 六维发散缺项
- 无重构建议或无敌人攻击
- 批判表 < 5 条或维度 < 3

---

## 收敛判定（主 Agent）

满足任一即停：

- CRITIQUE 判定「可收敛」（无实质问题）
- 连续两轮修订仅表面调整
- round ≥ max_rounds（须注明未穷尽风险）

---

## 任务份量 → max_rounds

| 份量 | max_rounds |
|------|-----------|
| 轻 | 1–2 |
| 中 | 2–3 |
| 重 | 3–4 |

---

## 降级模式

用户求快 + 轻任务 → 主 Agent 可自扮建造者/批判者，须声明 `执行模式：降级`，交付时注明未做 subagent 隔离。

---

## 元提示词索引

| Agent | 见 role-prompts.md |
|-------|-------------------|
| 主 Agent | 元提示词一：主 Agent |
| 子 Agent 建造者 | 元提示词二：子 Agent 建造者 |
| 子 Agent 批判者 | 元提示词三：子 Agent 批判者 |

---

## 与其他技能衔接

| 时机 | 技能 |
|------|------|
| 定框前方向未定 | brainstorming |
| 收敛后拆实现任务 | writing-plans |
| 完成前验证 | verification-before-completion |
