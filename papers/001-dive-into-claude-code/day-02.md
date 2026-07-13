# Day 02 - Section 3–4

> 论文：**Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems**  
> 今日范围：**Section 3 - Architecture Overview（架构总览）**、**Section 4 - Turn Execution: The Agentic Query Loop（单轮执行：智能体查询循环）**

---

# 一、今天最重要的总体认识

今天真正建立起来的是一条完整链路：

```text
User
用户提出任务
  ↓
Interface
交互入口接收请求
  ↓
Agent Loop
组装 Context，调用 Model
  ↓
Model
决定下一步做什么
  ↓
Tool Call
提出工具调用请求
  ↓
Permission System
判断 Allow / Ask / Deny
  ↓
Tool
把动作请求交给具体执行能力
  ↓
Environment
真正改变外部世界
  ↓
Observation / Tool Result
返回执行结果
  ↓
Agent Loop
把新结果加入 Context
  ↓
Model 再次决策
```

最核心的一句话：

> **Agent 的智能行为不是某一个组件单独完成的，而是 Model、Agent Loop、Tool、Permission、Environment、State 等多个组件共同形成闭环的结果。**

---

# 二、Section 3：Architecture Overview（架构总览）

## 1. 七个高层组件

Claude Code 可以先粗略拆成七个部分：

| 组件 | 中文 | 主要职责 |
|---|---|---|
| User | 用户 | 提出任务、审批、拒绝、中断、继续 |
| Interfaces | 交互入口 | CLI、IDE、SDK、Headless 等入口 |
| Agent Loop | 智能体循环 | 调用模型、接收 Tool Call、收集结果、继续循环 |
| Permission System | 权限系统 | 判断 Allow / Ask / Deny |
| Tools | 工具 | 定义 Agent 可以请求哪些动作 |
| State & Persistence | 状态与持久化 | 保存 Session、历史、恢复与分叉 |
| Execution Environment | 执行环境 | 真正执行动作并改变世界状态 |

这七个组件不是七个孤立盒子，而是一条运行链路。

---

## 2. Agent Loop 不等于完整 Agent System

最小 Agent Loop 很简单：

```text
Model
  ↓
Tool
  ↓
Observation
  ↓
Model
```

但生产级 Agent 还需要：

```text
Permission
Context Management
Persistence
Recovery
Environment
Safety
Subagent
```

因此：

> **Agent Loop 只是核心循环，不是完整 Agent System。**

---

## 3. User 也是系统的一部分

真实 Agent 中，用户不是只发一个 Prompt 就消失。

用户可能：

```text
提出任务
审批危险操作
拒绝某次 Tool Call
中断任务
修改目标
恢复 Session
```

所以 User 是 **Human-in-the-loop（人在环路中）** 的一部分。

这也解释了为什么：

> **Deny Action ≠ Terminate Agent**  
> 拒绝一次动作，不等于终止整个 Agent。

拒绝本身也可以成为新的 Observation，推动模型重新规划。

---

## 4. Interface 和 Agent Core 要分离

不同入口：

```text
CLI ─────┐
IDE ─────┤
SDK ─────┼──→ 共用 Agent Runtime / Agent Loop
Headless ┘
```

核心思想：

> **不同交互入口应该尽量共享同一个 Agent Core，而不是为每个入口重新实现一套 Agent 逻辑。**

这和后端系统里 Web、App、小程序共享同一个后端 Service 层很像。

---

## 5. Agent Loop 是调度中心，不应该包办一切

Agent Loop 主要负责：

```text
组装 Context
调用 Model
接收 Tool Call
交给 Permission System
执行 Tool
收集 Observation
继续下一轮
```

但权限、文件操作、Shell、持久化等具体能力应该由其他组件负责。

因此：

> **Agent Loop 更像核心调度器，而不是万能模块。**

---

## 6. Tool 和 Environment 的区别

这是今天最需要真正吃透的概念之一。

### Tool（工具）

定义：

> **Agent 可以请求什么动作。**

例如：

```text
read_file
edit_file
bash
web_search
```

### Environment（环境）

定义：

