---
title: "OpenAI和Claude代码协议的区别"
category: "技术概念"
created: "2026-07-06 16:36"
updated: "2026-07-06 16:40"
claude_conversation_id: "0b7e3428-90e8-486f-9125-f94a3da9289f"
tags:
  - "技术概念"
  - "AI网关"
  - "PRD"
  - "大模型"
  - "产品方法"
  - "API"
---

# OpenAI和Claude代码协议的区别

> [!abstract] 蒸馏说明
> 本文从 Claude 原始对话中提取，已去除重复消息、寒暄和无正文内容；保留可复用的解释、框架、案例与操作建议。观点来自历史对话，涉及产品现状或厂商能力时应重新核验时效性。

## 核心索引

- 核心差异
- 1. 端点与认证方式
- 2. 消息结构:系统提示词的位置不同
- 3. 响应体的"壳"不一样
- 4. 工具调用(Function Calling)的实现路径不同
- 5. 结束原因(finishreason vs stopreason)命名体系不同
- 6. Anthropic 独有、OpenAI 没有对应字段的能力
- 对你的网关 PRD 意味着什么
- 方案一:网关层做双向协议转换(目前最主流)
- 方案二:双入口并存,不强行统一
- 方案三:协议伪装(client 看到的协议 ≠ 实际调用的模型)
- 但这里有个对你 PRD 很关键的现实情况
- 如果从零自建协议转换层
- 但你的情况不是这个
- 真正难的部分,是两块

## 知识内容

### 问题 / 场景

openai的协议和Claude code协议有什么区别

### 蒸馏内容

一句话先确认理解:你问的应该是 **OpenAI Chat Completions API** 和 **Claude Code 底层依赖的 Anthropic Messages API** 这两套"请求/响应协议"之间的差异——这个问题正好卡在你亿道网关 PRD 的核心矛盾上,所以我按对网关设计有影响的维度来拆。

## 核心差异

**1. 端点与认证方式**
- OpenAI:`POST /v1/chat/completions`,Bearer Token 认证(`sk-`开头)
- Claude Code:`POST /v1/messages`,专用 Header `x-api-key` + 必须携带 `anthropic-version` 版本号

这意味着你的 new-api 网关如果要同时服务两类客户端,不能用一套鉴权中间件通吃,得分轨处理。

**2. 消息结构:系统提示词的位置不同**
- OpenAI:system 是 messages 数组里的一条(`role: "system"`),混在对话历史里
- Anthropic:system 是独立字段,和 messages 数组分开,且可以在流式过程中动态调整

**3. 响应体的"壳"不一样**
- OpenAI 响应外面套一层 `choices[]` 数组(哪怕只有一个结果也强制数组包装)
- Anthropic 直接返回 `content[]` 数组,没有 choices 这层壳

**4. 工具调用(Function Calling)的实现路径不同**
- OpenAI:模型返回 `tool_calls`,你执行完工具后用 `role: "tool"` 的消息把结果传回去
- Anthropic:工具调用和结果都封装成 content block(`tool_use` / `tool_result`),是内容数组里的元素,不是独立的 role

**5. 结束原因(finish_reason vs stop_reason)命名体系不同**
- OpenAI:`stop` / `tool_calls` / `length`
- Anthropic:`end_turn` / `tool_use` / `max_tokens` / `pause_turn` / `refusal`(粒度更细)

**6. Anthropic 独有、OpenAI 没有对应字段的能力**
- Extended thinking(`type: "thinking"` 的推理过程回传)
- Prompt caching(`cache_control` 细粒度缓存断点)
- Citations(引用溯源到具体文档片段)

## 对你的网关 PRD 意味着什么

