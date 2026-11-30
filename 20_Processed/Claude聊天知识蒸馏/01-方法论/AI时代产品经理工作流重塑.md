---
title: "AI时代产品经理工作流重塑"
category: "方法论"
created: "2026-06-27 00:06"
updated: "2026-06-28 23:02"
claude_conversation_id: "f539d53b-8f38-46d8-a176-d5ad114f25b6"
tags:
  - "方法论"
  - "Agent"
  - "PRD"
  - "Vibe-Coding"
  - "面试"
  - "产品方法"
  - "知识管理"
  - "API"
  - "工作流"
---

# AI时代产品经理工作流重塑

> [!abstract] 蒸馏说明
> 本文从 Claude 原始对话中提取，已去除重复消息、寒暄和无正文内容；保留可复用的解释、框架、案例与操作建议。观点来自历史对话，涉及产品现状或厂商能力时应重新核验时效性。

## 核心索引

- 一、先拆解：PM 工作流的本质分层
- 二、驾驭工程：把"决策点"做成真实架构，不是比喻
- 三、Vibe coding 面试考察的，其实不是写代码能力
- 四、黑客松学习系统：不用"养"，Anthropic 已经做好了原生方案
- 五、回到亿道：端侧模型 + AIPC 场景下，这套系统该往哪边倾斜
- 公司电脑（华为笔记本）装配计划
- 第一步：系统层
- 确认 Windows 版本（Win10 1809+/Win11 都支持），更新到最新
- 第二步：Claude Code + Codex 双装
- 第三步：CLAUDE.md / 记忆迁移——这是你提的需求里最需要做减法的一步
- 第四步：账号与密钥隔离
- 第一轮提问的要点（最初的整体诉求）
- 资源条件：无限token额度、Claude Code、Codex会员等
- 趋势观察：企业越来越考察PM的vibe coding能力，自己有黑客松经验
- 终极目标：用好多种AI工具，探索出一条新的PM工作路径，实现最快的进步速度
- 第二轮提问的要点（要求逐点拆成可决策的颗粒度）
- 新增的具体现状信息：
- 要求方式：从基础设施现状出发，从头开始系统性解决，而不是停留在战略层面

## 知识内容

### 问题 / 场景

我即将入职深圳亿道研究院，主要任务是端侧模型和AIPC，我的角色是产品经理，你应该知道我过去的实习经历，我希望能在这次的工作中重塑产品经理的工作流，结合我的open claw的项目经历，让我变成其中的决策点使用各种方式去帮我优化工作流程，你需要把产品经理的工作流程拆解清楚然后回到第一性原理发现有哪些是在AI时代不需要做的了，或者AI能做的更好。我有的资源是无限的token额度和Claude code、codex会员等等资源。然后我发现越来越多企业考察产品经理的vibe coding能力，我也尝试过黑客松，我需要将GitHub上优秀黑客松案例的思路和经验进行学习或者其他的有分享出来的黑客松幕后故事，这个可以做成一个定时任务（或养一只open claw进行总结）让我进行学习。优秀的vibe coding项目和黑客松项目可以变成我的工作提效工具。最后我觉得驾驭工程在如今非常重要如何通过控制一个智能体让他去操纵多个智能体提升效率至关重要，还有包括Claude code、codex的驾驭工程理念也值得我学习。我需要利用好无限的AI额度和多种AI工具去尝试出一条新的产品经理工作路径和不断进化过程，达到最快的进步速度。

### 蒸馏内容

This is genuinely useful — there's been real movement here. Let me check a couple more angles before I put together the full answer.
Excellent, very rich material. Let me check one more thing — whether Claude has a native scheduled-task feature, since that's directly relevant to the "养一只 OpenClaw 做总结" idea.
This confirms there's a real, native feature for exactly what they want — great, this grounds the practical recommendation well. Now let me think through the structure and write the full response. This is dense enough that a diagram for the restructured workflow will genuinely help.
Good, now I have what I need to build a clear structural diagram. Let me put together the full response.

The first‑principles question you're raising is the right one — most people in this transition ask "怎么用 AI 提效" (怎么用工具)，你问的是"工作流的哪一层该被重写"，这是产品思维而不是工具思维。我先把骨架拆给你看，再落到亿道这个具体场景。

## 一、先拆解：PM 工作流的本质分层

传统 PM 工作流可以拆成四层，每层的"AI 可替代度"完全不同：
**第一性原理的结论**：AI 时代不是"PM 要不要学技术"，而是"PM 的工作重心要往上挪两层"。执行层和表达层的初稿都该交给 agent；你的精力应该几乎全部花在判断层和决策层——这正好对应你自己提出的"我变成决策点"，方向是对的，下面我把它落成可执行的系统。

