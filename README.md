# Agent Learning Skill

一个用于辅助学习 AI Agent 的 Codex skill，基于 Datawhale [Agent-Learning-Hub](https://github.com/datawhalechina/Agent-Learning-Hub) 的最新路线，为用户生成学习计划、章节导读、练习任务和复盘问题。

## 功能

- 基于 Datawhale Agent-Learning-Hub 最新 README 制定 Agent 学习路线。
- 用中文解释 Agent 概念、框架、工具调用、RAG、多智能体、评测和安全等主题。
- 将学习路线拆成可执行的小任务。
- 按“概览、核心概念、具体例子、动手任务、复盘总结”的结构辅导学习。
- 在快速变化的 Agent 主题中补充近期技术趋势，并区分基础知识和新近方向。

## 目录结构

```text
skills/
  agent-learning/
    SKILL.md
    agents/
      openai.yaml
    references/
      learning-workflow.md
```

## 安装

将 `skills/agent-learning` 目录复制到你的 Codex skills 目录中，例如：

```powershell
Copy-Item -Recurse .\skills\agent-learning $env:USERPROFILE\.codex\skills\
```

重启 Codex 后，即可在对话中使用：

```text
使用 agent-learning skill，帮我制定一个 7 天 Agent 入门学习计划。
```

## 使用建议

这个 skill 不会把 Datawhale Agent-Learning-Hub 的路线固定写死，而是在需要路线、阶段划分、资源推荐或项目清单时优先读取 GitHub 上的最新 README。

推荐用于：

- Agent 入门学习计划
- 某个 Agent 阶段的章节导读
- Agent 概念解释
- 动手练习设计
- 学习复盘问题
- Agent 新技术方向补充

## 编码

文件建议使用 UTF-8 保存。如果在 Windows PowerShell 中看到中文乱码，可以用：

```powershell
Get-Content .\skills\agent-learning\SKILL.md -Encoding UTF8
```

## License

MIT
