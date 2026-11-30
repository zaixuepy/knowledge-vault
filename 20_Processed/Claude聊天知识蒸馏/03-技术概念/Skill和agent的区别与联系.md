---
title: "Skill和agent的区别与联系"
category: "技术概念"
created: "2026-06-05 10:31"
updated: "2026-06-05 11:36"
claude_conversation_id: "c9a32048-64df-4a46-a90d-51067a54927f"
tags:
  - "技术概念"
  - "Agent"
  - "Skill"
  - "RAG"
  - "大模型"
  - "知识管理"
  - "MCP"
  - "API"
  - "工作流"
---

# Skill和agent的区别与联系

> [!abstract] 蒸馏说明
> 本文从 Claude 原始对话中提取，已去除重复消息、寒暄和无正文内容；保留可复用的解释、框架、案例与操作建议。观点来自历史对话，涉及产品现状或厂商能力时应重新核验时效性。

## 核心索引

- 核心区别：粒度和自主性
- 类比理解
- 为什么感觉像一样？
- 一个实用的区分方法
- Dify 流行的原因
- "伪 Agent"泛滥
- 为什么会这样？
- 由此引出一个更实质的问题
- 那 Skill-like Agent 就没价值吗？
- 在 OpenClaw 中将单功能智能体注册为 Skill 并串联执法办案流程
- 一、先理解 OpenClaw 的 Skill 注册机制
- 二、你的五个决策点 → 五个 Skill 的 Schema 设计
- 三、Skill 间的上下文传递机制（关键）
- 用一个 casecontext 对象贯穿全流程，每个 Skill 只读自己需要的字段，只写自己产出的字段。
- 四、"AI建议·人工决策·系统留痕"在架构层的实现
- 五、注册流程总结
- OpenClaw 的调度本质
- 谁决定调用什么 Skill？

## 知识内容

### 问题 / 场景

我们来聊一下 skill和agent的关系，感觉他们有时候作用是一样的。

### 蒸馏内容

这是个很好的问题！Skill 和 Agent 确实有重叠的地方，但它们在概念层次上是不同的。让我来拆解一下：

---

**核心区别：粒度和自主性**

| | Skill（技能） | Agent（智能体） |
|---|---|---|
| **本质** | 能力单元 | 执行主体 |
| **决策** | 被调用，不自主决策 | 自主感知、规划、行动 |
| **状态** | 无状态或轻状态 | 有持续状态和目标 |
| **边界** | 单一职责 | 可以组合多个 Skill |

---

**类比理解**

想象一个厨师（Agent）：
- 他会**切菜**（Skill）
- 他会**炒菜**（Skill）
- 他会**摆盘**（Skill）

厨师本身负责**决定做什么、用哪个技能、何时停止**，而技能只是他手中的工具。

---

**为什么感觉像一样？**

在实际落地时，边界确实模糊：

1. **简单 Agent ≈ 单个 Skill**：如果一个 Agent 只做一件事（比如"搜索并总结"），它看起来就像一个复杂的 Skill。

2. **Skill 可以包含逻辑**：一个 Skill 内部也可以有条件判断和循环，开始"像" Agent 了。

3. **叫法不统一**：不同框架（LangChain、AutoGPT、Claude）对这两个词的定义并不完全一致。

---

**一个实用的区分方法**

问自己：**"它需要自己决定下一步做什么吗？"**

- **不需要** → Skill（给它输入，拿输出）
- **需要** → Agent（它自己规划路径）

---

你目前是在哪个场景下思考这个问题？是在设计某个系统，还是理解某个框架（比如 Claude 的 MCP、LangGraph 等）？

---

### 问题 / 场景

现在很多公司在dify

### 蒸馏内容

对，Dify 现在确实很火！很多公司在用它快速搭建 AI 应用。

**Dify 流行的原因**

- **低

---

### 问题 / 场景

现在很多公司在dify平台搭建的单一场景和单一功能的智能体很像skill

### 蒸馏内容

对，你观察得很准！这其实反映了一个行业现象：

---

**"伪 Agent"泛滥**

很多在 Dify 上搭的所谓"智能体"，本质上是：

```
输入 → prompt模板 → LLM → 输出
```

顶多加个 RAG 或一两个工具调用。这跟传统意义上的 Agent（自主规划、多步推理、动态决策）相差甚远，更像是一个**有 LLM 加持的 Skill**。

---

**为什么会这样？**

1. **需求本身就是单一的** — 企业 80% 的场景其实不需要复杂 Agent，一个好的 Skill 就够了。比如"合同审查"、"客服问答"、"周报生成"。

2. **Agent 的复杂度被低估了** — 真正的 Agent 需要处理错误恢复、状态管理、工具编排，Dify 这类 no-code 平台很难表达这种复杂度。

3. **营销叫法** — "智能体"比"自动化流程"听起来更高级，卖点更足。

---

**由此引出一个更实质的问题**

与其纠结叫 Skill 还是 Agent，不如问：

> **它有没有 Loop？**

| 有无 Loop | 本质 |
|---|---|
| 无 Loop（一次性输入输出） | Skill / Pipeline |
| 有 Loop（结果反馈影响下一步行动） | 真 Agent |

Dify 的 Chatflow/Workflow 大多数是线性的有向无环图（DAG），没有真正的反馈循环，所以天花板就在那里。

---

**那 Skill-like Agent 就没价值吗？**

恰恰相反——**单一场景、高度确定性的 Skill 型应用，往往更容易落地、更稳定、更好维护**。

