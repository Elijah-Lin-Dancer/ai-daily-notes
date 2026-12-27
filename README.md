# AI Daily Notes · 每日 AI 小知识

每天学一个 AI 概念，从零基础按知识树往下走。这个仓库是整段学习过程的存档。

🧭 **[打开可点击知识地图（GitHub Pages）](https://elijah-lin-dancer.github.io/ai-daily-notes/)**

![AI 知识地图](knowledge-graph.svg)

> 节点 = 概念，第二行 = 学习日期；🟩 已学 · 🟨 今日新学 · ⬜ 计划中；实线 = 前置依赖，虚线 = 相关/延伸。

## 日期索引

| 日期 | 主题 | 关键词 | 链接 |
|---|---|---|---|
| 2026-12-27 | 第 01 期 · 什么是大模型（含番外） | 大模型 · 参数 · MoE · 路由 · 注意力层 | [进入](daily/2026-12-27/README.md) |

## 怎么用这个仓库

| 你想…… | 去哪 |
|---|---|
| 逐期读笔记 | 上面的日期索引，或 [`daily/`](daily/) |
| 看知识全貌 | [knowledge-graph.md](knowledge-graph.md)（Mermaid）或 [Pages 可点击地图](https://elijah-lin-dancer.github.io/ai-daily-notes/) |
| 看学到哪了 | [progress.md](progress.md) |
| 了解仓库约定 | [RULES.md](RULES.md) |

## 目录结构

```
ai-daily-notes/
├── README.md              # 本文件：简介 + 知识地图 + 日期索引
├── RULES.md               # 仓库规矩（结构 / 命名 / 知识图 / 流程）
├── progress.md            # 学习进度（已覆盖概念清单）
├── knowledge-graph.md     # 知识架构图 · Mermaid 源
├── knowledge-graph.svg    # 知识架构图 · SVG（本页封面图）
├── docs/index.html        # GitHub Pages：可点击的知识地图
└── daily/
    └── 2026-12-27/
        ├── README.md
        ├── 01-什么是大模型.md
        ├── 02-番外-参数与MoE与注意力.md
        └── 03-问答记录-参数与MoE.md
```

---

每天 10:00（Asia/Shanghai）更新一期 · 内容以官方文档 / 论文为准