> **动作真正发生在哪里，以及这个世界如何反馈结果。**

例如同一个：

```text
bash("npm test")
```

可以运行在：

```text
本机
Docker
Sandbox
远程 VM
云端环境
```

最简单的记法：

> **Tool 是门，Environment 是门后的世界。**

---

## 7. Tool → Environment → Observation → Context → Model

假设模型决定读取：

```text
read_file("auth.ts")
```

真正的流程是：

```text
Model
提出：我想读取 auth.ts
  ↓
Tool
接收 read_file 请求
  ↓
Environment
真正访问文件系统
  ↓
Observation / Tool Result
返回 auth.ts 文件内容
  ↓
Agent Loop
把文件内容加入 Context
  ↓
Model
在新的 Context 上再次决策
```

最重要的理解是：

> **Model 不会直接打开硬盘。它只提出动作请求；Tool 提供动作接口；Environment 真正执行；结果再作为 Observation 返回。**

---

## 8. Environment 通过三个方面影响 Agent

### Observation Space（观察空间）

Agent 能看到什么：

```text
文件
日志
DOM
截图
数据库结果
```

### Action Space（动作空间）

Agent 能做什么：

```text
Read
Edit
Bash
Click
Type
Query
```

### State Transition（状态变化）

执行动作后世界如何改变：

```text
文件被修改
网页跳转
测试结果改变
数据库状态变化
```

因此 Environment 不是背景板，而是 Agent 闭环中的核心部分。

---

## 9. Section 3 最重要的五句话

1. **Agent Loop 只是核心循环，不是完整 Agent System。**
2. **Model 负责决策，Agent Loop 负责调度。**
3. **Tool 定义能做什么，Environment 决定动作真正在哪里发生以及世界如何反馈。**
4. **User 也是 Human-in-the-loop 的一部分。**
5. **Agent 能力不只由 Model 决定，也由 Harness、Tools、Context、Environment 和 Observation Quality 共同决定。**

---

# 三、Section 4：Turn Execution - The Agentic Query Loop（单轮执行：智能体查询循环）

Section 3 解决的是：

> Claude Code 有哪些组件？

Section 4 开始解决：

> **用户发出一句话以后，这些组件到底怎么真正跑起来？**

---

## 1. Query Pipeline（查询流水线）

一次 Turn 可以粗略理解成九个步骤：

```text
1. Settings Resolution
   配置解析

2. Mutable State Initialization
   可变状态初始化

3. Context Assembly
   上下文组装

4. Pre-model Context Shapers
   模型调用前上下文整形

5. Model Call
   调用模型

6. Tool-use Dispatch
   工具调用分发

7. Permission Gate
   权限门控

8. Tool Execution and Result Collection
   工具执行与结果收集

9. Stop Condition
   停止条件判断
```

完整链路：

```text
用户发送任务
  ↓
配置和状态初始化
  ↓
组装 Context
  ↓
治理 Context
  ↓
调用 Model
  ↓
Model 产生 Tool Call
  ↓
工具分发
  ↓
权限检查
  ↓
真正执行工具
  ↓
Environment 返回结果
  ↓
结果加入 Context
  ↓
再次调用 Model
```

---

## 2. Mutable State（可变状态）

Agent 运行过程中，很多内容会不断变化：

```text
Messages
Tool Context
Compaction 状态
Recovery 次数
当前 Tool Call 数量
```

所以要区分：

```text
固定配置
= 这次运行中基本不变的参数

Mutable State
= 随着 Agent 执行不断变化的数据
```

例如：

```text
固定配置：使用哪个模型

可变状态：当前已经执行了多少次 Tool Call
```

---

## 3. Context Assembly（上下文组装）

每次调用 Model 前，系统不会简单地把所有历史原样塞进去。

如果旧历史已经被总结：

```text
消息 1～100
↓
Summary
```

那么后续应该给模型：

```text
Summary
+
压缩边界之后的新消息
```

而不是重新发送全部旧原文。

### Compact Boundary（压缩边界）

可以简单理解成：

> **从这里往前，旧历史已经由摘要代表；从这里往后，继续保留原始消息。**

---