真正的问题不是"它是不是真 Agent"，而是：

- 它解决了真实业务问题吗？
- 输出质量和稳定性够吗？
- 能组合进更大的系统吗？

最后这点很关键——**单一 Skill 的真正价值，在于它能不能成为更大 Agent 系统里的一个可靠节点**。你现在是在评估某个具体的平台选型，还是在思考如何设计更上层的系统架构？

---

### 问题 / 场景

那我如何在我私有部署的openclaw中将单一功能的智能体注册成skill并完成一整个执法办案流程。子项目三：执法办案 AI 办案平台（AI-Native 产品设计与 Agent 架构选型）
○        项目背景：参与北京经开区执法局委托的 AI 办案平台项目。传统执法办案依赖人工查找法规、逐项填写文书，单案耗时长、执法尺度不统一，存在被行政复议推翻的合规风险。项目目标是将执法全流程重构为以 AI 辅助决策为核心的 AI-Native 系统，覆盖线索受理、现场执法、案件办理、审批流转四大场景。
○        核心动作：通过访谈一线执法人员，将审批流程拆解为"立案判断、证据核验、法条匹配、处罚裁量、审批闭环"5个AI决策介入点，明确各节点的数据输入与人工确认边界；主导Dify/OpenClaw/Hermes三框架横向评测，从Skill定义灵活性、上下文传递机制、私有化部署复杂度、国产化适配4个维度输出选型报告，推动团队采用OpenClaw调度架构，以Skill积木式组合（证据分析/法条检索/文书生成）替代固定节点；完成5个AI决策Skill（立案判断/证据核验/法条匹配/处罚裁量/审批闭环）的入参出参定义与Schema层设计，以JSON Schema声明字段名、类型、必填项与示例值，确保Skill间数据契约一致；主导输出"案件智能办理"核心场景产品方案，设计证据链完整性评分、法条RAG检索+置信度展示、客观区间建议等模块；提出"AI建议·人工决策·系统留痕"核心交互原则；参与技术架构评审，就RAG知识库增量更新机制与多Agent上下文审计日志提出产品侧方案，被评审会采纳。
○        项目成果：方案已获团队认可并作为项目设计基础框架推进；"五决策点"拆解方法被采纳为需求分析标准范式；Agent框架选型建议进入技术评审阶段；预计上线后可将单案办理周期压缩40%+，并显著降低低政策合规风险。

### 蒸馏内容

这是个很完整的项目背景！让我基于你的具体场景来回答这个核心问题：

---

## 在 OpenClaw 中将单功能智能体注册为 Skill 并串联执法办案流程

### 一、先理解 OpenClaw 的 Skill 注册机制

OpenClaw 的 Skill 本质上是一个**声明式契约 + 可调用端点**的组合：

```json
{
  "skill_id": "case_filing_judge",
  "name": "立案判断",
  "description": "根据线索信息判断是否符合立案条件",
  "endpoint": "http://your-dify-app/api/workflows/xxx",
  "input_schema": { ... },
  "output_schema": { ... },
  "auth": { "type": "bearer", "token": "xxx" }
}
```

你在 Dify 里搭的单一智能体，**暴露成 API 后**就可以作为 Skill 的 endpoint 注册进来。

---

### 二、你的五个决策点 → 五个 Skill 的 Schema 设计

```
线索受理
    ↓
[Skill 1] 立案判断
    ↓
[Skill 2] 证据核验
    ↓
[Skill 3] 法条匹配
    ↓
[Skill 4] 处罚裁量
    ↓
[Skill 5] 审批闭环
```

以**Skill 3 法条匹配**为例的完整 Schema：

```json
{
  "skill_id": "law_retrieval",
  "input_schema": {
    "type": "object",
    "required": ["case_type", "violation_facts", "jurisdiction"],
    "properties": {
      "case_type": {
        "type": "string",
        "description": "案件类型",
        "example": "无证经营"
      },
      "violation_facts": {
        "type": "string",
        "description": "违法事实描述",
        "example": "当事人于2024年3月在未取得营业执照情况下..."
      },
      "jurisdiction": {
        "type": "string",
        "description": "管辖区域",
        "example": "北京经开区"
      }
    }
  },
  "output_schema": {
    "type": "object",
    "properties": {
      "matched_laws": {
        "type": "array",
        "items": {
          "law_id": "string",
          "law_name": "string",
          "article": "string",
          "confidence": "number",   // 0-1，置信度
          "penalty_range": "string" // 处罚区间
        }
      },
      "recommend_primary_law": "string",
      "rag_source_chunks": "array"  // 供前端展示检索来源
    }
  }
}
```

---

### 三、Skill 间的上下文传递机制（关键）

你之前提到"数据契约一致"，这里最容易踩坑的是：

**用一个 `case_context` 对象贯穿全流程，每个 Skill 只读自己需要的字段，只写自己产出的字段。**

```json
// 全局 case_context 结构
{
  "case_id": "BJ-2024-001",
  "phase": "law_retrieval",         // 当前所在阶段
  
  // Skill 1 产出
  "filing": {
    "is_eligible": true,
    "confidence": 0.92,
    "human_confirmed": true,        // 人工确认标记
    "confirmed_by": "张警官",
    "confirmed_at": "2024-03-15T10:00:00Z"
  },
  
  // Skill 2 产出
  "evidence": {
    "completeness_score": 0.78,
    "missing_items": ["现场照片", "询问笔录"],
    "human_confirmed": false
  },
  
  // Skill 3 产出（待填充）
  "law_match": null,
  
  // ...
}
```

