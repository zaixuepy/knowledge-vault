# 知识库 Vault（knowledge-vault）

> 一个「会自己长大」的个人知识库 —— 采集、加工、蒸馏、复盘全自动化，把碎片信息沉淀成可复用的知识资产。

---

## 为什么做这件事

信息有几个通病：**看了就忘、存了就沉、用的时候想不起来**。传统的「手动记笔记」解决不了——收藏夹越来越满，真正被吸收的越来越少。

我的解法：**让知识库自己「长」**。人只做两件事——把链接丢进来、定期消化产出；采集、加工、蒸馏、复盘全交给自动化流水线。

## 核心设计：四层流转

```
采集          加工            蒸馏            复盘
链接/视频  →  摘要+标签   →   方法论提炼  →  周报/Dashboard
00_Inbox      10_Sources      20_Processed    30_Dashboards
```

每一层只做一件事，产物逐层浓缩：**从「信息」到「知识」再到「可复用的方法论」**。

## 沉淀现状

| 内容 | 数量 |
|------|:----:|
| Claude 对话知识蒸馏 | 71 篇 |
| 每日资讯日报 | 33 篇 |
| 采集归档（抖音 / 小红书） | 7 条 |
| 周报复盘 | 3 篇 |
| PM 面试专区 + Skill 库 | 12 个专题 |

## 目录结构

```
00_Inbox/       → 新采集的原始资料（AI 定期加工）
  日报/         →  每日资讯日报
10_Sources/     → 加工后的原始素材（按平台分类，不可变）
20_Processed/   → AI 提炼的概念、方法论、Skill 模板
  Skill库/      →  可复用的方法模板
  PM面试专区/   →  AI 产品经理面试框架、案例和题库
  Claude聊天知识蒸馏/ →  历史 Claude 对话提炼的 70+ 篇主题知识
30_Dashboards/  → 周报、仪表盘、可视化
40_Assets/      → 图片、音频等附件
Templates/      → 笔记模板
```

## 自动化流程

1. **采集**：抖音 / B站 / 小红书 / 网页 → `00_Inbox/`（统一入口 pipeline）
2. **加工**：`content-enrich` AI 摘要 + 标签 + 要点
3. **归档**：`auto_distill.py` → `10_Sources/{platform}/`
4. **复盘**：`weekly_review.py` 每周生成周报

工程保障：LLM 双保险（Kimi 优先、失败自动回退 DeepSeek）、存储自净（定期清理采集残留与过期日志）、cron 定时调度。

## 快速开始

```bash
# 采集：把抖音/小红书/B站链接发给 Claude Code，自动转录 + 入 Inbox

# 手动运行每日蒸馏
python ~/.claude/projects/chubbyskills/tools/auto_distill.py

# 手动运行每周复盘
python ~/.claude/projects/chubbyskills/tools/weekly_review.py

# 生成资讯日报
python ~/.claude/projects/chubbyskills/daily-digest/scripts/fetch_news.py
```