# 四、Claude Code 的渐进式上下文治理

这是今天最重要的内容之一。

最核心的一句话：

> **Context 太大时，不要一上来就压缩整个会话。先找出到底是谁太大，再从局部、轻量的办法开始，实在不够才做全局总结。**

完整逻辑：

```text
Context 有压力
  ↓
是不是某一个 Tool Result 特别大？
  ↓
是 → 单独处理它

还不够？
  ↓
有没有很旧、已经没用的内容？
  ↓
有 → 裁掉

还不够？
  ↓
有没有仍有价值但太长的旧过程？
  ↓
有 → 压缩成简短摘要

还不够？
  ↓
能不能保留完整历史，但只给 Model 看精简版本？
  ↓
可以 → 折叠

还是不够？
  ↓
最后才对大段历史做整体语义总结
```

---

## 1. Budget Reduction（预算削减）

如果某一个 Tool Result 特别大，例如：

```text
npm test
↓
返回 50000 行日志
```

不要马上删除整个 Session 的历史，而是先处理这个超大结果。

例如变成：

```text
测试失败。
关键错误：NullPointerException at UserService.java:42
完整日志存放在其他位置。
```

核心思想：

> **谁太大，就先处理谁。**

---

## 2. Snip（裁剪）

对于很旧、已经失去价值的信息，可以直接删除。

例如：

```text
曾经尝试读取 aaa.java
→ 文件不存在
→ 后来已经找到了真正的 auth.java
```

100 轮以后，这段错误尝试可能已经没有价值，可以裁掉。

核心思想：

> **已经没用了，就不要继续占 Context。**

---

## 3. Microcompact（微型压缩）

有些内容不能完全删除，但可以缩短。

例如原来是：

```text
第一次测试失败
1000 行日志
第二次测试失败
800 行日志
最终定位：token 时间单位错误
```

可以压缩成：

```text
前两次测试均失败，最终确认问题来自 token 时间单位错误。
```

核心思想：

> **不是全删，而是把一小段旧过程压缩成一句话。**

---

## 4. Context Collapse（上下文折叠）

完整历史仍然可以保留，但 Model 不必每次全部看到。

例如底层保存：

```text
第 1～100 轮完整历史
```

给模型时只展示：

```text
前 80 轮精简版本
+
最近 20 轮完整内容
```

类似 IDE 代码折叠：

```text
▶ public void login() {...}
```

代码还在，只是当前视图没有全部展开。

核心思想：

> **系统保存什么，不等于每次都要全部给模型看。**

---

## 5. Auto-compact（自动语义压缩）

前面的方法都不够时，最后才对大段历史做一次整体语义总结。

例如：

```text
80000 tokens 历史
↓
总结为：
用户正在修复认证模块。
已检查 auth.ts、token.ts、middleware.ts。
确认一个问题来自 token 时间单位错误。
第一次修改后仍有测试失败，原因是测试数据仍使用旧格式。
下一步应该修改测试 fixture 并重新运行测试。
```

核心思想：

> **整体语义压缩是最后手段，而不是第一反应。**

---

# 五、Claude Code 的上下文治理和 Pico 的关系

Pico 当前的主要做法是：

```text
每个 Session 设置不同预算
  ↓
超预算
  ↓
按固定优先级裁剪
```

这个设计本身没有问题，而且已经体现了两个正确思想：

1. Context 是有限资源；
2. 不同信息的重要程度不同，因此不能随机删除。

Claude Code 比 Pico 多想了一步：

> **不是只问“先删谁”，还要先问“到底是谁把 Context 撑大了”。**

因此可以这样理解：

```text
Pico：
Context 超预算
→ 按顺序裁剪

Claude Code：
Context 有压力
→ 先找压力来源
→ 再选择不同处理方式
```

---

## Pico 最值得学习的三个升级点

### 1. 保留现有 Session Budget

不需要推翻。

```text
Session A → 20K
Session B → 30K
Session C → 10K
```

这一层继续负责回答：

> 每个 Session 最多可以使用多少 Context？

---

### 2. 在裁剪整个 Session 前，先检查是否存在单个超大 Tool Result