这样 OpenClaw 的调度器在每次调用下一个 Skill 时，只需要把 `case_context` 整体传入，**Skill 自己从中取需要的字段**，避免了逐级手动映射。

---

### 四、"AI建议·人工决策·系统留痕"在架构层的实现

这个原则需要在 Skill 的 output 里**强制内置**：

```json
// 每个 Skill 的 output 都必须包含这三个元字段
{
  "ai_suggestion": { ... },        // AI 的建议内容
  "confidence": 0.85,
  "suggestion_basis": [...],       // 依据来源（RAG chunks 或规则）

  // 以下由前端/流程引擎在人工确认后回写
  "human_decision": null,          // "采纳" / "修改" / "否决"
  "human_modified_content": null,  // 如果修改，记录改了什么
  "audit_log": {
    "operator": null,
    "timestamp": null,
    "ip": null
  }
}
```

这样**审计日志是数据结构的一部分，而不是事后补的日志**，你在评审会上提到的"多Agent上下文审计日志"就有了落地抓手。

---

### 五、注册流程总结

```
Dify 单智能体
    → 发布为 API（/v1/workflows/run）
    → 在 OpenClaw 中用 skill_registry.yaml 注册
    → 定义 input/output schema + 触发条件
    → OpenClaw 调度器按 case_context.phase 自动路由
    → 每个节点强制等待 human_confirmed = true 才流转下一步
```

---

你现在卡在哪个环节？是 Dify 侧的 API 暴露方式、OpenClaw 的具体注册语法、还是 Schema 层的细节设计？

---

### 问题 / 场景

open claw的逻辑是怎么让他从第一步走到最后一步的，其中哪个智能体决定了他是否要使用什么技能，我对open claw的理解是多智能体调度工具，那他的多智能体调用体现在哪

### 蒸馏内容

好问题！你触到了 OpenClaw 架构的核心。让我把这个调度逻辑讲清楚：

---

## OpenClaw 的调度本质

OpenClaw 是一个**多智能体编排框架**，它的核心思想是：

> **有一个"大脑" Agent 负责决策，多个"手脚" Skill/Agent 负责执行**

这个"大脑"就是 **Orchestrator Agent（调度智能体）**。

---

## 谁决定调用什么 Skill？

```
用户输入 / 事件触发
        ↓
  ┌─────────────────┐
  │  Orchestrator   │  ← 这是真正的"智能体"
  │     Agent       │    它读取 case_context
  │                 │    它决定下一步调用谁
  └────────┬────────┘
           │ 根据状态和推理，选择调用
     ┌─────┼──────┬──────────┐
     ↓     ↓      ↓          ↓
  [Skill1][Skill2][Skill3]  [Skill4]
  立案判断 证据核验 法条匹配  处罚裁量
```

Orchestrator 本身也是一个 LLM，但它的 prompt 是：

```
你是执法办案流程的调度员。
当前案件状态：{case_context}
可用技能列表：{skill_registry}
请判断下一步应该调用哪个技能，以及调用参数是什么。
```

---

## 两种调度模式

OpenClaw 支持两种，你的项目两种都用得上：

### 模式一：规则驱动（DAG 模式）
```yaml
# 适合确定性强的流程
flow:
  - step: filing_judge
    skill: case_filing_judge
    next:
      if: output.is_eligible == true
      then: evidence_check
      else: close_case

  - step: evidence_check
    skill: evidence_verifier
    wait_human_confirm: true   # 等人工确认再走
    next: law_retrieval

  - step: law_retrieval
    skill: law_retrieval
    next: penalty_decision
```

**流转逻辑完全预定义**，Orchestrator 只是个路由器。
适合你们项目里**确定性强的主干流程**。

---

### 模式二：LLM 驱动（ReAct 模式）
```
Orchestrator 每步都在做：

Think: 当前证据不足，法条匹配置信度只有0.6
Act:   调用 evidence_verifier 补充证据
Observe: 证据补充完成，completeness_score = 0.89
Think: 现在可以重新做法条匹配了
Act:   再次调用 law_retrieval
...
```

**Orchestrator 自己推理决定下一步**，可以回头、可以跳步、可以并发调用多个 Skill。
适合**案件有异常情况、需要动态处理**的场景。

---

## 你的项目怎么选？

```
主干流程                    异常分支
（用 DAG 模式）             （用 ReAct 模式）

立案判断                    证据不足 → 动态补充
    ↓ 规则流转              法条置信度低 → 重新检索
证据核验                    处罚争议 → 调用复议风险评估
    ↓ 人工确认
法条匹配
    ↓
处罚裁量
    ↓
审批闭环
```

**建议主干用 DAG 保稳定，异常分支挂一个 ReAct Sub-Agent 处理动态情况。**

---

## "多智能体"体现在哪？

这是你问题的核心。OpenClaw 的多 Agent 不是"多个平等的 Agent 互相商量"，而是：

```
层级一：Orchestrator Agent     → 调度决策
层级二：Domain Agent（可选）   → 子领域专家
层级三：Skill                  → 原子能力执行
```

在你的项目里可以这样设计：

```
Orchestrator Agent
├── 办案 Domain Agent
│   ├── Skill: 立案判断
│   ├── Skill: 证据核验
│   └── Skill: 法条匹配
│
└── 审批 Domain Agent
    ├── Skill: 处罚裁量
    └── Skill: 审批闭环
```

