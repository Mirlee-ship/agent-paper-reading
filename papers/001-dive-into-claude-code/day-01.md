# Day 01 - Dive into Claude Code

## 今日阅读范围

- Section 1 - Introduction（引言）
- Section 2 - Design Philosophies, Design Principles and Architectural Motivations（设计哲学、设计原则与架构动机）

> 当前整体进度：约 18%。

---

# 1. 论文在研究什么？

这篇论文不是 Anthropic 官方发布的 Claude Code 架构说明，而是一篇基于公开源码、官方文档与系统行为进行分析的技术报告。

它真正关心的不是：

> Claude Code 有哪些功能？

而是：

> 一个现代生产级 Agent System（智能体系统）到底由哪些部分组成？这些部分为什么这样设计？不同 Agent 产品面对同一个问题时，为什么会做出不同选择？

因此，论文核心是在讨论 **Design Space（设计空间）**。

Design Space 可以理解为：

> 面对权限、上下文、记忆、恢复、子智能体、扩展机制等问题时，系统可以有哪些不同架构选择。

例如：

```text
Context 满了怎么办？
A. 直接截断旧消息
B. 总结旧消息
C. 分层压缩
D. 外部 Memory
```

Claude Code 只是这个设计空间中的一个具体答案，而不是唯一标准答案。

---

# 2. Agent Loop（智能体循环）为什么很简单？

最小 Agent Loop 可以抽象成：

```text
LLM
 ↓
产生 Tool Call（工具调用）
 ↓
执行工具
 ↓
获得 Observation（观察结果）
 ↓
把结果加入 Context（上下文）
 ↓
再次调用 LLM
```

伪代码：

```python
while True:
    response = call_llm(messages, tools)

    if response.has_tool_call:
        result = execute_tool(response.tool_call)
        messages.append(result)
    else:
        return response.text
```

核心结构就是：

```text
LLM → Tool → Observation → LLM
```

但真正的生产级 Agent 不能只有这个循环。

还需要处理：

- Permission System（权限系统）
- Context Management（上下文管理）
- Session Persistence（会话持久化）
- Recovery（恢复）
- Tool Registry（工具注册）
- Sandbox（沙箱）
- Subagent Delegation（子智能体委派）
- MCP / Skills / Plugins / Hooks

因此我目前最重要的一个认识是：

> **让 Agent 循环起来不难，难的是让它安全、稳定、长期、可恢复、可扩展地运行。**

---

# 3. Model、Harness、Environment 的区别

可以粗略理解为：

```text
Agent System
=
Model
+
Harness
+
Environment
```

## 3.1 Model（模型）

负责：

> 我现在应该做什么？

例如：

- 判断下一步动作；
- 选择工具；
- 根据结果调整策略；
- 生成最终回答。

## 3.2 Harness（运行时承载系统）

负责：

- 模型能看到什么；
- 模型可以调用什么工具；
- 工具如何路由；
- 权限怎么判断；
- Context 满了怎么办；
- 状态怎么保存；
- 失败怎么恢复。

因此 Harness 可以理解为：

> **围绕模型建立的运行时系统，负责给模型提供上下文、工具、状态、安全边界与可靠执行能力。**

## 3.3 Environment（环境）

Environment 决定：

> Agent 能看到什么、能做什么、动作会得到什么结果，以及任务本身有多难。

例如，同样是命令失败：

### Environment A 返回

```text
Command failed.
```

只告诉 Agent：

> 命令失败了。

### Environment B 返回

```text
Command failed.
Exit code: 1
stderr:
TypeError: Cannot read properties of undefined
at auth.ts:42
Related test:
auth.test.ts > should reject expired token
```

中文意思：

- 命令执行失败；
- 退出码为 1；
- 类型错误：访问了 undefined 对象的属性；
- 错误位置在 `auth.ts` 第 42 行；
- 相关失败测试是：应当拒绝过期 token。

显然 B 更有利于 Agent 下一步决策。

所以：

```text
Model
决定“怎么想”

Harness
决定“怎样可靠地让它思考和行动”

Environment
决定“它生活在怎样的世界里，这个世界如何回应它”
```

