# Vibe-Research

基于 multi-agent 的文献综述自动化生成系统。

## 系统功能

给定研究方向，自动完成：
1. 搜索文献（arXiv、Google Scholar、GitHub）
2. 阅读论文并提取关键信息
3. 生成完整的文献综述

## 快速开始

```bash
@research-orchestrator
```

输入你的研究主题，例如：
- "Transformer attention mechanism"
- "Graph neural networks"
- "Large language models"

## Agents

| Agent | 职责 |
|--------|--------|
| research-orchestrator | 与用户沟通、多次搜索文献、阅读论文、生成综述 |
| literature-searcher | 使用 arXiv MCP、web search 等工具搜索论文 |

## 工作流程

```
用户输入需求 → Research-Orchestrator 理解需求 
    ↓
多次调用 Literature-Searcher 搜索文献 → 收集足够论文
    ↓
Research-Orchestrator 阅读论文并分析
    ↓
生成文献综述 → 输出 review.md
```

## 目录结构

```
vibe-research/
├── .opencode/agents/           # Agent 配置
│   ├── research-orchestrator.md
│   └── literature-searcher.md
├── literature/                 # 输出目录
│   ├── collected_papers.json   # 收集的论文
│   └── review.md            # 生成的综述
└── metadata/                 # 状态跟踪
    └── state.json
```

## 特性

✅ ArXiv MCP 搜索（类别过滤、时间范围）
✅ 迭代搜索（自动补充缺失的论文）
✅ 自动去重（标题相似度检测）
✅ 多语言综述（中文/英文）

## 限制

- 仅支持 arXiv 和网络搜索
- 基于摘要分析（不读取全文）
- 简化验证流程

## 配置

编辑 `opencode.json` 调整：
- 模型选择
- MCP 服务器
- 默认 agent