**办案和审批是两个 Domain Agent**，各自管自己的 Skill，Orchestrator 只跟 Domain Agent 说话，不直接碰 Skill。

这样的好处是：当"审批流程"要修改时，只动审批 Domain Agent，不影响办案侧。

---

## 一句话总结

> OpenClaw 的多智能体 = **Orchestrator 负责想，Skill 负责干，Domain Agent 是中间的分组管理层**。从第一步走到最后一步，是 Orchestrator 读 `case_context` 的 `phase` 字段，结合规则或 LLM 推理，决定每次该叫谁干活。

你现在最想深入的是哪块？Orchestrator 的 prompt 设计、DAG 配置语法、还是 Domain Agent 的拆分逻辑？

---

### 问题 / 场景

置信度怎么定义，这是react的关键

### 蒸馏内容

这个问题问到点子上了！置信度是 ReAct 里最容易被糊弄的概念。

---

## 先说一个残酷的事实

> **LLM 本身没有真正的置信度，它输出的"0.85"是生成出来的，不是计算出来的**

所以你要问的真正问题是：

**怎么让置信度变得可信、可解释、可驱动决策？**

---

## 置信度的三种来源

### 来源一：RAG 检索的相似度分数（最客观）

```python
# 向量检索时天然有一个余弦相似度
results = vector_db.search(query, top_k=5)

# 每条结果自带分数
[
  {"chunk": "《行政处罚法》第32条...", "score": 0.91},
  {"chunk": "《无证经营处理办法》第5条...", "score": 0.73},
  {"chunk": "市场监管条例第12条...", "score": 0.61}
]

# 用最高分或加权平均作为法条匹配置信度
confidence = results[0].score  # 0.91
```

这个置信度**有数学依据**，不是 LLM 编的。

---

### 来源二：LLM 的自我评估（需要结构化逼问）

不能直接问"你有多确定"，要**拆解评估维度**：

```
你是执法法条匹配专家，请评估以下匹配结果：

违法事实：{violation_facts}
候选法条：{matched_law}

请从以下4个维度各打分（0-1）：
1. 事实吻合度：违法行为与法条描述的匹配程度
2. 要件完整度：证据是否覆盖该法条的全部构成要件
3. 管辖适配度：该法条是否适用于本案管辖范围
4. 唯一性：是否存在更优先适用的其他法条

只返回JSON，不要解释：
{
  "fact_match": 0.0,
  "element_coverage": 0.0,
  "jurisdiction_fit": 0.0,
  "uniqueness": 0.0
}
```

然后你自己加权计算总置信度：

```python
weights = {
    "fact_match": 0.4,
    "element_coverage": 0.3,
    "jurisdiction_fit": 0.2,
    "uniqueness": 0.1
}

confidence = sum(score[k] * weights[k] for k in weights)
```

**好处：置信度可解释**，执法人员能看到"为什么只有0.6——因为要件完整度只有0.4"。

---

### 来源三：业务规则硬约束（兜底）

某些情况置信度直接由规则决定，不走 LLM：

```python
def apply_hard_rules(result):
    # 缺少关键证据，直接压低
    if result["evidence"]["completeness_score"] < 0.5:
        result["confidence"] = min(result["confidence"], 0.4)
        result["low_confidence_reason"] = "关键证据不足"

    # 法条检索结果唯一且相似度极高，直接拉高
    if len(result["matched_laws"]) == 1 and result["matched_laws"][0]["score"] > 0.95:
        result["confidence"] = max(result["confidence"], 0.9)

    # 涉及自由裁量幅度大的，强制降级要求人工
    if result["penalty_range_width"] > 50000:
        result["confidence"] = min(result["confidence"], 0.6)
        result["force_human_review"] = True

    return result
```

---

## 置信度如何驱动 ReAct 的决策

这才是置信度的核心用途——**Orchestrator 用它来决定下一步动作**：

```
Observe: 法条匹配返回 confidence = 0.58
         low_confidence_reason = "要件完整度仅0.35"

Think:   置信度低于阈值0.75，且原因是要件不完整
         需要先补充证据，再重新匹配法条
         不能直接进入处罚裁量环节

Act:     调用 evidence_verifier，
         传入 missing_elements = ["现场勘查记录", "当事人陈述"]

Observe: 证据补充完成，completeness_score = 0.82

Think:   证据完整度提升，重新触发法条匹配

Act:     再次调用 law_retrieval
         新 confidence = 0.88，超过阈值

Think:   可以进入下一阶段
Act:     流转到 penalty_decision
```

---

## 你们项目的阈值设计建议

```
置信度范围        行为
─────────────────────────────────────────
≥ 0.85           自动流转，AI建议直接展示
0.65 ~ 0.85      流转但标黄，需人工确认
0.40 ~ 0.65      暂停流转，Orchestrator主动补材料
< 0.40           终止该路径，人工接管，全程留痕
```

这四档对应你们的"AI建议·人工决策·系统留痕"原则，**置信度成了触发人工介入的量化开关**。

---

## 一句话总结

> 置信度不是 LLM 说了算的数字，而是 **RAG相似度 + 结构化自评 + 业务硬规则** 三层合成的可解释分数，它的唯一作用是告诉 Orchestrator：**现在该继续走、该补材料、还是该叫人来**。

你们五个决策点里，哪个节点的置信度计算最难定义？我感觉**处罚裁量**那个最复杂。

---

### 问题 / 场景

那这么来看 只有涉及到RAG的部分比较靠谱，其他的容易出现大模型幻觉，我们该怎么规避