## 二、驾驭工程：把"决策点"做成真实架构，不是比喻

你提到的"驾驭工程"现在已经是 2026 年 Claude Code 的官方能力名称了（不只是个人感悟）。Anthropic 5 月底上线了 **Dynamic Workflows**：一个主 agent 可以在单次会话里规划并并行调度几十到上百个子 agent，每个子 agent 有自己独立的上下文窗口、工具权限，甚至可以用不同模型；主 agent 只负责拆任务、分发、汇总，不亲自读细节。这跟"产品经理拆需求给不同执行者，自己只看汇总和拍板"是同构的架构——你可以直接把这个机制当成自己工作流的技术底座，而不是停留在哲学层面理解。

具体落地建议（结合你 OpenClaw 选型经验，这套你应该不陌生）：

**主 agent（你的"虚拟 Chief of Staff"）**职责：
- 接你的一句话模糊需求，拆成可分发的子任务
- 给每个子任务配置最小必要的工具权限（这点很重要——子 agent 不该有你账号的全部权限，否则出错你兜不住责任）
- 汇总子 agent 结果，**只把"判断层"的问题抛给你**，执行层的结果直接归档

**典型子 agent 分工**（写成 `.claude/agents/*.md` 文件，定义 name/description/tools/system prompt）：
- `prd-drafter`：拿你的一句话需求，套你已有的十段式 PRD 框架出初稿
- `competitor-scanner`：定时扫端侧模型/AIPC 赛道的竞品动态
- `hackathon-curator`：见下一节
- `vibe-prototype`：把你的产品构想直接转成可点击的 demo（这是你 vibe coding 能力的核心载体）

行业实践提示：3-5 个并发子 agent 是大多数任务的甜蜜点，超过这个数你会把省下的时间花在"合并各个子agent的总结"上——这条对你尤其重要，因为亿道是端侧模型团队，资源不是无限层层叠加越多越好,而是控制在你能"一眼审完"的范围内,这也是面试官真正想看的能力（见下一段）。

## 三、Vibe coding 面试考察的，其实不是写代码能力

我查了最近的讨论，一个反复出现的观点值得你直接拿来武装自己：现在大厂面试官已经不问"AI 做不到什么"了——2026 年的 Claude Code、Codex 写复杂业务逻辑、处理并发都已经很强，继续说"AI 做不了 X" 只会显得脱离实际。真正区分人的，是这五件 AI 替代不了的事：定义问题、构建上下文质量、验证业务语义（不是看代码能不能跑，是看行为是否符合业务意图）、做最终选型决策、控制 token 成本。

这五条几乎是你"判断层+决策层"的另一种表述。建议你把这套语言直接整理进你的 ByteDance 面试话术库（结合你已有的"一句话背景→核心问题→分点方案→量化结果"框架）：**"AI 很强，但它需要精确的问题定义和业务语义校验，这是我的优势所在"**——而不是泛泛地说"我懂一点技术"。

## 四、黑客松学习系统：不用"养"，Anthropic 已经做好了原生方案

你想做的"定时任务/养一只 open claw 总结优秀黑客松案例"——这个具体好消息是：**不需要自己搭基础设施**，Claude 现在原生支持三种定时任务，而且就是冲着你说的这种场景设计的：

- **Claude Cowork 定时任务**：在 Desktop App 里 `/schedule`，可以设置每日/每周自动跑一个 prompt，结果以独立线程留存，方便你横向对比每天抓到的内容
- **Claude Code 云端定时任务**（claude.ai/code/scheduled）：跑在 Anthropic 云端，不依赖你电脑开机，更适合"长期养着不管"的场景
- 配合 Claude in Chrome 或 Firecrawl 这类连接器，可以直接做"每周抓 GitHub Trending + 知名黑客松（如 HackMIT、字节内部黑客松分享、Devpost 获奖项目）的技术博客，提炼出可复用的 prompt 设计/agent 架构思路，归档成你自己的知识库"

具体 prompt 设计建议（你可以直接套用我们做 VoiceDraw 时验证过的思路）：不要让 agent 简单"总结新闻"，而是让它按你的框架抽取结构化信息——**项目解决的核心矛盾是什么 / 用了什么 agent 架构 / 有没有公开的 token 成本和延迟数据 / 这个思路能不能迁移到端侧场景**。这样攒出来的不是资讯库，是你自己的"模式库"，复用到亿道的产品构想里效率会高很多。

## 五、回到亿道：端侧模型 + AIPC 场景下，这套系统该往哪边倾斜

