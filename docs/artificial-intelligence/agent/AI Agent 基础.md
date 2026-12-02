---
title: AI Agent 基础
order: 1
---
智能体 (Agent) 定义: 

能够通过**传感器（Sensors）**感知其所处**环境（Environment）**，并**自主(Autonomy)**地通过**执行器（Actuators）**采取**行动（Action）**以达成特定目标的实体.

LLM, Large Language Model, 大语言模型
SRA, Simple Reflex Agent, 反射智能体, 核心是"条件-动作"规则组
MRA, Model-Based Reflex Agent, 基于模型的反射智能体
GA, Goal-Based Agent, 基于目标的智能体
UA, Utility-Based Agent, 基于效用的智能体
LA, Learning Agent, 学习型智能体
RL, Reinforcement Learning, 强化学习

GPT, Generative Pre-trained Transform, 

LLM智能体工作原理:
- 规划与推理: 目标分解
- 工具使用: 类似调用API
- 动态修正: 

智能体分类标准:
- 基于内部决策架构的分类
	- SRA
	- MRA
	- GA
	- UA
	- LA
- 基于时间与反应性的分类: 权衡 决策时间/深度 与 决策质量/最优性
	- 反应式智能体 (Reactive Agents): SRA, MA
	- 规划式智能体(Deliberative Agents): GA, UA
	- 混合式智能体(Hybrid Agents), 快速反应模块 + 规划模块: 
		- 规划 Reasoning: "思考" 阶段
		- 反应 Acting & Observing: "行动" "观察" 阶段
- 基于知识表示的分类
	- 亚符号主义 AI（Sub-symbolic AI）, 又称连接主义: 统计模式, 适用处理非结构化数据, 
		- 系统1, 快速, 直觉, 并行
	- 符号主义 AI（Symbolic AI）, 又称传统人工智能, 智能源于对符号的逻辑操作
		- 系统2, 缓慢, 推理, 逻辑
	- 神经符号主义 AI（Neuro-Symbolic AI）,
		- 感知 与 推理协同, 系统1+ 系统2

智能体的任务环境(PEAS), Context, Input, Output, 
- P, perfomance, 性能度量
- E, environment, 环境
- A, actuators, 执行器
- S, sensors, 传感器

智能体的运行机制:  Agent通过一个持续的循环与环境交互, 即**智能体循环 (Agent Loop)**

![智能体循环](./imgs/AgentLoop.png)

- 感知(perception) / 观察 (observation): 通过sensors接收来自environment的信息
- 思考(thought): 核心阶段, 由LLM驱动:
	- 规划(planning)
	- 工具选择(tool selection)
- 行动(action), 调用actuators, 影响 environment
- 新一轮循环开始
- ...

智能体感知与行动的交互协议(interaction protocol)
- Thought, 思考
- Action, 思考后的行动, 函数调用, 
- Observation, 观察行动结果