### 蒸馏内容

对，你判断得很准。本质上：

> **置信度可信 = 有外部锚点可以验证**

RAG 的向量相似度是外部锚点，所以靠谱。LLM 自评没有锚点，本质是"让它给自己打分"，天然不可信。

---

## 五个决策点的幻觉风险盘点

```
立案判断    ← 中风险   有明确法定条件可以规则化
证据核验    ← 高风险   LLM容易"脑补"证据充分
法条匹配    ← 低风险   RAG锚定，最靠谱
处罚裁量    ← 极高风险  自由裁量空间大，LLM倾向给"中间值"
审批闭环    ← 中风险   流程性强，可结构化
```

---

## 规避策略：按节点类型分治

### 策略一：能规则化的，绝不让 LLM 自由发挥

**立案判断**是最典型的例子。

不要问 LLM "你觉得这个案子该立案吗"，而是：

```python
# 把立案条件拆成结构化核查表
filing_checklist = {
    "has_complainant": bool,        # 有投诉人/举报人
    "in_jurisdiction": bool,        # 在管辖范围内
    "violation_type_valid": bool,   # 违法类型在受案范围
    "not_expired": bool,            # 未超过追诉时效
    "evidence_minimum": bool        # 有初步证据线索
}

# LLM 只做信息抽取，不做判断
# 判断逻辑由代码完成
def can_file_case(checklist):
    return all(checklist.values())  # 规则说了算
```

LLM 只负责**从非结构化文本里抽取字段**，判断逻辑交给代码。

---

### 策略二：RAG + 结构化抽取，替代 LLM 自由生成

**处罚裁量**是幻觉重灾区，LLM 容易直接编一个"听起来合理"的数字。

正确做法是三步走：

```
Step 1: RAG 检索裁量基准表
        ↓
        找到：无证经营，罚款区间 1万~10万
        违法所得倍数：1~3倍

Step 2: 结构化抽取案件要素
        ↓
        LLM 只做抽取：
        {
          "violation_duration_days": 30,
          "illegal_income": 50000,
          "has_prior_violation": false,
          "voluntary_rectification": true
        }

Step 3: 代码计算裁量建议
        ↓
        penalty = calculate_penalty(
            base_range=(10000, 100000),
            factors=extracted_factors,
            rules=penalty_rules  # 来自RAG的裁量规则
        )
        # 输出区间建议，不输出单一数字
        # → "建议罚款区间：2万~4万，依据：..."
```

**LLM 只做抽取，不做计算，计算由代码完成。**

---

### 策略三：输出区间而非单点，强制暴露不确定性

LLM 幻觉有个特征：**它倾向于给一个确定的答案，即使它不确定**。

对抗方法是在 prompt 层面强制要求输出区间和依据：

```
❌ 错误提问方式：
"该案应处罚款多少？"
→ LLM: "应处罚款3万元"  （看起来确定，实际是编的）

✓ 正确提问方式：
"根据以下裁量规则{rules}和案件要素{factors}，
给出罚款的合理区间，并列出支持上限和下限的具体依据。
如果信息不足以判断，必须明确说明缺少什么信息。"
→ LLM: "建议区间2万~5万，
        上限依据：违法持续30天属较长；
        下限依据：主动整改，无前科；
        待确认：违法所得是否含X项"
```

---

### 策略四：证据核验用 Checklist 而非评分

证据核验幻觉最危险，因为 LLM 容易说"证据基本完整"，但实际缺了关键材料。

```
❌ 不要让 LLM 给证据打完整性分数

✓ 让 LLM 对照法定证据清单逐项核查

// 从RAG里检索该案件类型的法定证据要求
required_evidence = rag.search("无证经营案件证据清单")

// LLM 只做 present/missing 判断
{
  "现场检查记录": "present",
  "营业执照核查截图": "present", 
  "当事人询问笔录": "missing",   // 明确缺失
  "违法所得计算依据": "unclear"  // 不确定，需核实
}

// 完整性分数由代码统计，不由LLM给
score = present_count / total_required
```

---

## 整体防幻觉架构原则

```
输入层    结构化抽取        LLM做OCR/NLP，输出字段，不输出判断
           ↓
计算层    规则+代码         判断/计算/评分全部由代码完成
           ↓
检索层    RAG锚定           所有法规依据必须有来源chunk
           ↓
输出层    区间+依据+缺失项  不允许输出无依据的单点结论
           ↓
确认层    人工审核          所有AI输出标注来源，人工对结论负责
```

> **一句话原则：LLM 只做信息搬运和格式转换，所有判断和计算交给代码和规则。**

这样幻觉就算出现，也只出现在抽取层——顶多抽错一个字段，不会影响最终判断逻辑。

你们五个节点里，**证据核验**的 Checklist 从哪里维护？是固定的还是按案件类型动态加载的？这个设计会直接影响 RAG 知识库的结构。

---

### 问题 / 场景

我们刚刚在讨论open claw的多智能体架构和他们一些基本逻辑，我想问一下如果是同一个任务，Hermes、ollamaindex、langchain将会如何

### 蒸馏内容

好，我们把同一个任务——**执法办案五决策点流程**——放到四个框架里横向对比，看清楚本质差异。

---

## 同一个任务，四个框架的思维模型差异

先定义任务：
```
输入：一份执法线索（非结构化文字）
输出：完成立案→证据→法条→裁量→审批的完整流转
要求：有人工确认节点、有审计日志、私有化部署
```

---

## OpenClaw
**思维模型：积木式编排**

