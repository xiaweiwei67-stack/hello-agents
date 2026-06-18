# 第七章 构建你的智能体框架 · 白话精讲版

> 配合原书《第七章 构建你的智能体框架》。这章很长、代码很多，但主线就一句话——**把前面学的零散东西整合成一个能复用的框架**。

## 🔑 钥匙

> **这章带你从零造一个轻量框架 HelloAgents：把"LLM 调用 + 4 种 Agent 范式 + 工具"整合成一套规范、可复用的系统。本质是从「框架使用者」升级成「框架构建者」。**

> 🔗 **强连接你的 `mini-claude-code`**：你那个项目是个"一次性手搓"的 Agent；这一章就是教你怎么把它**框架化**（分层、可复用、可扩展）。你已经懂原理了，读这章就是看"工程上该怎么组织代码"。

## 为什么要自己造（明明有 LangChain）

- 现成框架的毛病：**过度抽象**（概念一堆）、**API 乱变**、**黑盒**、**依赖重**。
- 自己造的收益：**彻底搞懂原理** + **完全可控** + **练系统设计能力**。
- 注意：不是取代 LangChain，是为了"学透"和"能深度定制"。

## HelloAgents 的 4 条设计理念

1. **轻量、教学友好**：代码按章节拆开，看得懂。
2. **基于 OpenAI 标准接口**：不另造一套抽象，迁移/集成成本低。
3. **渐进式**：每章对应一个可 `pip install` 的版本，循序渐进。
4. **万物皆为工具** ⭐：把 Memory、RAG、RL、MCP 全抽象成"工具"，整个框架只剩 **Agent + Tools** 两个核心概念。这是最关键的简化——回归"智能体调用工具"这一最直观的逻辑。

## 框架分层架构

| 层 | 内容 |
|---|---|
| **core（核心）** | `Agent` 基类、`HelloAgentsLLM`、`Message`、`Config`、异常 |
| **agents（范式）** | SimpleAgent / ReActAgent / ReflectionAgent / PlanAndSolveAgent |
| **tools（工具）** | Tool 基类、ToolRegistry 注册表、内置工具（计算/搜索） |

## 三个核心组件（core 层）

- **`HelloAgentsLLM`**（模型调用中枢）：在第 4 章那个客户端上升级——支持**多 provider**（OpenAI/ModelScope/智谱…）、**本地模型**（VLLM/Ollama，都是 OpenAI 兼容接口）、**自动检测 provider**（看环境变量/base_url/key 格式猜你用哪家）。
- **`Message`**：统一消息格式（role + content + 时间戳/元数据），`to_dict()` 转成 OpenAI 标准格式（"对内丰富，对外兼容"）。
- **`Config`**：集中管理配置，可从环境变量读，零配置也能跑。
- **`Agent` 抽象基类**：用 `ABC` 定义所有 Agent 的统一接口——强制子类实现 `run()`，并提供通用的历史管理。

## 4+1 种 Agent 范式（框架化重做第 4 章）

| Agent | 干嘛 | 和你已学的联系 |
|---|---|---|
| **SimpleAgent** | 基础对话（+可选工具） | = 你 mini-claude 的 Stage 0~1 |
| **ReActAgent** | 思考-行动-观察 | = 第4章/你的工具循环 |
| **ReflectionAgent** | 执行-反思-优化 | = 第4章反思 |
| **PlanAndSolveAgent** | 先规划后执行 | = 第4章规划 |
| **FunctionCallAgent** ⭐ | 用 **OpenAI 原生 function calling** | **= 你 mini-claude-code 用的那套！** 比"提示词+正则"更稳 |

> 看到没——**你 mini-claude-code 用的就是 FunctionCallAgent 这条路**（原生工具调用，不靠正则）。框架只是把它规范化了。

## 工具系统（框架精髓）

- **`Tool` 基类**：每个工具实现 `run()`（执行）+ `get_parameters()`（自描述参数）。
- **`ToolRegistry` 注册表**：注册/发现/执行工具，支持两种注册——Tool 对象（复杂）或直接注册函数（简单）。
- **`to_openai_schema()`** ⭐：把工具自动转成 OpenAI function calling 的 schema——**这就是你 mini-claude-code 里手写的那个 `TOOLS_SCHEMA`，框架帮你自动生成了！**
- 高级特性：**多源搜索**（Tavily+SerpApi，失败自动降级）、**工具链**（顺序串多个工具，借鉴第6章"图"的思想）、**异步并行执行**（耗时工具并发跑）。

## 🔗 一句话串起你的项目

你手搓 mini-claude-code 时写的每一块，在框架里都有对应：

| 你手写的 | 框架里的 |
|---|---|
| `build_client()` | `HelloAgentsLLM` |
| `TOOLS` 字典 | `ToolRegistry` |
| 手写的 `TOOLS_SCHEMA` | `to_openai_schema()` 自动生成 |
| 你的工具调用循环 | `FunctionCallAgent` |

**所以这章对你来说不是新知识，是"把你做过的事，看看工程上怎么组织得更规范、可复用"。**

## 🎯 本章一句话总结

把零散的"LLM + Agent 范式 + 工具"整合成一个**轻量、分层、可复用**的框架 HelloAgents，核心理念是「**基于 OpenAI 标准 + 万物皆为工具**」。这是从"会用"到"会造"的关键一跃。

## 📌 习题提示（思路）

- **"万物皆为工具"的优劣**：优点=概念少、统一、易上手；局限=有些东西（如复杂记忆系统）硬塞成"工具"可能不够自然，抽象会有损失。
- **框架化带来什么改进**：统一接口、可复用、可配置、易维护、易扩展（加新 Agent/工具不用改核心）。
- **自动检测优先级**（同时有 OPENAI_API_KEY 和本地 base_url）：按书里优先级，**特定服务商环境变量 > base_url**，所以会选 openai——是否合理可讨论（显式 key 优先有道理，但用户可能本意是用本地）。
- **统一工具接口的好处**：Agent 能以一致方式调用任何工具；返回多值（搜索的标题/摘要/链接）可以拼成结构化字符串或 JSON 返回。
