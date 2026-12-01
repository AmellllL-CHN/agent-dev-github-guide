# Agent 开发必看：8 个开源项目的深读笔记

> 不是"收藏就完事"的清单。每个项目都按三个面拆了一遍：
> **README 讲它解决什么痛点、核心链路怎么走** → **Releases 看迭代重心和方案在往哪偏** → **Issues/Discussions 挖线上真实 bug 和用户没说出口的需求**。
>
> 数据快照：2026-12-01（星数/Issue 数为当日 GitHub API 实测值，会一直变，看趋势别看绝对值）。

## 速览

| # | 项目 | 星数 | 一句话定位 | 学习重点 | 笔记 |
|---|---|---|---|---|---|
| 1 | [langgenius/dify](https://github.com/langgenius/dify) | ★162,217 | 可视化拼装 Agentic 工作流 + RAG 的 LLMOps 平台 | 能力如何被"拼装"成可上线的应用：工作流编排、知识库、多模型接入 | [docs/01-dify.md](docs/01-dify.md) |
| 2 | [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | ★30,969 | 轻量多 Agent 框架（handoff / guardrail / tracing） | 标准 Agent 结构的"最小正确实现"，避免堆功能 | [docs/02-openai-agents-sdk.md](docs/02-openai-agents-sdk.md) |
| 3 | [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki) + [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) | ★22,017 / ★2,842 | 让 LLM 增量维护一个持久 wiki（Karpathy "LLM wiki" 概念的工程实现） | 知识产品的底层形态：从"每次检索"到"持续编译" | [docs/03-llm-wiki.md](docs/03-llm-wiki.md) |
| 4 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | ★212,704 | Fair-code 工作流自动化 + 原生 AI 节点 | Agent 怎么"把事情做完"而不只是回答 | [docs/04-n8n.md](docs/04-n8n.md) |
| 5 | [open-webui/open-webui](https://github.com/open-webui/open-webui) | ★159,949 | 自托管的统一 AI 聊天前端 | 对话层交互与上下文管理的完整产品面 | [docs/05-open-webui.md](docs/05-open-webui.md) |
| 6 | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ★94,989 | 深度文档解析 + 可溯源检索的 RAG 引擎 | 幻觉是怎么被工程手段压下去的 | [docs/06-ragflow.md](docs/06-ragflow.md) |
| 7 | [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | ★94,674 | 能跑在沙箱里的代码 Agent 平台 | 复杂任务 Agent 的容错、权限与安全边界 | [docs/07-openhands.md](docs/07-openhands.md) |
| 8 | [mem0ai/mem0](https://github.com/mem0ai/mem0) | ★69,840 | Agent 的长期记忆层 | 记忆的写入策略、冲突消解与上下文裁剪 | [docs/08-mem0.md](docs/08-mem0.md) |

> 关于第 3 项：Karpathy 没有官方 `llm-wiki` 仓库（`karpathy/llm-wiki` 返回 404）。这里取的是该概念的两个真实实现：桌面应用 `nashsu/llm_wiki`，以及 Agent Skills 形态的 `Astro-Han/karpathy-llm-wiki`。

## 推荐学习顺序（和清单顺序不同）

```
Dify → Open WebUI → n8n → RAGFlow → Mem0 → OpenAI Agents SDK → OpenHands → llm-wiki
```

这个顺序的逻辑：**先看产品形态（能用的东西长什么样）→ 再看工程细节（检索/记忆）→ 再看抽象（框架）→ 最后看复杂系统（代码 Agent）→ 收束到知识沉淀（wiki）**。反过来先读框架容易只记住 API，不知道为什么要这么设计。

## 每个项目怎么读（三步法）

1. **README**：只看两件事 —— 它替用户省掉了什么麻烦（痛点），以及从输入到输出的最短链路（核心链路）。跳过 badge、Star History、赞助商。
2. **Releases**：按时间倒序看最近 8–10 个版本，找**反复出现的词**（比如 dify 最近的 "tracing"、mem0 的 "profile"、open-webui 的 "agents"）。反复出现 = 团队当前的重心；突然消失的能力 = 方案在收缩。
3. **Issues / Discussions**：按评论数倒序拿"最吵的问题"，按时间倒序拿"最新冒出来的问题"。前者是长期设计债，后者是当前版本的回归 bug。Discussions 里的 `Ideas` / `Q&A` 分类，往往就是下一代功能的候选池。

详见 [docs/00-reading-method.md](docs/00-reading-method.md)。

## 目录

```
docs/
  00-reading-method.md      读开源项目的通用方法（三面 + 提问清单）
  01-dify.md                工作流编排 / RAG / 多模型
  02-openai-agents-sdk.md   多 Agent 抽象：handoff、guardrail、session、tracing
  03-llm-wiki.md            知识库"持续编译"路线 vs RAG
  04-n8n.md                 自动化链路 + AI 节点
  05-open-webui.md          对话层产品化
  06-ragflow.md             文档解析与可溯源检索
  07-openhands.md           代码 Agent 的沙箱与审批
  08-mem0.md                记忆层：抽取、去重、冲突、裁剪
```

## 一句话结论

这 8 个项目拼起来其实是一条完整链路：
**交互层（Open WebUI）→ 编排层（Dify / n8n）→ 检索层（RAGFlow）→ 记忆层（Mem0）→ 知识层（llm_wiki）→ 执行层（OpenHands）→ 抽象层（OpenAI Agents SDK）**。
想清楚自己缺哪一层，再去读对应项目，比按星级刷一遍有效得多。