```
Orchestrator 是显式的调度智能体
Skill 是独立注册的原子单元
流程 = Orchestrator 读状态 → 选 Skill → 写状态 → 循环
```

```python
# 你显式定义每个Skill是什么
registry.register(skill_id="law_retrieval", endpoint="...")

# Orchestrator 显式决策
if case_context.phase == "evidence_done":
    orchestrator.call_skill("law_retrieval", context)
```

**优势**：Skill 边界清晰，可独立替换，审计日志天然按 Skill 切分

**劣势**：需要自己维护 Skill Registry，框架本身较新，社区小

---

## LangChain
**思维模型：链式组合 + Tool 调用**

```
Agent = LLM + Tools
流程 = Chain(Chain(Chain(...)))
每个 Tool 就是你的 Skill
```

```python
from langchain.agents import AgentExecutor, Tool

tools = [
    Tool(name="立案判断", func=filing_judge_fn, description="..."),
    Tool(name="法条匹配", func=law_retrieval_fn, description="..."),
    Tool(name="处罚裁量", func=penalty_fn, description="..."),
]

agent = AgentExecutor(
    agent=ReActAgent(llm=llm, tools=tools),
    tools=tools
)

# LLM 自己决定调用哪个 Tool、什么顺序
agent.run("处理这个执法案件：{case_input}")
```

**关键差异**：Tool 的选择完全依赖 LLM 读 description 来决定

```
# 幻觉风险点在这里
Tool(description="当需要匹配法条时使用")
# LLM 可能跳过证据核验直接调法条匹配
# 因为没有强制顺序约束
```

**优势**：生态最丰富，文档最多，集成最广

**劣势**：流程顺序靠 LLM 自己把握，执法这种强合规场景风险高；Chain 嵌套深了难以调试

---

## LlamaIndex
**思维模型：以数据为中心，RAG 优先**

```
核心不是 Agent 编排
核心是：如何让 LLM 精准检索和使用知识
```

```python
from llama_index import VectorStoreIndex, QueryEngine

# LlamaIndex 真正擅长的
law_index = VectorStoreIndex.from_documents(law_docs)
penalty_index = VectorStoreIndex.from_documents(penalty_docs)

# 多个知识库的联合查询
query_engine = RouterQueryEngine(
    selector=LLMSingleSelector(),
    query_engine_tools=[
        QueryEngineTool(law_index, description="法条库"),
        QueryEngineTool(penalty_index, description="裁量基准库"),
    ]
)

# Agent 能力是后来加的，不是核心设计
agent = ReActAgent.from_tools([query_engine_as_tool])
```

**关键差异**：它的 Agent 是为了更好地用数据，不是为了编排流程

```
LlamaIndex 的强项                LlamaIndex 的弱项
─────────────────────────────────────────────
法条 RAG 检索精度高              流程编排不是设计目标
多知识库路由                     人工确认节点难以插入
文档解析能力强                   审计日志需自己实现
增量更新知识库方便               多 Agent 协作较弱
```

**优势**：你们项目里**法条检索**这个 Skill 用 LlamaIndex 来实现最合适

**劣势**：用它来做整个办案流程的编排，是用锤子拧螺丝

---

## Hermes
**思维模型：消息驱动的多 Agent 通信**

```
每个 Agent 是独立进程
Agent 之间通过消息队列通信
没有中心化 Orchestrator，是去中心化协作
```

```python
# 每个决策点是一个独立 Agent
class EvidenceAgent(HermesAgent):
    def on_message(self, msg):
        if msg.type == "evidence_check_request":
            result = self.check_evidence(msg.payload)
            # 不是返回给 Orchestrator
            # 而是广播给下一个 Agent
            self.send(
                to="LawRetrievalAgent",
                message={"type": "law_match_request", "payload": result}
            )

# Agent 之间点对点或广播通信
# 没有中心调度者
```

**关键差异**：去中心化意味着没有一个单点知道全局状态

```
Hermes 擅长                    Hermes 不擅长
─────────────────────────────────────────────
高并发、多案件同时处理          单案件线性强依赖流程
Agent 独立扩容                  全局状态追踪困难
某个 Agent 挂了不影响其他       审计日志要聚合多个 Agent
事件驱动的异步场景              强顺序、强合规的场景
```

---

## 四框架横向对比表

```
维度              OpenClaw    LangChain   LlamaIndex  Hermes
──────────────────────────────────────────────────────────────
流程编排能力        ★★★★★      ★★★★        ★★          ★★★
RAG 集成质量        ★★★         ★★★         ★★★★★       ★★
强顺序保证          ★★★★★      ★★           ★★          ★★
人工确认节点        原生支持    需自建       需自建       需自建
审计日志            原生支持    需自建       需自建       聚合困难
私有化部署          友好        友好         友好         复杂
国产模型适配        好          一般         一般         一般
多案件并发          ★★★         ★★★          ★★★         ★★★★★
社区生态            小          最大         大           小
调试难度            低          高           中           高
```

---

## 你们项目的最优解

不是单选题，而是**分层使用**：

```
编排层    OpenClaw          负责流程调度、状态管理、人工确认
    ↓
检索层    LlamaIndex        法条RAG、裁量基准检索，作为一个Skill注册进OpenClaw
    ↓
执行层    各Skill内部        立案判断用规则引擎，证据核验用Checklist，裁量用代码计算
```

LangChain 在你们场景里**不推荐作为主框架**，原因就一个：

