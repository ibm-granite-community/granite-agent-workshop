---
title: Building Agents
description: Five agent architectures with Granite and LangGraph
logo: images/ibm-blue-background.png
---

# Building Agents

This part covers agent development. Each lab is a self-contained notebook that builds one agent architecture with IBM Granite and [LangGraph](https://www.langchain.com/langgraph). Start with the Function Calling Agent: every other pattern builds on it.

| Pattern | Core idea | Good fit when |
| :--- | :--- | :--- |
| **[Function Calling](function-calling.md)** | The model picks tools, your program runs them, loop until a final answer | Always start here: check whether the simplest agent already meets your use case |
| **[Plan-and-Solve](plan-and-solve.md)** | Plan all the steps up front, execute them, replan from what actually happened | The task has several dependent steps and you want to inspect the plan |
| **[Route-and-Solve](route-and-solve.md)** | A router sends each query to one specialized subagent with a smaller toolset | Your tools group naturally into domains |
| **[ToolRAG](toolrag.md)** | Retrieve a small relevant subset of tools before binding them to the model | You have too many tools to fit in the model's context at once |
| **[ReAct](react.md)** | Interleave visible reasoning ("Thought") with tool calls in one loop | You want to inspect the model's reasoning step by step |
| **[Agent Harnesses](agent-harness.md)** | Start from a preset agent (Pi, OpenCode, Hermes) and customize it with instructions, tools and Agent Skills | Your use case fits an existing harness, or you want portable skills instead of custom code |

Each notebook installs its own dependencies and defines its own `get_llm()` helper, so you can run the labs in any order.

For context engineering, agent security and small language models, see [Advanced Agent Topics](../part-06-advanced-topics/README.md).