原来：

```text
Session 超预算
↓
立即开始按顺序删除历史
```

可以升级成：

```text
Session 超预算
↓
先检查是否有一个特别大的 Tool Result
↓
有 → 先单独缩减它
↓
还超预算 → 再进入原来的裁剪流程
```

例如：

```text
总 Context = 25K
其中某个测试日志 = 17K
```

真正的问题不是整个 Session 都太长，而是一个工具结果占得太多。

---

### 3. 不要只有“保留”和“删除”两种选择

可以改成三档：

```text
非常重要
→ 完整保留

还有价值，但太长
→ 压缩成摘要

已经没用
→ 删除
```

例如：

```text
当前用户任务
→ 完整保留

较旧但仍有价值的测试日志
→ 压缩成关键错误摘要

已经被后续结果推翻的旧尝试
→ 删除
```

---

## 最适合 Pico 的升级版流程

```text
Session 有自己的 Context Budget
  ↓
是否超预算？
  ↓
否 → 正常使用
  ↓
是
  ↓
第一步：有没有特别大的单个 Tool Result？
  ↓
有 → 单独缩减
  ↓
仍然超预算？
  ↓
第二步：按照原来的优先级裁剪真正没用的信息
  ↓
仍然超预算？
  ↓
第三步：把仍有价值但太长的旧内容压缩成摘要
  ↓
仍然超预算？
  ↓
第四步：最后才对更大范围的历史做整体总结
```

最值得记住的结论：

> **Pico 主要解决“每个 Session 分多少 Context、超限后先删谁”；Claude Code 进一步提醒我，要先判断 Context 为什么变大，再决定是缩减单个 Tool Result、删除、压缩、折叠，还是最后做整体总结。**

---

# 六、Tool Dispatch and Streaming Execution（工具分发与流式执行）

## 1. 并发读，串行写

如果模型一次产生多个 Tool Call：

```text
read auth.ts
read token.ts
bash npm test
```

只读操作通常可以并发：

```text
read auth.ts ──┐
               ├── 并行
read token.ts ─┘
```

但修改环境状态的操作更适合串行执行，避免多个操作同时修改同一状态而产生冲突。

最简单的记法：

> **Read 可以并行，Write 更谨慎地串行。**

---

## 2. Streaming Execution（流式执行）

传统方式：

```text
等模型完整输出所有 Tool Call
↓
再开始执行
```

流式方式：

```text
第一个完整 Tool Call 一生成
↓
就可以提前开始执行

与此同时
模型继续生成后面的 Tool Call
```

好处：

> **减少等待时间和整体延迟。**

---

## 3. 并行执行时仍要保持结果对应关系

假设：

```text
Tool Call 1：读取 A
Tool Call 2：读取 B
```

实际执行时 B 先完成，A 后完成。

但返回给模型时仍然要清楚：

```text
Result 1 → A 的结果
Result 2 → B 的结果
```

否则模型会混淆哪个结果对应哪个请求。

---

# 七、Recovery Mechanisms（恢复机制）

核心问题：

> **发生错误以后，Agent 是不是立刻结束？**

Claude Code 的倾向是：

> **能恢复就先恢复，实在不能恢复再终止。**

这对应之前学过的：

> **Graceful Recovery and Resilience（优雅恢复与韧性）**

常见恢复思路包括：

```text
输出 Token 不够
→ 提高上限后重试

Context 快溢出
→ 进行压缩

Prompt 太长
→ 先尝试折叠或反应式压缩

Streaming 失败
→ 换其他请求方式

主模型失败
→ 尝试 Fallback Model
```

最重要的理解：

> **一次失败不等于整个 Agent 必须死亡。失败本身也可以触发恢复、重试、换策略或升级给人。**

---

# 八、Stop Conditions（停止条件）

Agent Loop 不能无限运行，需要明确停止条件。

常见情况：

```text
1. Model 不再产生 Tool Call
   → 正常完成

2. 达到最大轮次
   → 强制停止

3. Context Overflow 无法恢复
   → 停止

4. Hook 干预
   → 停止

5. 用户显式中止，例如 Ctrl+C
   → 停止
```