> 执法办案是强合规、强顺序的场景，不能让 LLM 自己决定跳过哪个节点。

Hermes 适合将来**多案件高并发**时做横向扩展，现在 MVP 阶段引入会增加不必要的复杂度。

这也是你们选型报告里推 OpenClaw 的核心论据：**合规场景需要可预测的流程控制，不能把流程顺序的决策权交给 LLM。**

---

### 问题 / 场景

多案件并发的时候，我为什么不选择独立的open claw进行处理 为什么要选择Hermes

### 蒸馏内容

这个问题问得很犀利，而且坦白说——

> **你完全可以用多个 OpenClaw 实例处理并发，大多数场景下这就够了。**

选 Hermes 的理由需要非常具体，否则就是过度设计。我们来拆解清楚：

---

## 多个 OpenClaw 实例处理并发，为什么能 work

```
案件A → OpenClaw 实例1 → 独立的 case_context_A
案件B → OpenClaw 实例2 → 独立的 case_context_B  
案件C → OpenClaw 实例3 → 独立的 case_context_C
```

每个案件的 context 完全隔离，互不干扰。这是**水平扩展**，Kubernetes 直接支持，运维成本极低。

**对于执法办案场景，99% 的并发需求这样就解决了。**

---

## 那什么时候 OpenClaw 扛不住，需要 Hermes？

差异只在一个关键词：**跨案件的协作需求**。

### 场景一：多个案件共用同一个稀缺资源

```
案件A 需要 法条检索Skill
案件B 需要 法条检索Skill
案件C 需要 法条检索Skill

同时涌入 → OpenClaw 三个实例各自调法条检索
         → 法条检索服务被打爆
```

OpenClaw 的每个实例不知道其他实例的存在，无法协调资源竞争。

Hermes 的消息队列天然做了**背压控制**：

```
案件A B C → 消息队列 → 法条检索Agent（控制自己的消费速度）
                      → 处理完一个再取下一个
```

---

### 场景二：一个案件需要拆分给多个 Agent 并行处理

```
// 串行（OpenClaw 默认）
证据核验(30s) → 法条匹配(20s) → 裁量(15s) = 65s

// 并行（Hermes 擅长）
同一案件：
  ├── 法条匹配Agent  ← 同时启动
  └── 类案检索Agent  ← 同时启动
        ↓ 两个结果都回来后
      裁量Agent 综合处理 = 35s
```

OpenClaw 的 DAG 也能做并行节点，但**跨实例的结果汇聚**需要自己实现。Hermes 的消息机制天然支持 fan-out/fan-in。

---

### 场景三：案件之间有关联，需要互相感知

```
案件A：张三无证经营
案件B：张三同一地点再次被举报

// OpenClaw 两个实例
实例1 不知道实例2 在处理同一个人
→ 可能给出不一致的处罚建议
→ 合并处罚、从重处罚的逻辑无法触发

// Hermes
案件B 的 Agent 发消息广播："当事人：张三"
案件A 的 Agent 收到："我也在处理张三，通知裁量Agent从重"
```

---

## 用一张图说清楚本质差异

```
OpenClaw 多实例            Hermes

[实例1] [实例2] [实例3]    [Agent1]─消息─[Agent2]
   ↓       ↓       ↓           ↑               ↓
各自      各自    各自       消息            [Agent3]
独立      独立    独立        队列          ↗
                              ↑
                          [Agent4]

实例间：互不感知            Agent间：可以互相通信
扩展方式：加机器            扩展方式：加消费者
协调方式：靠外部负载均衡    协调方式：靠消息路由
```

---

## 对你们项目的实际判断

```
你们当前阶段的并发场景：

经开区执法局
├── 同时在办案件：几十个（不是几千个）
├── 案件之间关联性：偶发（不是常态）
├── 单案件内并行需求：有限
└── 运维团队规模：小

→ 结论：OpenClaw 多实例完全够用
```

Hermes 真正值得引入的时间点是：

```
✓ 同时在办案件超过500个
✓ 案件关联检测成为常态业务需求（比如涉案主体黑名单联动）
✓ 单案件需要多个 Agent 并行加速，且有明确的时间 SLA
✓ 有专门的基础设施团队维护消息队列
```

---

## 一句话总结

> **OpenClaw 多实例解决的是"量"的并发，Hermes 解决的是"协作"的并发。你们现在的瓶颈是量，而且量还没到需要 Hermes 的级别。**

选型报告里推 Hermes 作为未来扩展选项是合理的，但 MVP 阶段引入它的边际成本远大于收益。这个判断本身就是你们选型报告的核心价值之一。

---

### 问题 / 场景

Hermes和open claw的优缺点，我对消息队列比较感兴趣

### 蒸馏内容

好，我们聚焦在消息队列这个点上深挖，这是理解两者本质差异的钥匙。

---

## 先把消息队列是什么说清楚

```
没有消息队列：

调用方 ──直接调用──→ 被调用方
         同步等待
         被调用方挂了，调用方也挂了

有消息队列：

调用方 ──扔消息──→ [队列] ──取消息──→ 被调用方
         不等待              自己的节奏
         队列帮你存着         挂了重启继续消费
```

本质是**解耦**：生产者和消费者不需要同时在线，不需要知道对方是谁。

---

## OpenClaw 的通信模型

OpenClaw 是**同步调用**为主：

```
Orchestrator
    │
    │ HTTP/RPC 直接调用
    ↓
  Skill A  ──完成──→ 返回结果给 Orchestrator
                          │
                          │ Orchestrator 拿到结果
                          │ 再调用下一个
                          ↓
                        Skill B
```