这是今天非常重要的认识。

---

# 4. Tool 与 Environment 的区别

容易混淆：

```text
Tool（工具）
=
Harness 暴露给模型的行动接口

Environment（环境）
=
这些动作真正作用的世界
```

例如同一个工具调用：

```text
bash("npm test")
```

可以运行在：

- 本机；
- Docker；
- Sandbox；
- Cloud VM；
- Remote Server。

所以：

> **Tool 是门，Environment 是门后面的世界。**

---

# 5. Agent 的七个高层组件

论文把 Claude Code 拆成七个高层组件：

```text
User（用户）
Interfaces（接口层）
Agent Loop（智能体循环）
Permission System（权限系统）
Tools（工具）
State & Persistence（状态与持久化）
Execution Environment（执行环境）
```

一个重要理解是：

> Agent Loop 不等于整个 Agent System。

生产级 Agent 的复杂性主要存在于 Loop 周围。

---

# 6. Turn、Iteration、Model Call、Tool Call 的区别

```text
Turn（交互轮次）
用户的一轮完整交互

Iteration（循环迭代）
Agent Loop 的一次循环

Model Call（模型调用）
调用一次 LLM

Tool Call（工具调用）
执行一次外部动作
```

一个 Turn 中可能有：

```text
N 次 Iteration
N 次 Model Call
M 次 Tool Call
```

因此：

```text
Turn ≠ Iteration ≠ Model Call ≠ Tool Call
```

这个区别未来会影响：

- Agent Evaluation（智能体评测）
- 成本统计
- Long-Horizon Agent（长时程智能体）
- Tool-use efficiency（工具使用效率）

---

# 7. 核心设计哲学：Minimal Scaffolding, Maximal Operational Harness

中文：

> **最小决策脚手架，最大化运行时 Harness。**

这里要区分：

## Scaffolding（决策脚手架）

更关注：

> 应该怎样组织模型的决策过程？

例如：

- Planner
- Critic
- Reflection Workflow
- State Graph

## Harness（运行时承载系统）

更关注：

> 怎样给模型提供一个可靠、安全、可操作的运行环境？

例如：

- Tool Registry
- Permission Gate
- Context Compaction
- Session Persistence
- Recovery
- Sandbox

Claude Code 的设计倾向是：

```text
强 Model
+
简单 Loop
+
强 Harness
```

而不是把所有复杂性放在固定 Planner / Critic / Graph 上。

但这不是绝对正确答案。真正需要问的是：

> 什么任务适合强 Harness？什么任务需要更强 Workflow 或 Scaffolding？

---

# 8. 五类核心价值观

论文总结出五类核心价值：

| 英文 | 中文 |
|---|---|
| Human Decision Authority | 人类最终决策权 |
| Safety, Security, and Privacy | 操作安全、信息安全与隐私 |
| Reliable Execution | 可靠执行 |
| Capability Amplification | 能力放大 |
| Contextual Adaptability | 情境适应性 |

## 8.1 Human Decision Authority（人类最终决策权）

核心：

> Agent 可以自主行动，但关键决策的最终控制权应该掌握在人类手中。

但这不等于所有操作都让用户审批。

大量权限弹窗会造成：

> Approval Fatigue（审批疲劳）

用户最终可能机械点击 Allow。

因此更合理的是：

```text
低风险行为自主执行
高风险行为升级给人
未知行为不静默允许
```

## 8.2 Safety, Security, and Privacy

可以简单记成：

```text
Safety = 防误伤
Security = 防攻击
Privacy = 防泄露
```

## 8.3 Reliable Execution（可靠执行）

核心不是：

> 偶尔成功一次。

而是：

> 能长期、稳定、连贯地完成任务，并在中断、错误、Context 压力下恢复。

## 8.4 Capability Amplification（能力放大）

模型参数没变，但加入：

- Tools
- MCP
- Skills
- Subagents
- Plugins
- Hooks

以后，整个系统能完成原本模型做不到的任务。

## 8.5 Contextual Adaptability（情境适应性）

不仅是 Context Window。

更广义上表示 Agent 能不能适应：