这说明生产级 Agent 不能只是：

```python
while True:
    ...
```

还必须明确回答：

> **什么时候继续？什么时候恢复？什么时候真正结束？**

---

# 九、今天最重要的个人问题与回答

## Q1：Tool + Environment 真正执行以后，为什么结果要回到 Agent Loop？

因为 Model 下一次决策需要基于新的信息。

例如：

```text
Model：我要读取 auth.ts
  ↓
Tool + Environment：真正读取文件
  ↓
Observation：返回文件内容
  ↓
Agent Loop：把文件内容加入 Context
  ↓
Model：看到新 Context 后，决定下一步
```

所以 Agent Loop 的职责之一就是：

> **把 Environment 的最新反馈变成下一次 Model Call 可以看到的 Context。**

---

## Q2：渐进式上下文治理是什么意思？

不是 Context 一大就直接整体总结。

而是：

```text
先处理局部大户
↓
再删真正没用的旧内容
↓
再压缩还有价值但太长的内容
↓
再折叠模型当前视图
↓
最后才做整体语义总结
```

一句话：

> **先小修，后大改；先局部处理，最后才动整个上下文。**

---

## Q3：Pico 应该照搬 Claude Code 的五层治理吗？

不应该机械照搬。

Pico 现有的：

```text
Session Budget
+
Priority-based Trimming
```

本身是合理的。

更适合的升级方式是：

```text
保留现有预算体系
+
先处理单个超大 Tool Result
+
把“保留/删除”升级成“保留/压缩/删除”
+
最后才考虑大范围语义总结
```

---

# 十、Section 3–4 最终总结

Section 3 让我看清：

> **Agent System 不是一个 Model 加几个 Tools，而是 User、Interface、Agent Loop、Permission、Tools、State 和 Environment 共同形成的闭环。**

Section 4 让我看清：

> **真正的生产级 Agent Runtime，不只是一个简单 while-loop。它还需要 Context 组装与治理、工具分发、权限检查、并发控制、流式执行、恢复机制和明确停止条件。**

而我最重要的新认识是：

> **Agent 的能力不只来自 Model。高质量的 Context、清晰的 Tool 接口、真实的 Environment 反馈、可靠的 Recovery，以及合理的 Runtime Harness，都会直接影响 Agent 的表现。**

---

# 十一、30 秒复习卡

```text
Section 3：Architecture Overview

Model 决定怎么做
Agent Loop 负责调度
Tool 定义动作接口
Environment 真正执行动作
Observation 返回结果
Agent Loop 把结果加入 Context
Model 再次决策

核心：
Agent System ≠ Model + Tools
```

```text
Section 4：Agentic Query Loop

一次循环：
Context Assembly
→ Context Governance
→ Model Call
→ Tool Dispatch
→ Permission
→ Tool Execution
→ Observation
→ 更新 Context
→ 下一轮

上下文治理：
先处理单个大结果
→ 删无用旧内容
→ 压缩有价值但太长的内容
→ 折叠
→ 最后才整体总结

Pico 学习点：
保留 Session Budget + 裁剪顺序
再增加：
1. 先处理单个超大 Tool Result
2. 保留 / 压缩 / 删除 三档处理
```

---

# 十二、面试表达

> 在我理解里，生产级 Agent 的核心 Loop 本身并不复杂，本质还是 Model 产生动作、Tool 和 Environment 执行、Observation 回到 Context，再让 Model 继续决策。真正复杂的是 Loop 周围的 Harness，比如权限、上下文治理、状态持久化、恢复和工具调度。
>
> 在 Context Governance 方面，我自己的 Pico 项目原来主要是给每个 Session 设置独立预算，超限后按优先级裁剪。学习 Claude Code 后，我觉得最值得吸收的不是机械照搬五层机制，而是先判断 Context 压力来自哪里：如果只是某一个 Tool Result 特别大，就先局部处理；有些旧内容可以直接删除，有些仍有价值但太长的内容应该压缩成摘要，最后才做大范围语义总结。这样比所有超限情况都用同一种裁剪方式更合理。