端侧模型/AIPC 有它自己的特殊性，会重新定义你"判断层"该关注什么：成本（端侧算力比云端贵得多，决策权重和你之前做 VoiceDraw 时"<1000 token/交互"的 ROI 约束是一回事）、延迟和隐私边界（端侧的核心卖点常常正是"不联网/不出端"，这会限制你能用哪些 agent 架构去验证产品构想——你的 vibe coding 原型如果调用云端 API，验证出来的体验和真实端侧体验可能是两个产品）。这是我建议你入职后第一周就去确认的边界，而不是等做完了才发现方向偏了。

---

这套系统的核心其实不是"用更多 AI 工具"，而是你愿不愿意把自己从"执行者"真正退到"决策点"的位置——这中间最难的不是搭 agent 架构，而是克制住亲自下场改细节的冲动。你觉得在亿道的前三十天，你最难放手不管、最想自己盯着改的会是哪一层？

---

### 问题 / 场景

可能我的输入比较长让你注意力失焦了，我希望你对我上面提出的每一个点都拓展并找出决策点让我决策（plan模式），我们需要头脑风暴，直到把我上面说的问题全部解决，比如说我现在其实会拿到两台电脑，我的Claude code目前接的还是DeepSeek API等等现状以及我们需要改进的地方，我们可以从头开始解决

### 蒸馏内容

I hear the recalibration — you want full Plan-mode coverage of every thread you raised, not a synthesized executive summary. Let me actually go point by point, and at each one stop at a real decision rather than assuming an answer for you. I'll hold off on the diagram this round since what you need right now is decision points, not another diagram on top of one you already have.

Before I branch into all of this, one thing actually changes the shape of several downstream decisions: **what's currently wired to your two machines and your Claude Code/Codex setup**. Let me ask that first since it gates a few other branches.

---

### 问题 / 场景

Q: 你说Claude Code接的是DeepSeek API——这是临时方案还是亿道的硬性要求（比如数据不能出境/必须用国产模型）？
A: 目前只是我自己临时凑的，没有硬性限制

Q: 两台电脑分别是什么角色？
A: 一台公司配（端侧测试机），一台个人电脑

Q: 你个人的Claude/Codex账号体系，目前主要在哪个层面跑？
A: 主要还是网页对话框，没怎么用agent机制

个人电脑装DeepSeek 公司电脑几乎要重装codex、Claude code,方便配置,但是我希望能把我个人电脑上一些Claude code记忆复制一份到公司电脑上。公司电脑其实就是华为笔记本之类的,我有使用权。DP5两者都要。DP6C。我意识到一件事 我拿到的公司的电脑需要完成重新配置,这给了我一个机会,我希望我的个人电脑能偏向于生活,公司电脑负责办公。给我一个新电脑装配计划

### 蒸馏内容

This confirms the key fact I needed: Claude Code can run natively on Windows or inside WSL, with the choice depending on where projects live and which features you need, and sandboxing currently works only on macOS and Linux (and therefore also WSL2), but not on native Windows — for a company laptop carrying agent permissions, that sandboxing gap actually matters. Let me quickly check Codex CLI's current Windows story too.
I have enough to give you a precise plan. Two facts from the docs change the shape of this: Claude Code runs natively on Windows or inside WSL, and you should pick based on where your projects are located and which features you need — but sandboxing only works on macOS/Linux and WSL2, not on native Windows. For a company-owned machine where you'll be running agents with real tool access, that sandboxing gap is exactly the kind of thing worth deciding deliberately rather than defaulting into.

## 公司电脑（华为笔记本）装配计划

**架构原则**：这台机器的定位是"办公执行终端"，所以装配顺序要服务一件事——**让agent能跑，但跑出问题时损失可控**。

**第一步：系统层**
1. 确认 Windows 版本（Win10 1809+/Win11 都支持），更新到最新
2. 装 WSL2 + Ubuntu（`wsl --install`），这不是可选项——原因见下面DP11
3. Windows Terminal（`winget install Microsoft.WindowsTerminal`），比默认终端好用很多
4. Git for Windows（即使主力跑WSL，Windows侧装一份方便和公司可能要求的Windows原生工具联动）

**第二步：Claude Code + Codex 双装**
- 都装在 WSL2 的 Ubuntu 里，不是Windows原生层。理由：native Windows目前不支持沙盒隔离，只有macOS/Linux/WSL2支持；Codex那边同样，原生Windows的沙盒还被官方标注为experimental，底层AppContainer机制对已有写权限的目录管不住。你在公司机器上跑的是会真实读写文件、执行命令的agent，沙盒这层防线不该跳过。
- Claude Code：在WSL内用官方原生安装命令（非npm，npm路径已被官方标为deprecated）
- Codex CLI：同样在WSL内，`curl -fsSL https://chatgpt.com/codex/install.sh | sh`
- 项目文件夹建在WSL的 `~/projects/` 下，**不要**放在 `/mnt/c/`——会有实测可感知的读写延迟，而且这是入职第一周就会影响你"觉得这工具好不好用"的判断的细节