- 当前项目；
- 当前用户；
- 当前环境；
- 当前工具；
- 当前历史状态。

---

# 9. 十三条设计原则

| 英文 | 中文 |
|---|---|
| Deny-first with human escalation | 拒绝优先，并在必要时升级给人类 |
| Graduated trust spectrum | 分级信任光谱 |
| Defense in depth with layered mechanisms | 多层机制的纵深防御 |
| Externalized programmable policy | 外置可编程策略 |
| Context as scarce resource with progressive management | 将上下文视为稀缺资源并进行渐进式治理 |
| Append-only durable state | 只追加的持久状态 |
| Minimal scaffolding, maximal operational harness | 最小决策脚手架，最大化运行时 Harness |
| Values over rules | 价值判断优先于死板规则 |
| Composable multi-mechanism extensibility | 可组合的多机制扩展能力 |
| Reversibility-weighted risk assessment | 基于可逆性的风险评估 |
| Transparent file-based configuration and memory | 透明的文件式配置与记忆 |
| Isolated subagent boundaries | 隔离式子智能体边界 |
| Graceful recovery and resilience | 优雅恢复与韧性 |

---

# 10. Deny-first with human escalation（拒绝优先，并在必要时升级给人类）

核心：

> 未知 ≠ 自动允许。

可以理解为：

```text
已知安全 → Allow
需要确认 → Ask
已知危险 → Deny
无法识别 → 升级给人类
```

冲突时更严格的规则优先。

例如：

```text
规则 A：允许 Bash
规则 B：禁止 rm -rf
Agent 请求：rm -rf project/
```

最终应当 Deny。

---

# 11. Graduated trust spectrum（分级信任光谱）

信任不应该只有：

```text
完全信任
vs
完全不信任
```

更合理的是连续谱：

```text
完全手动
→ 低风险自动
→ 中风险确认
→ 更高自主权
→ 特定范围全自动
```

随着用户对 Agent 的了解和信任增加，权限可以逐渐调整。

---

# 12. Defense in depth（纵深防御）

不要把安全性赌在一道防线上。

例如：

```text
Permission Rules
↓
PreToolUse Hooks
↓
ML Classifier
↓
Sandbox
```

如果第一层漏掉，下一层还可能拦截。

一句话记忆：

> **Safety 不应该只是一面墙，而应该是一座城堡。**

---

# 13. Externalized programmable policy（外置可编程策略）

不要把所有权限和安全策略硬编码在 Agent 核心代码中。

不同用户和项目可能有不同规则：

- 某项目不允许访问网络；
- 某项目禁止修改 migration；
- 某组织允许内部 API；
- 某用户只允许在指定目录操作。

因此策略应当可以通过：

- 配置文件；
- Hooks；
- Policy Rules；
- 项目级配置；
- 用户级配置；

进行外置管理。

---

# 14. Context as scarce resource with progressive management

中文：

> **将上下文视为稀缺资源，并进行渐进式治理。**

Context 不是无限垃圾桶。

大量无关信息会造成：

- 成本增加；
- 延迟增加；
- 重要信息被淹没；
- 注意力分散。

因此应该：

```text
先用便宜、局部的处理方法
↓
还不够再进入更强压缩
↓
最后才进行大规模语义压缩
```

论文后续会进一步介绍多层 Progressive Compaction（渐进式压缩）机制。

---

# 15. Append-only durable state（只追加的持久状态）

三种状态保存思路：

## Mutable State（可变状态）

```text
A → 直接改成 B
```

旧状态可能被覆盖。

## Checkpoint Snapshot（检查点快照）

```text
Checkpoint 1：完整状态 A
Checkpoint 2：完整状态 B
Checkpoint 3：完整状态 C
```

## Append-only Log（只追加日志）

```text
事件 1：用户发送任务
事件 2：模型请求工具
事件 3：工具执行完成
事件 4：模型修改代码
事件 5：测试失败
```

特点：

> 只追加，不覆盖旧历史。

好处：

- 可审计；
- 可恢复；
- 可重建历史；
- 可追踪 Agent 当时做了什么。

---

# 16. Values over rules（价值判断优先于死板规则）

