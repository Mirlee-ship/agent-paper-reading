# 001 - Dive into Claude Code

## 论文信息

- **标题**：Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems
- **主题**：Coding Agent、Agent Harness、Permission、Context Management、Extensibility、Subagent、Session Persistence
- **类型**：系统架构分析 / Design Space 分析
- **论文链接**：https://arxiv.org/abs/2604.14228

## 为什么读这篇？

这篇论文适合作为 Agent Systems 学习的第一篇核心论文，因为它不是只讨论某个单点算法，而是从生产级 Coding Agent 的角度拆解：

- Agent Loop（智能体循环）为什么很简单；
- 为什么真正复杂的是 Loop 周围的 Harness；
- Permission System（权限系统）如何控制风险；
- Context（上下文）为什么是稀缺资源；
- Skills、MCP、Plugins、Hooks 如何构成扩展能力；
- Subagent（子智能体）如何被隔离与委派；
- Session Persistence（会话持久化）与 Recovery（恢复）如何支撑长任务。

## 当前进度

- [x] Section 1 - Introduction（引言）
- [x] Section 2 - Design Philosophies, Design Principles and Architectural Motivations（设计哲学、设计原则与架构动机）
- [ ] Section 3 - Architecture Overview（架构总览）
- [ ] Section 4 - Agentic Query Loop（智能体查询循环）
- [ ] Section 5 - Tool Authorization（工具授权）
- [ ] Section 6 - Extensibility（扩展性）
- [ ] Section 7 - Context Construction and Memory（上下文构建与记忆）
- [ ] Section 8 - Subagent Delegation（子智能体委派）
- [ ] Section 9 - Session Persistence and Recovery（会话持久化与恢复）
- [ ] Section 10 - Cross-System Comparison（跨系统比较）
- [ ] Section 11 - Related Work（相关工作）
- [ ] Section 12 - Discussion（讨论）
- [ ] Section 13 - Future Directions（未来方向）
- [ ] Section 14 - Conclusion（结论）

## 每日笔记

- [Day 01 - Section 1–2](./day-01.md)

## 当前核心认识

> **Agent Loop 很简单，生产级 Agent 的真正复杂性主要来自 Loop 周围的 Harness。**

> **Model 决定怎么想；Harness 决定怎样可靠地行动；Environment 决定 Agent 能看到什么、能做什么，以及世界如何反馈。**

> **Deny Action ≠ Terminate Agent。一次工具调用被拒绝，并不意味着整个 Agent 必须终止；拒绝本身也可以成为 Observation（观察结果），推动模型重新决策。**

## 阅读方式

每天目标约 3 个 Section，但不机械追求数量。重章节允许降低速度，核心标准是：

- 能否自己解释关键概念；
- 能否理解设计背后的 Trade-off（权衡）；
- 能否提出问题；
- 能否和已有项目经验建立联系；
- 能否形成自己的技术判断。