**第三步：CLAUDE.md / 记忆迁移——这是你提的需求里最需要做减法的一步**

你要"复制一份"，但你自己也刚提出"个人电脑偏生活、公司电脑偏办公"的分离原则——这两件事如果不主动协调会互相打架。我建议拆成两类，分别处理：

| 该带走（方法论层，和"你是谁"无关） | 该留下（个人层，和公司机器气质不符） |
|---|---|
| 十段式PRD框架 + 7问检查清单 | 你的人格/沟通风格类自定义指令（如果CLAUDE.md里写了"用guiding式语气跟我说话"这种） |
| 职场信任建立框架（30/60/80%同步、可控性复盘） | 任何提到具体公司内部信息、面试准备细节的项目记忆 |
| 你写好的 subagent 定义文件（`.claude/agents/*.md`，如 prd-drafter） | 个人生活向的项目（VoiceDraw细节可以留个引用，但完整对话历史不必搬） |
| 通用的"五层Agent架构"心智模型笔记 | DeepSeek相关的个人测试配置 |

操作上：把"该带走"的内容整理成一份独立的 `~/projects/_shared/CLAUDE.md` 模板，手动复制到公司机器，而不是直接打包整个 `~/.claude/` 目录搬过去——后者省事但会把私人信息一起带进公司设备，这个风险收益不对称，不值得为了省十分钟操作去冒。

**第四步：账号与密钥隔离**
- 公司机器上的 Claude/Codex 登录用你自己的会员账号没问题（这是个人订阅，不是公司资产），但 API key/session token **不要**用云同步工具在两台机器间自动同步——手动管理，丢了能立刻知道哪台机器出问题
- 如果以后亿道真的有合规要求（DP1你说目前没有，但入职后可能会变），你现在用WSL隔离的架构反而给你留了余地：真要换国产模型，影响范围只在WSL内的配置文件，不需要重新搭整个环境

---

**一个我没法替你定的点（DP11）**：公司机器装WSL2这件事，本身需要本地管理员权限去开启Windows功能。你说"有使用权"，但没确认是不是本地管理员——这个如果不是，整套WSL方案就要换成"先问IT能不能开"，所以这是你入职前最值得提前用邮件/HR确认的一件具体小事，而不是到时候发现装不上才着急。

你现在手上的两台机器，哪一台先动手装，会让你更有掌控感地进入下一步——还是说你想先把"该带走"的CLAUDE.md内容实际整理出来，再谈装机顺序？

---

### 问题 / 场景

帮我我整理我两次1提问的要点

### 蒸馏内容

我直接把你前两轮提的所有要点按结构整理出来，方便你回看和后续引用。

## 第一轮提问的要点（最初的整体诉求）

1. **总目标**：入职亿道（端侧模型/AIPC方向，PM角色）前，重塑PM工作流，把自己变成系统里的"决策点"
2. **方法论要求**：从第一性原理拆解PM工作流，找出AI时代不需要再做的事 / AI能做得更好的事
3. **资源条件**：无限token额度、Claude Code、Codex会员等
4. **趋势观察**：企业越来越考察PM的vibe coding能力，自己有黑客松经验
5. **学习系统设想**：用定时任务或"养一只OpenClaw"去学习GitHub上优秀黑客松项目的思路和幕后故事，把别人的vibe coding/黑客松项目变成自己的提效工具
6. **驾驭工程诉求**：认为"控制一个智能体调度多个智能体"的能力很关键，想学习Claude Code、Codex背后的驾驭工程理念
7. **终极目标**：用好多种AI工具，探索出一条新的PM工作路径，实现最快的进步速度

## 第二轮提问的要点（要求逐点拆成可决策的颗粒度）

1. **反馈**：指出第一轮输入信息量大，要求不要笼统总结，而是对每个点都展开找出具体决策点（Plan模式），逐个头脑风暴解决
2. **新增的具体现状信息**：
   - 拿到两台电脑——一台公司配（端侧测试机），一台个人电脑
   - Claude Code目前接的是DeepSeek API（属于现状，待讨论是否要改）
3. **要求方式**：从基础设施现状出发，从头开始系统性解决，而不是停留在战略层面

---

这两轮加起来，目前已经在DP1-DP11里走完了基础设施和装机这两块；学习系统(DP4-DP8)、判断层亿道场景化(DP9)、整体节奏(DP10)这三组决策点你还没明确表态——要不要接着把这几组也过一遍?

---

## 来源

- 原对话：AI时代产品经理工作流重塑
- 对话时间：2026-06-27 00:06 — 2026-06-28 23:02
- 原始对话 UUID：`f539d53b-8f38-46d8-a176-d5ad114f25b6`
- 时间均已换算为北京时间（Asia/Shanghai）。