并不是不要规则，而是：

```text
模型负责上下文判断
+
Harness 提供不可逾越的确定性 Guardrails（安全护栏）
```

例如：

模型可以判断删除临时文件是否合理；

但无论模型怎么想，Harness 都可以规定：

```text
禁止访问 ~/.ssh/private_key
```

这就是上下文判断与硬边界结合。

---

# 17. Reversibility-weighted risk assessment（基于可逆性的风险评估）

风险控制不应该对所有 Action 一视同仁。

例如：

```text
读取 README.md
```

几乎无破坏性。

而：

```text
rm -rf /
```

高度不可逆。

所以：

```text
风险越低
可逆性越高
→ 更少审批

风险越高
不可逆性越强
→ 更严格控制
```

---

# 18. Isolated subagent boundaries（隔离式子智能体边界）

Subagent（子智能体）不一定应该继承主 Agent 的全部 Context 和全部权限。

否则可能造成：

- Context 污染；
- Token 成本增加；
- 敏感信息暴露；
- 子任务边界不清。

更合理的方式可能是：

```text
Subagent
只获得必要 Context
只获得必要权限
拥有独立 Context
最后返回摘要结果
```

---

# 19. Graceful recovery and resilience（优雅恢复与韧性）

不要：

```text
一个工具失败
→ 整个 Agent 退出
```

更合理的是：

```text
失败
→ 返回 Observation
→ 重试或换策略
→ 实在无法恢复再找人
```

可以简单记成：

```text
Fail Hard
一出错就退出

vs

Graceful Recovery
能恢复就恢复
实在不能再升级给人类
```

---

# 20. 我的关键问题与答案

## Q1：Environment（环境）是怎么影响 Agent 的？

答案：

Environment 决定四件事：

1. Agent 能观察到什么；
2. Agent 能执行什么动作；
3. 同一个动作会返回什么结果；
4. 任务本身到底有多难。

因此 Environment 不是背景板，而是 Agent Loop 的一部分：

```text
Model
↓
Action
↓
Environment
↓
Observation
↓
Model 下一步决策
```

我目前最认可的一句话是：

> **Environment 决定 Agent 能看到什么、能做什么，以及世界如何回应它。**

---

## Q2：为什么 Permission Denial（权限拒绝）后 Agent 还能继续？

关键区别：

> **Deny Action ≠ Terminate Agent**

中文：

> **拒绝某一步动作，不等于终止整个智能体。**

例如：

```text
Agent：我要删除 production.sql
↓
Permission System：Deny
↓
返回 Deny Feedback
↓
模型看到“这个操作不允许”
↓
重新选择其他策略
```

因此：

```text
Success
Failure
Denial
```

都可以成为 Observation（观察结果）。

什么时候真的终止？

- 用户主动停止；
- 达到最大执行步数；
- 无法恢复的系统错误；
- 安全策略要求整个 Session 立即终止。

一句话记忆：

```text
Deny
= 这一步不能这么做，请重新考虑

Terminate
= 整个任务停止，不允许继续
```

---

## Q3：Hermes Agent 是什么？

Hermes Agent 不是 Hermes 模型家族本身，而是一个独立的开源 Agent 系统。

可以暂时理解为：

> 一个自托管、长期运行、带长期记忆、Skills、Toolsets 和多平台消息入口的个人 Agent。

它和 Claude Code 的定位不同：

```text
Claude Code
更偏 Coding Agent
面向代码库、Terminal、Shell、Git

Hermes Agent
更偏长期运行的 Personal Agent
面向多平台入口、记忆、Skills、个人助理场景
```

因此论文拿它们比较，不是为了证明谁更强，而是为了说明：

> **不同产品目标、部署环境和安全假设，会产生不同的架构答案。**

---

# 21. 我的个人理解

## 21.1 Agent 的能力不能只看模型

我现在更倾向于这样理解：

```text
Agent 能力
=
Model 能力
+
Harness 能力
+
Environment 质量
```

同一个模型，放到不同 Harness 和 Environment 中，表现可能完全不同。

因此未来看 Agent Benchmark 或产品能力时，不能只问：