```
特点：
- 调用链路清晰，易于追踪
- Skill 必须在线才能被调用
- Orchestrator 是单点协调者
- 一个 Skill 超时，整个流程卡住
```

这对执法办案够用，因为：

```
立案判断 → 等结果 → 证据核验 → 等结果 → 法条匹配
```

本来就是串行的，同步调用反而让流程更可控。

---

## Hermes 的通信模型

Hermes 是**消息驱动**为主：

```
EvidenceAgent
    │
    │ 发消息到队列（不等回复）
    ↓
[消息队列]
    │
    │ LawAgent 自己来取
    ↓
LawAgent ──处理完──→ 发消息到队列
                          │
                          ↓
                     PenaltyAgent 取消息
```

```
特点：
- 发完消息就走，不阻塞
- Agent 挂了，消息还在队列里等它重启
- 没有中心 Orchestrator，每个 Agent 自治
- 天然支持重试、死信队列、消息持久化
```

---

## 消息队列带来的具体能力差异

### 能力一：削峰填谷

```
OpenClaw 多实例：
早上9点执法人员上班，100个案件同时提交
→ 100个实例同时启动
→ 法条检索服务瞬间被100个并发请求打爆

Hermes 消息队列：
100个案件 → 全部进队列
法条检索Agent → 每次取10个处理
→ 自动平滑，服务不会被打爆
```

---

### 能力二：消息持久化与断点续传

```
OpenClaw：
证据核验进行到一半，服务器重启
→ 这个案件的状态丢失
→ 需要自己实现状态持久化

Hermes：
证据核验进行到一半，Agent 挂掉
→ 消息还在队列里，标记为"未确认"
→ Agent 重启后自动重新消费
→ 断点续传是消息队列的原生能力
```

这对执法系统很重要——**案件不能因为服务重启而丢失进度**。

---

### 能力三：死信队列（这个最有价值）

```
正常流程：
案件消息 → LawAgent 处理成功 → 确认消费 → 消息删除

异常流程：
案件消息 → LawAgent 处理失败 → 重试3次 → 还是失败
→ 自动转入死信队列（DLQ）
→ 告警通知人工
→ 人工处理完后手动重新投递

OpenClaw 里你需要自己实现这套逻辑
Hermes 的消息队列原生支持
```

对执法场景：**任何一个案件不能静默失败，死信队列是兜底机制**。

---

### 能力四：消息路由与过滤

```
Hermes 可以做基于内容的路由：

案件消息 {case_type: "无证经营", severity: "重大"}
    ↓
消息队列根据规则路由
    ├── severity == "重大" → 发给高优先级处理队列
    ├── case_type == "食品安全" → 发给专项Agent
    └── 其他 → 发给普通队列

OpenClaw 里这个逻辑要写在 Orchestrator 的代码里
Hermes 里这是消息中间件的配置
```

---

## 两者完整对比

```
维度                  OpenClaw              Hermes
────────────────────────────────────────────────────────
通信方式              同步调用              异步消息
流程控制              Orchestrator集中控制  Agent自治分散
状态管理              case_context集中存储  消息携带状态
服务依赖              Skill必须在线         队列解耦，可离线
故障处理              需自建重试逻辑        死信队列原生支持
断点续传              需自建               原生支持
削峰填谷              需外部负载均衡        队列天然支持
消息持久化            需自建               原生支持
优先级队列            需自建               原生支持
跨Agent通信           经由Orchestrator      直接发消息
调试难度              低，链路清晰          高，消息流难追踪
运维复杂度            低                   高（需维护MQ）
适合场景              强顺序，强合规        高并发，松耦合
```

---

## 消息队列最值得你关注的一个点

执法办案有个特殊需求：**审计日志必须完整**。

消息队列天然就是一个有序的事件日志：

```
队列里存的每一条消息就是一个事件：

[10:00:01] 案件BJ-001 进入立案判断
[10:00:03] 案件BJ-001 立案判断完成，结果：通过
[10:00:03] 案件BJ-001 进入证据核验
[10:00:15] 案件BJ-001 人工确认证据，操作人：张警官
[10:00:16] 案件BJ-001 进入法条匹配
...

这本身就是完整的案件操作日志
不需要额外开发审计功能
```

这在 OpenClaw 里需要自己往 case_context 里写日志，在 Hermes 里**消息历史本身就是日志**。

---

## 结论

```
现在选 OpenClaw 的理由：
- 流程可预测，合规风险低
- 调试简单，团队上手快
- 运维成本低
- 案件量级不需要消息队列

未来引入消息队列的触发条件：
- 需要断点续传（服务不稳定时）       ← 最先遇到
- 需要优先级队列（重大案件插队）      ← 业务驱动
- 案件量超过单实例处理能力            ← 规模驱动
- 需要跨系统集成（对接其他政务系统）  ← 集成驱动
```

你对消息队列感兴趣，最值得深入的方向是**死信队列和消息持久化**，这两个在政务系统里是刚需，迟早要做。到时候不一定要换 Hermes，在 OpenClaw 架构里挂一个 Kafka 或 RabbitMQ 也能获得这些能力。

---

## 来源

- 原对话：Skill和agent的区别与联系
- 对话时间：2026-06-05 10:31 — 2026-06-05 11:36
- 原始对话 UUID：`c9a32048-64df-4a46-a90d-51067a54927f`
- 时间均已换算为北京时间（Asia/Shanghai）。