这套差异直接砸在你的 P0 上——**如果新-api 要同时支撑走 OpenAI 协议的调用和走 Claude Code(Anthropic 协议)的调用,`/api/log/stat` 这类日志接口拿到的原始字段结构是不一样的**(比如 usage 字段:`prompt_tokens/completion_tokens` vs `input_tokens/output_tokens`)。你之前提到需要自定义 ETL 层来补 23 指标里 new-api 覆盖不到的部分,这里可能还要再加一层"协议归一化",在 ETL 之前先把两套协议的原始日志转成统一内部格式,否则六大主题里涉及 token 消耗、调用次数的指标口径会对不齐。

行业里目前的通行做法(Portkey、sdcb/chats 这类网关)是维护一个内部统一消息格式,两套协议各自做适配器转换进来,而不是让上层业务逻辑直接感知底层协议差异。

这个协议归一化层,你觉得该放在网关的接入层做,还是等日志落地后在 ETL 阶段统一清洗?这两种选择对你的多级 Token 池设计和 DingTalk 权限绑定的实时性要求,可能会有不同的取舍。

---

### 问题 / 场景

现在对两套协议的兼容的主流解决方案是什么

### 蒸馏内容

主流方案基本收敛成三个层次,而且你选的 new-api 本身就是走的第一种路子,所以这个问题直接决定了你 PRD 里协议归一化这块该怎么设计。

## 方案一:网关层做双向协议转换(目前最主流)

网关内部维护一套统一格式,对外同时暴露多套入口,请求进来后按格式转换成统一格式处理,响应出去前再转回对应协议。

- **LiteLLM** 走的是"以 OpenAI 协议为统一内核"的路线——所有厂商(Anthropic、Gemini、Bedrock……)都被转成 `/v1/chat/completions` 这一种形状,应用层代码不用感知底层差异。
- **new-api**(你正在用的底座)走的是更彻底的路子:同时支持将各种大模型互相转换为 OpenAI 兼容、Claude 兼容或 Gemini 兼容格式,是个人和企业模型管理的统一网关。也就是说 new-api 是**三种协议入口并存**,而不是像 LiteLLM 那样压扁成一种。这个选型方向是对的,因为 Claude Code 严格依赖 Anthropic 原生协议,压扁到 OpenAI 格式会丢信息。

## 方案二:双入口并存,不强行统一

行业内的共识是:**不要把两套协议硬编码成一种 JSON**。因为 Anthropic 的 extended thinking、prompt caching(`cache_control`)这些字段 OpenAI 没有对应物,强行统一要么丢信息,要么网关内部要维护复杂映射,还会导致排错时无法对照官方文档。所以主流网关(new-api、Higress、多数聚合平台)现在的做法是:同一域名下 `/v1/chat/completions` 和 `/v1/messages` 两个入口并存,按请求路径路由到不同的处理逻辑,而不是合并成一个"万能协议"。

## 方案三:协议伪装(client 看到的协议 ≠ 实际调用的模型)

反过来利用协议转换层,让 Claude Code(走 Anthropic 协议)背后实际调用的是 OpenAI 模型,或者让 OpenAI 客户端背后实际调的是 Claude——本质还是双向 adapter,只是用在"体验层解耦"上,让团队能用 Claude Code 的交互体验去调用更便宜的模型。

## 但这里有个对你 PRD 很关键的现实情况

我查了 new-api 的 GitHub issue 区,协议转换层**目前还是有损的、不是无缝的**,这几类问题值得你放进依赖风险附录:

- **字段语义不完全对等导致的路由/校验 bug**:OpenAI 格式的 `parameters: null` 转 Anthropic 的 `input_schema` 时会被直接透传而不是正确映射,导致下游校验失败
- **Claude 专属参数在 OpenAI 兼容端点会被静默丢弃**:比如通过 `/v1/chat/completions` 调用 Claude 模型时,`output_config`(含 task_budget)这类 Claude 独有参数会被无声吞掉,客户端拿到 200 却不知道参数没生效
- **计费口径在跨协议场景下会失真**:Anthropic 渠道走 OpenRouter 中转时,折扣费用计算不准

