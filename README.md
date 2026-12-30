# AI Daily Notes · 每日 AI 小知识

每天学一个 AI 概念，从零基础按知识树往下走。这个仓库是整段学习过程的存档。

🧭 **[打开可点击知识地图（GitHub Pages）](https://elijah-lin-dancer.github.io/ai-daily-notes/)**

![AI 知识地图](knowledge-graph.svg)

> 节点 = 概念，第二行 = 学习日期；🟩 已学 · 🟨 今日新学 · ⬜ 计划中；实线 = 前置依赖，虚线 = 相关/延伸。

## 日期索引

| 日期 | 主题 | 关键词 | 链接 |
|---|---|---|---|
| 2026-12-30 | 第 02 期 · Token（含 BPE / 词表） | token · 词表 · 子词 · BPE · byte-level BPE | [进入](每日知识入口/2026-12/2026-12-30/README.md) |
| 2026-12-27 | 第 01 期 · 什么是大模型（含参数 / MoE / 注意力） | 大模型 · 参数 · MoE · 路由 · 注意力层 | [进入](每日知识入口/2026-12/2026-12-27/README.md) |

## 怎么用这个仓库

| 你想…… | 去哪 |
|---|---|
| 逐期读笔记 | 上面的日期索引，或 [每日知识入口](每日知识入口/README.md) |
| 看知识全貌 | [knowledge-graph.md](knowledge-graph.md)（Mermaid）或 [Pages 可点击地图](https://elijah-lin-dancer.github.io/ai-daily-notes/) |
| 看学到哪了 | [progress.md](progress.md) |
| 看打卡记录 | [checkin.md](checkin.md) |
| 了解仓库约定 | [RULES.md](RULES.md) |

## 目录结构

```
ai-daily-notes/
├── README.md              # 本文件：仓库简介 + 知识地图 + 全部日期索引表
├── RULES.md               # 仓库规矩：目录结构、文件命名、笔记格式、知识图规则、每日流程
├── progress.md            # 学习进度：已覆盖的概念清单 + 下一篇计划（避免重复讲）
├── checkin.md             # 学习打卡表：从建仓第一天起按天记（依据 commit + 当天目录）
├── checkin/               # 打卡月历图：一月一张、一月一风格（checkin.md 引用）
│   ├── 2026-12.svg        # 2026-12 · 冬夜初雪
│   └── 2027-01.svg        # 2027-01 · 新年晨光（预建）
├── knowledge-graph.md     # 知识架构图 · Mermaid 源码：节点 = 概念，GitHub 上直接渲染
├── knowledge-graph.svg    # 知识架构图 · SVG 版：本页封面图，节点可点击（Pages / 本地）
├── docs/index.html        # GitHub Pages 入口：可点击的知识地图页面
└── 每日知识入口/
    ├── README.md          # 入口页：最新一期 + 按月索引
    └── 2026-12/
        ├── 2026-12-27/
        │   ├── README.md
        │   ├── 01-什么是大模型.md
        │   └── 02-问答记录-参数与MoE.md
        └── 2026-12-30/
            ├── README.md
            ├── 00-草稿-对话原文.md
            ├── 01-什么是Token.md
            └── 02-问答记录-Token.md
```

---

按需更新（手动触发：说要「扫一遍仓库」时继续下一期）· 内容以官方文档 / 论文为准
