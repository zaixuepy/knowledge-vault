---
title: Content Dashboard
type: dashboard
created: 2026-06-30
tags: [dashboard, chubbyskills]
---

# Content Dashboard

## Quick Links

- [[../20_Processed/PM面试专区/README|PM 面试学习专区]]
- [[../20_Processed/Claude聊天知识蒸馏/00-知识库索引|Claude 聊天知识蒸馏（70 篇）]]
- [[../20_Processed/Skill库/分析类/GitHub项目技术尽调|GitHub 项目技术尽调]]
- [[../20_Processed/Skill库/分析类/AI原型验证|AI 原型验证]]
- [[../00_Inbox/日报/GitHub技术雷达_2026-07-14|今日 GitHub 技术雷达]]

## Recent Captures

```dataview
TABLE platform, created, content_type, source
FROM "00_Inbox" OR "10_Sources"
SORT created DESC
LIMIT 20
```

## By Platform

```dataview
TABLE rows.file.link AS Notes
FROM "00_Inbox" OR "10_Sources" OR "20_Processed"
GROUP BY platform
SORT length(rows) DESC
```

## Needs Processing

```dataview
TABLE platform, created, source
FROM "00_Inbox"
WHERE !summary
SORT created DESC
```