这三类问题直接踩在你的北极星指标上——"月度调用可追溯到组织节点"和"成本 chargeback"这两个 P0,如果协议转换层本身有损,你的 ETL 归一化拿到的原始数据可能就已经是错的,不是清洗能解决的问题,而是上游数据源可信度的问题。

你觉得这类"协议转换有损"的风险,是该写进附录 D 的技术依赖风险,还是要单独拉一条验收标准去测试关键路径(比如 Claude 专属参数透传)?这可能会影响你怎么设计成本 chargeback 那部分的容错逻辑。

---

### 问题 / 场景

这个开发起来困难吗

### 蒸馏内容

一句话先确认:你问的应该是"这套协议兼容/转换层"开发起来难不难——但这里有个关键判断要先分清楚,因为难度完全取决于你是**从零自建**还是**基于 new-api 做治理层**,这两种情况难度差一个数量级。

## 如果从零自建协议转换层

有实测数据:一个高级工程师大概需要 **8-12 周做到能上生产**,上线后**每月还要投入 20-30% 工时维护**。真实案例是某团队自建 6 周后发现 Anthropic 的工具调用流式格式和 OpenAI 不一样,重写适配层又花了 3 周,两个月后 Google 又改了 SDK 的流式格式——协议适配是**持续性工作量,不是一次性投入**,因为三家还在不停地各自演进(比如 OpenAI 后来的 Responses API、Anthropic 的交错思考),协议差异只会越来越多不会收敛。

## 但你的情况不是这个

你选的是基于 **new-api** 做治理层,协议转换这部分 new-api 已经帮你做了——它本身的定位就是把各种大模型互转成 OpenAI/Claude/Gemini 兼容格式,这是它的核心能力,你不需要重新造轮子。

所以你真正要面对的开发工作,难度结构是这样的:

**不难的部分**:接入 new-api、配置渠道路由、跑通基本的双协议入口——这些是现成能力,配置层面的工作。

**真正难的部分,是两块**:

1. **验证 new-api 转换层的"损耗"**——上一轮我提到的那几个 GitHub issue(Claude 专属参数在 OpenAI 兼容端点被静默丢弃、跨协议计费折扣不准)不是配置问题,是开源项目本身还没补全的边界情况。你没法"开发"解决它,只能:自己写验收测试把这些边界场景跑一遍确认现状、等上游修复、或者在自己的网关层加一道兜底校验(比如发现关键字段被吞掉就报警,而不是静默通过)。这块工作量不大,但需要提前识别,不然会变成上线后才发现的坑。

2. **你自己的 ETL/归一化层**——这才是真正的开发主战场。因为不同协议下 `usage` 字段命名不同(`prompt_tokens` vs `input_tokens`)、`/api/log/stat` 能覆盖的字段和你 23 指标要求的字段之间有 gap,你得写数据管道把 new-api 吐出来的原始日志清洗、映射、聚合成六大主题的口径。这个工作量取决于 gap 有多大,是纯工程实现问题,不涉及协议本身的不确定性,难度可控、可估。

一句话总结:协议兼容这层"表面上看起来最吓人",实际因为你选了 new-api,已经帮你把最脏的活干了;真正要投入研发精力的,是**验证转换层的准确性**和**你自己的指标 ETL 层**这两块——前者是测试+踩坑成本,后者是纯粹的工程量。

你想不想先估一下 ETL 层的 gap 有多大——比如拿 `/api/log/stat` 现有字段和你 23 个指标逐条对一遍,看看有几个指标是 new-api 原生覆盖不到、必须自己算的?这个对照结果直接决定这块的开发排期。

---

## 来源

- 原对话：OpenAI和Claude代码协议的区别
- 对话时间：2026-07-06 16:36 — 2026-07-06 16:40
- 原始对话 UUID：`0b7e3428-90e8-486f-9125-f94a3da9289f`
- 时间均已换算为北京时间（Asia/Shanghai）。