> 用了什么模型？

还应该问：

- Tool Interface 怎么设计？
- Observation 质量如何？
- Context 怎么治理？
- Permission 怎么控制？
- 失败怎么恢复？
- 是否有真实 Verification Loop？

## 21.2 Harness 越复杂不一定越好

Harness 也可能：

- 限制模型自由；
- 增加 Token；
- 增加延迟；
- 增加 Bug；
- 造成过度编排。

所以真正的问题不是：

> Harness 功能越多越好。

而是：

> **如何在可靠性、安全性和模型自主能力之间找到平衡。**

## 21.3 Verification（验证）比“生成完成”更重要

Agent 很容易说：

> 已完成。

但真正可靠的闭环应该是：

```text
Action
↓
Environment
↓
Observation
↓
Verification
↓
再次调整
```

因此测试、构建、lint、diff review、运行结果等都比模型自我声明更可信。

---

# 22. 和 Pico 项目的联系

Pico 让我第一次接触到：

- Harness
- Recovery
- Structured Memory
- Context Governance
- Checkpoint
- Permission
- 重复工具调用阻断

这篇论文让我开始把这些概念放进更大的 Agent Systems 地图里。

例如：

```text
Pico 中的 Recovery
↓
可以和论文中的 Graceful Recovery and Resilience 联系

Pico 中的 Context Governance
↓
可以和 Context as scarce resource 联系

Pico 中的 Checkpoint
↓
可以进一步比较 Append-only Log、Snapshot、Event Sourcing
```

重要的是：

> 不把论文概念硬说成 Pico 已经实现，而是明确区分“项目已经做了什么”和“论文让我认识到工业系统还能怎么做”。

---

# 23. 面试中可以怎么表达

## 问：你怎么看 Agent Framework 的设计？

一个更有深度的回答可以是：

> 我认为要先区分模型侧决策和 Harness 侧的确定性基础设施。像 Claude Code 这类现代 Coding Agent，一个重要设计倾向是减少硬编码的 Decision Scaffolding，把更多复杂性放在 Tool、Permission、Context Management、Recovery 和 Persistence 上。当然这不是唯一答案，弱模型或高确定性业务仍可能需要更强 Workflow。

## 问：为什么同一个模型在不同 Agent 产品里表现差异很大？

可以回答：

> 因为 Agent 的表现不只取决于 Model，也取决于 Harness 和 Environment。比如同样一次命令失败，只返回 `Command failed` 和返回 exit code、stack trace、失败测试名，会直接影响模型下一步决策质量。

## 问：为什么工具被拒绝后 Agent 还能继续？

可以回答：

> 因为 Deny Action 和 Terminate Agent 是两个层级。Permission Denial 可以作为 Observation 返回给模型，让它重新选择策略。只有用户终止、达到限制或不可恢复错误等情况才需要结束整个任务。

---

# 24. 今日复习卡

1. **Agent Loop（智能体循环）**：`LLM → Tool → Observation → LLM`。
2. **Agent Loop ≠ Agent System**，生产级复杂性主要存在于 Loop 周围。
3. **Model 决定怎么想；Harness 决定怎样可靠执行；Environment 决定能看到什么、能做什么、世界如何反馈。**
4. **Tool 是门，Environment 是门后的世界。**
5. **Deny Action ≠ Terminate Agent。**
6. **Minimal Scaffolding, Maximal Operational Harness（最小决策脚手架，最大化运行时 Harness）** 是论文的重要设计倾向。
7. **Context 是稀缺资源**，应该渐进式治理。
8. **Defense in depth（纵深防御）**：不要只依赖一道安全防线。
9. **Append-only durable state（只追加持久状态）** 有利于恢复、审计和重建历史。
10. **Graceful recovery and resilience（优雅恢复与韧性）**：能恢复就恢复，真正无法恢复再升级给人类。

---

## 下一步

继续精读：

- Section 3 - Architecture Overview（架构总览）
- Section 4 - Agentic Query Loop（智能体查询循环）
- Section 5 - Tool Authorization（工具授权）

并继续把理解问题、个人思考和可用于面试的表达沉淀进仓库。
