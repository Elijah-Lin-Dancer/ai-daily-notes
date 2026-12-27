# 知识架构图（Mermaid 源）

> **图例**：🟨 今日新学 · 🟩 已学 · ⬜ 计划中（虚线框）；`-->` 实线 = 前置依赖，`-.->` 虚线 = 相关 / 延伸。
> 节点 = 概念，第二行是学习日期。节点 ID 一经定义永不修改。

```mermaid
flowchart TD
    classDef today fill:#fef3c7,stroke:#f59e0b,color:#78350f,stroke-width:1.5px
    classDef learned fill:#d1fae5,stroke:#10b981,color:#065f46,stroke-width:1.5px
    classDef planned fill:#f9fafb,stroke:#9ca3af,color:#6b7280,stroke-dasharray:5 5

    n_llm["什么是大模型<br/>2026-12-27"]:::today
    n_param["参数 / 权重 / 偏置<br/>2026-12-27"]:::today
    n_attn["注意力层 Attention<br/>2026-12-27"]:::today
    n_moe["MoE 混合专家<br/>2026-12-27"]:::today
    n_router["路由 Router<br/>2026-12-27"]:::today
    n_token["Token<br/>2026-12-28"]:::planned

    n_llm --> n_param
    n_llm --> n_attn
    n_llm --> n_token
    n_param --> n_moe
    n_moe --> n_router
    n_attn -.-> n_moe
```

## 节点 → 笔记对照

| 节点 | 概念 | 日期 | 笔记 |
|---|---|---|---|
| `n_llm` | 什么是大模型 | 2026-12-27 | [01-什么是大模型](每日知识入口/2026-12/2026-12-27/01-什么是大模型.md) |
| `n_param` | 参数 / 权重 / 偏置 | 2026-12-27 | [02 番外](每日知识入口/2026-12/2026-12-27/02-番外-参数与MoE与注意力.md) · [参数账单](每日知识入口/2026-12/2026-12-27/02-番外-参数与MoE与注意力.md) |
| `n_attn` | 注意力层 Attention | 2026-12-27 | [02 番外](每日知识入口/2026-12/2026-12-27/02-番外-参数与MoE与注意力.md) |
| `n_moe` | MoE 混合专家 | 2026-12-27 | [02 番外](每日知识入口/2026-12/2026-12-27/02-番外-参数与MoE与注意力.md) |
| `n_router` | 路由 Router | 2026-12-27 | [02 番外](每日知识入口/2026-12/2026-12-27/02-番外-参数与MoE与注意力.md) |
| `n_token` | Token（计划中） | 2026-12-28 | 待学 |

## 怎么更新

- 每天只**新增节点和边**，不删旧节点。
- 头一天标 `:::today` 的节点，第二天改成 `:::learned`；新课标 `:::today`。
- 「计划中」只提前画下一篇的 1 个节点。
- 改完这里，同步 `knowledge-graph.svg` 与 `docs/index.html`（三处一致）。
