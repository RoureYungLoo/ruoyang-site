# AI AGENT

## 系统性教程

Hello-Agents：从零开始构建智能体 https://github.com/datawhalechina/hello-agents?utm_source=chatgpt.com

Microsoft — AI Agents for Beginners  https://github.com/microsoft/ai-agents-for-beginners?utm_source=chatgpt.com

Hugging Face — AI Agents Course  https://huggingface.co/learn/agents-course/zh-CN/unit0/introduction?utm_source=chatgpt.com

Anthropic — Building Effective Agents  https://www.anthropic.com/research/building-effective-agents?utm_source=chatgpt.com



## AI AGENT 框架

| 教程                                                         | 语言   | 主要学习内容            | 推荐程度 |
| ------------------------------------------------------------ | ------ | ----------------------- | -------- |
| [OpenAI Building Agents](https://developers.openai.com/tracks/building-agents?utm_source=chatgpt.com) OpenAI Developers | Python | Agent 基础与开发实践    | ★★★★★    |
| [OpenAI Agents SDK 中文教程](https://openai.github.io/openai-agents-python/zh/quickstart/?utm_source=chatgpt.com) OpenAI Agents SDK | Python | Tools、Runner、Handoff  | ★★★★★    |
| [LangChain Academy](https://academy.langchain.com/?utm_source=chatgpt.com) LangChain Academy | Python | Agent 开发框架          | ★★★★★    |
| [LangGraph 官方课程](https://academy.langchain.com/?utm_source=chatgpt.com) LangChain Academy | Python | 状态管理、图编排        | ★★★★★    |
| [Spring AI 官方教程](https://docs.spring.io/spring-ai/reference/?utm_source=chatgpt.com) Home | Java   | AI 应用开发基础         | ★★★★★    |
| [Spring AI Alibaba](https://java2ai.com/docs/quick-start/?utm_source=chatgpt.com) Spring AI Alibaba | Java   | Agent、Graph、多智能体  | ★★★★★    |
| [LangChain4j Agent 教程](https://docs.langchain4j.dev/tutorials/agents/?utm_source=chatgpt.com) LangChain4j | Java   | Agent、工具调用、工作流 | ★★★★☆    |

其中，LangChain4j 官方目前仍将其 `langchain4j-agentic` 模块标记为实验性模块，学习时需要注意版本变化。



## AI AGENT 进阶技术专题

| 技术专题            | 学习资源                                                     |
| ------------------- | ------------------------------------------------------------ |
| Function Calling    | [Spring AI Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html?utm_source=chatgpt.com) |
| MCP 协议            | [MCP 官方文档](https://modelcontextprotocol.io/docs/getting-started/intro?utm_source=chatgpt.com) |
| MCP 实战            | [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction?utm_source=chatgpt.com) |
| Agent Skills        | [Agent Skills 官方规范](https://agentskills.io/home?utm_source=chatgpt.com) |
| Context Engineering | [Hugging Face Context Course](https://huggingface.co/learn/context-course/unit0/introduction?utm_source=chatgpt.com) |
| Memory              | [LangChain4j 官方教程](https://docs.langchain4j.dev/tutorials/agents/?utm_source=chatgpt.com) |
| Agent Evaluation    | [LangChain Academy](https://academy.langchain.com/?utm_source=chatgpt.com) |
| Agent Observability | [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction?utm_source=chatgpt.com) |

尤其推荐其中的 Context Course，系统讲解 Skills、MCP、Plugins、Subagents、Hooks 和 Agent Loop 等技术

## 最终推荐

| 学习顺序 | 教程                                                         | 定位              |
| -------- | ------------------------------------------------------------ | ----------------- |
| 1        | [Hello-Agents](https://github.com/datawhalechina/hello-agents?utm_source=chatgpt.com) | 主线教材          |
| 2        | [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents?utm_source=chatgpt.com) | 架构设计          |
| 3        | [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/zh-CN/unit0/introduction?utm_source=chatgpt.com) | 补充实践          |
| 4        | [Spring AI](https://docs.spring.io/spring-ai/reference/?utm_source=chatgpt.com) | Java 开发基础     |
| 5        | [Spring AI Alibaba](https://java2ai.com/?utm_source=chatgpt.com) | Java Agent 工程化 |



## AI AGENT 开发框架

### **一、Python 生态**

Python 仍然是 AI Agent 开发框架最丰富的语言，适合学习原理、验证技术方案以及开发复杂智能体系统。

Langfuse+2



| 开源框架                  | 开发组织     | 核心定位               | 源码                                                         |
| ------------------------- | ------------ | ---------------------- | ------------------------------------------------------------ |
| LangChain                 | LangChain    | 通用 LLM 与 Agent 开发 | [GitHub](https://github.com/langchain-ai/langchain?utm_source=chatgpt.com) |
| LangGraph                 | LangChain    | 有状态 Agent、图编排   | [GitHub](https://github.com/langchain-ai/langgraph?utm_source=chatgpt.com) |
| Deep Agents               | LangChain    | 长任务、规划、子 Agent | [GitHub](https://github.com/langchain-ai/deepagents?utm_source=chatgpt.com) |
| OpenAI Agents SDK         | OpenAI       | 轻量级 Agent 开发      | [GitHub](https://github.com/openai/openai-agents-python?utm_source=chatgpt.com) |
| Google ADK                | Google       | 通用及多智能体开发     | [GitHub](https://github.com/google/adk-python?utm_source=chatgpt.com) |
| Microsoft Agent Framework | Microsoft    | 企业级多智能体编排     | [GitHub](https://github.com/microsoft/agent-framework?utm_source=chatgpt.com) |
| CrewAI                    | CrewAI       | 角色化多智能体协作     | [GitHub](https://github.com/crewAIInc/crewAI?utm_source=chatgpt.com) |
| LlamaIndex                | LlamaIndex   | 知识库、数据 Agent     | [GitHub](https://github.com/run-llama/llama_index?utm_source=chatgpt.com) |
| Pydantic AI               | Pydantic     | 类型安全、结构化输出   | [GitHub](https://github.com/pydantic/pydantic-ai?utm_source=chatgpt.com) |
| smolagents                | Hugging Face | 轻量级 Code Agent      | [GitHub](https://github.com/huggingface/smolagents?utm_source=chatgpt.com) |
| Strands Agents            | AWS          | 模型驱动的 Agent       | [GitHub](https://github.com/strands-agents/sdk-python?utm_source=chatgpt.com) |
| Agno                      | Agno         | Agent、团队、工作流    | [GitHub](https://github.com/agno-agi/agno?utm_source=chatgpt.com) |
| AgentScope                | 阿里巴巴     | 多智能体开发           | [GitHub](https://github.com/agentscope-ai/agentscope?utm_source=chatgpt.com) |
| AG2                       | AG2 社区     | 对话式多智能体         | [GitHub](https://github.com/ag2ai/ag2?utm_source=chatgpt.com) |
| Letta                     | Letta        | 有状态 Agent、长期记忆 | [GitHub](https://github.com/letta-ai/letta?utm_source=chatgpt.com) |
| Haystack                  | deepset      | RAG、搜索、数据 Agent  | [GitHub](https://github.com/deepset-ai/haystack?utm_source=chatgpt.com) |

其中，特别值得优先研究的是 **LangGraph、OpenAI Agents SDK、Google ADK、Pydantic AI、Microsoft Agent Framework**。

**注意：AutoGen 已经被微软归档，不再积极维护。** 微软官方建议新项目使用 Microsoft Agent Framework，而不是继续选用 AutoGen。旧版 AutoGen 仍然具有源码研究价值，但不建议用于新的生产项目。

GitHub+1



### **二、Java / Kotlin 生态**

这是你应该重点关注的方向。Java 的 Agent 开发生态已经不再局限于简单的大模型 API 调用。

| 开源框架          | 开发组织  | 核心定位                 | 源码                                                         |
| ----------------- | --------- | ------------------------ | ------------------------------------------------------------ |
| Spring AI         | Spring    | Java AI 应用基础设施     | [GitHub](https://github.com/spring-projects/spring-ai?utm_source=chatgpt.com) |
| Spring AI Alibaba | 阿里巴巴  | Agent、Graph、工作流编排 | [GitHub](https://github.com/alibaba/spring-ai-alibaba?utm_source=chatgpt.com) |
| AgentScope Java   | 阿里巴巴  | 分布式、长任务、多智能体 | [GitHub](https://github.com/agentscope-ai/agentscope-java?utm_source=chatgpt.com) |
| LangChain4j       | 开源社区  | Java LLM、RAG、Agent     | [GitHub](https://github.com/langchain4j/langchain4j?utm_source=chatgpt.com) |
| LangGraph4j       | 开源社区  | Java 图编排与状态管理    | [GitHub](https://github.com/langgraph4j/langgraph4j?utm_source=chatgpt.com) |
| Google ADK Java   | Google    | Agent 开发、评估与部署   | [GitHub](https://github.com/google/adk-java?utm_source=chatgpt.com) |
| Koog              | JetBrains | JVM、跨平台 Agent 开发   | [GitHub](https://github.com/JetBrains/koog?utm_source=chatgpt.com) |

上述框架均有公开源码仓库。

GitHub+6



**Java 主流框架详细对比**

| 对比维度         | Spring AI   | Spring AI Alibaba | LangChain4j        | AgentScope Java  |
| ---------------- | ----------- | ----------------- | ------------------ | ---------------- |
| 模型统一抽象     | 强          | 强                | 强                 | 支持             |
| Spring Boot 集成 | 原生        | 原生              | 支持               | 支持             |
| Tool Calling     | 支持        | 支持              | 支持               | 支持             |
| RAG              | 核心能力    | 支持              | 核心能力           | 支持             |
| Agent Loop       | 基础支持    | 核心能力          | 支持               | 核心能力         |
| 多智能体         | 可自行组合  | 核心能力          | 支持               | 核心能力         |
| Graph 编排       | 非核心      | 核心能力          | 可结合 LangGraph4j | 可结合其他框架   |
| 主要定位         | AI 基础设施 | 企业级 Agent      | 通用 AI 开发       | 智能体运行与协作 |

Spring AI 和 Spring AI Alibaba 并不是完全的竞争关系，后者建立在前者的基础抽象之上，进一步提供 Agent 和 Graph 编排能力。

GitHub



### **Spring AI Alibaba 技术架构**

**业务应用层**

数据分析 Agent / 运维 Agent / Coding Agent

**Spring AI Alibaba Agent Framework**

ReAct / Multi-Agent / Context Engineering

**Spring AI Alibaba Graph**

节点 / 状态 / 路由 / 持久化 / 流式执行

**Spring AI**

ChatModel / Tool / MCP / Memory / VectorStore

**模型 API**

**业务工具**

**数据存储**

### **三、JavaScript / TypeScript 生态**

适合 Node.js 后端、Next.js 全栈应用、Web AI 产品开发。

| 开源框架             | 开发组织  | 核心定位             | 源码                                                         |
| -------------------- | --------- | -------------------- | ------------------------------------------------------------ |
| Mastra               | Mastra    | 全栈 Agent 开发框架  | [GitHub](https://github.com/mastra-ai/mastra?utm_source=chatgpt.com) |
| Vercel AI SDK        | Vercel    | AI 全栈应用、Agent   | [GitHub](https://github.com/vercel/ai?utm_source=chatgpt.com) |
| LangChain.js         | LangChain | 通用 AI 应用开发     | [GitHub](https://github.com/langchain-ai/langchainjs?utm_source=chatgpt.com) |
| LangGraph.js         | LangChain | Agent 图编排         | [GitHub](https://github.com/langchain-ai/langgraphjs?utm_source=chatgpt.com) |
| OpenAI Agents SDK JS | OpenAI    | 轻量级 Agent SDK     | [GitHub](https://github.com/openai/openai-agents-js?utm_source=chatgpt.com) |
| BeeAI Framework      | IBM 主导  | 多智能体开发         | [GitHub](https://github.com/i-am-bee/beeai-framework?utm_source=chatgpt.com) |
| ElizaOS              | ElizaOS   | 自主智能体、插件系统 | [GitHub](https://github.com/elizaOS/eliza?utm_source=chatgpt.com) |

其中，Mastra 和 Vercel AI SDK 尤其适合 TypeScript 全栈开发。

Langfuse+1



### **四、Go、Rust、C# 生态**

| 语言 | 开源框架                     | 开发组织           | 源码                                                         |
| ---- | ---------------------------- | ------------------ | ------------------------------------------------------------ |
| Go   | Eino                         | 字节跳动 CloudWeGo | [GitHub](https://github.com/cloudwego/eino?utm_source=chatgpt.com) |
| Go   | Google ADK Go                | Google             | [GitHub](https://github.com/google/adk-go?utm_source=chatgpt.com) |
| Go   | LangChainGo                  | 开源社区           | [GitHub](https://github.com/tmc/langchaingo?utm_source=chatgpt.com) |
| Go   | Microsoft Agent Framework Go | Microsoft          | [GitHub](https://github.com/microsoft/agent-framework-go?utm_source=chatgpt.com) |
| Rust | Rig                          | 开源社区           | [GitHub](https://github.com/0xPlaygrounds/rig?utm_source=chatgpt.com) |
| Rust | AutoAgents                   | 开源社区           | [GitHub](https://github.com/liquidos-ai/AutoAgents?utm_source=chatgpt.com) |
| C#   | Microsoft Agent Framework    | Microsoft          | [GitHub](https://github.com/microsoft/agent-framework?utm_source=chatgpt.com) |
| C#   | Semantic Kernel              | Microsoft          | [GitHub](https://github.com/microsoft/semantic-kernel?utm_source=chatgpt.com) |

Go 生态中尤其值得关注的是字节跳动的 **Eino**，它提供模型抽象、组件组合、Agent 和工作流编排等能力。

GitHub



### **五、按照互联网大厂分类**

如果你更倾向于研究大厂主导的技术框架，可以参考这个表格。

| 厂商         | AI Agent 相关框架                | 主要语言            |
| ------------ | -------------------------------- | ------------------- |
| OpenAI       | OpenAI Agents SDK                | Python、TypeScript  |
| Google       | ADK                              | Python、Java、Go 等 |
| Microsoft    | Agent Framework、Semantic Kernel | Python、C#、Go 等   |
| Amazon AWS   | Strands Agents                   | Python、TypeScript  |
| 阿里巴巴     | AgentScope、Spring AI Alibaba    | Python、Java        |
| 字节跳动     | Eino                             | Go                  |
| IBM          | BeeAI Framework                  | Python、TypeScript  |
| JetBrains    | Koog                             | Kotlin、Java        |
| Hugging Face | smolagents                       | Python              |
| Vercel       | AI SDK                           | TypeScript          |

Anthropic 也提供了 Claude Agent SDK，但其使用存在特定商业条款约束，因此没有将它与完全采用通用开源许可证的框架混为一谈。

### **六、低代码 Agent 开发平台**

严格来说，下面这些属于 Agent 开发平台或可视化工作流平台，与代码级开发框架不是同一个层次。

| 项目        | 核心定位               | 源码                                                         |
| ----------- | ---------------------- | ------------------------------------------------------------ |
| Dify        | AI 应用与工作流开发    | [GitHub](https://github.com/langgenius/dify?utm_source=chatgpt.com) |
| Coze Studio | 智能体开发平台         | [GitHub](https://github.com/coze-dev/coze-studio?utm_source=chatgpt.com) |
| Langflow    | 可视化 AI 工作流       | [GitHub](https://github.com/langflow-ai/langflow?utm_source=chatgpt.com) |
| Flowise     | 可视化 Agent 开发      | [GitHub](https://github.com/FlowiseAI/Flowise?utm_source=chatgpt.com) |
| n8n         | 自动化工作流与 Agent   | [GitHub](https://github.com/n8n-io/n8n?utm_source=chatgpt.com) |
| FastGPT     | 知识库与 AI 工作流     | [GitHub](https://github.com/labring/FastGPT?utm_source=chatgpt.com) |
| RAGFlow     | 文档解析、RAG 与 Agent | [GitHub](https://github.com/infiniflow/ragflow?utm_source=chatgpt.com) |
| MaxKB       | 企业知识库与 AI 应用   | [GitHub](https://github.com/1Panel-dev/MaxKB?utm_source=chatgpt.com) |

需要注意，公开源码不等于采用标准开源许可证。例如 Dify、n8n 等存在特定商业使用限制，对外提供商业服务之前需要检查许可证。

### **七、AI Agent 框架技术分类**

从架构设计的角度来看，我更建议按照以下方式理解整个生态。

#### **AI Agent 开发生态**

**应用平台层**

Dify、Coze Studio、Langflow

**高级 Agent 层**

Deep Agents、CrewAI、Agno

Agent 开发层

OpenAI Agents SDK、Google ADK、AgentScope、Spring AI Alibaba

编排与运行时层

LangGraph、LangGraph4j、Spring AI Alibaba Graph

AI 基础设施层

Spring AI、LangChain、LangChain4j、Vercel AI SDK

模型服务层

OpenAI API、Claude API、Gemini API、Ollama、vLLM

按照主要能力抽象划分，部分框架会横跨多个层次。

## **八、最值得学习的框架**

下面不是 GitHub Stars 排行榜，而是我按照技术代表性、生态、源码研究价值和工程实践价值给出的推荐。

| 框架                      | 推荐指数 | 学习价值                      |
| ------------------------- | -------- | ----------------------------- |
| LangGraph                 | ★★★★★    | 状态机、图编排、Agent Runtime |
| OpenAI Agents SDK         | ★★★★★    | Agent 核心原理、轻量级实现    |
| Spring AI                 | ★★★★★    | Java AI 基础设施与抽象设计    |
| Spring AI Alibaba         | ★★★★★    | Java 企业级 Agent 开发        |
| AgentScope Java           | ★★★★★    | Agent Runtime、多智能体       |
| Google ADK                | ★★★★★    | 大厂 Agent 架构设计           |
| Microsoft Agent Framework | ★★★★★    | 企业级多智能体系统            |
| LangChain4j               | ★★★★★    | Java AI 框架设计              |
| Pydantic AI               | ★★★★☆    | 类型系统、结构化输出          |
| CrewAI                    | ★★★★☆    | 多智能体协作模式              |
| Eino                      | ★★★★☆    | Go AI 应用架构                |
| Mastra                    | ★★★★☆    | TypeScript 全栈 AI 应用       |
| smolagents                | ★★★★☆    | 轻量级 Agent 源码实现         |

## **九、针对你的学习建议**

考虑到你有 Java 后端开发经验，同时比较重视底层原理、源码阅读和系统架构，我建议建立三条学习路线。

### **路线一：Agent 底层原理**

1. 手写 Agent Loop
2. smolagents
3. OpenAI Agents SDK
4. LangGraph

目标：理解一个 Agent 框架究竟是如何实现的。

### **路线二：Java 企业级开发（主线）**

1. Spring AI
2. Spring AI Alibaba Graph
3. Spring AI Alibaba Agent Framework
4. AgentScope Java
5. LangChain4j

目标：具备独立开发企业级 Agent 系统的能力。

### **路线三：框架架构与源码研究**

1. Google ADK
2. Microsoft Agent Framework
3. Eino

目标：研究不同语言、不同厂商的架构设计思想。

以上框架的定位主要依据公开仓库和官方介绍整理，没有逐个进行性能测试，也没有逐一审计其所有模块的许可证。

**如果只选择三个框架深入学习，我推荐：**

| 框架              | 学习目的                    |
| ----------------- | --------------------------- |
| OpenAI Agents SDK | 理解 Agent 实现原理         |
| LangGraph         | 理解 Agent 编排与运行时     |
| Spring AI Alibaba | 实现 Java 企业级 Agent 应用 |

掌握这三个框架之后，再研究其他 Agent 框架，重点关注 Agent Loop、状态管理、工具调用、上下文工程、任务调度、持久化和容错机制等共性技术，而不是重复学习不同框架的 API。



先做一个只调用单个工具的智能体，观察模型何时选择工具、如何传入参数，以及工具失败后如何结束任务。跑通这个流程后，再按项目需要选择框架或学习多智能体协作。

## 大语言模型基础

- [Hugging Face 大语言模型课程](https://hugging-face.cn/learn/llm-course/chapter1/1)
- [Datawhale 的 Happy LLM](https://github.com/datawhalechina/happy-llm)

## 智能体入门与工具调用

1. 从一个入门教程开始。[微软智能体入门课程（中文）](https://github.com/microsoft/ai-agents-for-beginners/blob/main/translations/zh-CN/README.md) 或 [Hugging Face 智能体课程](https://hugging-face.cn/learn/agents-course/unit1/introduction)。
2. 用代码复现一次工具调用，分别记录正常响应和失败响应。[Datawhale 从零开始构建智能体](https://github.com/datawhalechina/hello-agents)、[ai-agents-from-zero](https://github.com/didilili/ai-agents-from-zero)、[从零开始学 Agent](https://haozhe-xing.github.io/agent_learning/zh/preface.html)。
3. 需要接入外部工具时，了解模型上下文协议（MCP）的客户端与服务器角色。[Hugging Face 模型上下文协议课程](https://hugging-face.cn/learn/mcp-course/unit0/introduction)。

## 框架与工作流工具

- LangChain。[官方文档](https://docs.langchain.com/)
- OpenAI Agents SDK。[Python 文档](https://openai.github.io/openai-agents-python)、[JavaScript 文档](https://openai.github.io/openai-agents-js/zh/)
- AG2。[官方文档](https://docs.ag2.ai/)
- 其他待试用工具包括 Spring AI 和 n8n。
