# 知识库 Vault

Claude Code + Obsidian 自生长知识库。

## 目录结构

```
00_Inbox/       → 新采集的原始资料（AI 定期加工）
  日报/         →  每日资讯日报
10_Sources/     → 加工后的原始素材（按平台分类，不可变）
20_Processed/   → AI 提炼的概念、方法论、Skill 模板
  Skill库/      →  可复用的方法模板
  PM面试专区/   →  AI 产品经理面试框架、案例和题库
  Claude聊天知识蒸馏/ →  历史 Claude 对话提炼的 70 篇主题知识
30_Dashboards/  → 周报、仪表盘、可视化
40_Assets/      → 图片、音频等附件
Templates/      → 笔记模板
```

## 自动化流程

1. **采集**: 抖音/B站/小红书/网页 → `00_Inbox/`
2. **加工**: `content-enrich` AI 摘要+标签
3. **归档**: `auto_distill.py` → `10_Sources/{platform}/`
4. **复盘**: `weekly_review.py` 每周生成周报

## 快速开始

知识入口：[[20_Processed/Claude聊天知识蒸馏/00-知识库索引|Claude 聊天知识蒸馏索引]]

```bash
# 采集抖音视频
# 发抖音链接给 Claude Code → 自动转录 + 入 Inbox

# 手动运行每日蒸馏
python ~/.claude/projects/chubbyskills/tools/auto_distill.py

# 手动运行每周复盘
python ~/.claude/projects/chubbyskills/tools/weekly_review.py

# 生成资讯日报
python ~/.claude/projects/chubbyskills/daily-digest/scripts/fetch_news.py
```
