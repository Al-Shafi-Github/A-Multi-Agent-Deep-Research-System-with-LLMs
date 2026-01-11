---

# 🧠 Multi-Agent Deep Research System with LLMs

A **scalable, agentic AI research framework** that transforms a high-level user query into a structured, source-grounded research report using **LLM-driven planning, task decomposition, and coordinated sub-agents**.

This project explores how **multi-agent systems** can replicate real-world research workflows—planning, delegation, focused investigation, and synthesis—using modern LLM tooling.

---

## ✨ Key Highlights

* 🧩 **Automatic Research Planning** from a single user query
* 🔍 **Task Decomposition** into independent, non-overlapping subtasks
* 🤖 **Specialized Sub-Agents** performing focused research with live web access
* 🧠 **Coordinator Agent** that synthesizes all findings into a coherent report
* 📐 **Schema-Enforced Outputs** using Pydantic for reliability and consistency
* 🌐 **Live Web Research** via Firecrawl MCP

---

## 🏗️ System Architecture

```
User Query
   ↓
Planner Agent (LLM)
   ↓
Task Splitter (Schema-guided)
   ↓
Sub-Agent A   Sub-Agent B   Sub-Agent C
       ↓
Coordinator Agent
       ↓
Final Research Report
```

Each component is modular, making the system easy to extend, debug, or adapt to new domains.

---

## 🔍 Example Use Case

**User Query:**

> *“Research about Chest X-Ray Image Classification”*

**System Behavior:**

1. Generates a **detailed research plan**
2. Splits it into well-scoped subtasks (datasets, models, evaluation, challenges, etc.)
3. Assigns each subtask to a **dedicated research agent**
4. Aggregates findings into a **single structured report with sources**

---

## 🧠 Core Concepts Used

* Agentic AI & Multi-Agent Orchestration
* Tool-calling LLMs
* Structured output validation (JSON Schema)
* Prompt engineering for planning and coordination
* Modular research workflows

---

## 🛠️ Tech Stack

| Component         | Tool / Library                    |
| ----------------- | --------------------------------- |
| Agent Framework   | `smolagents`                      |
| LLM Inference     | Hugging Face Inference API        |
| Models            | Kimi-K2, MiniMax-M1 (80k context) |
| Web Research      | Firecrawl MCP                     |
| Schema Validation | Pydantic                          |
| Language          | Python                            |

---

## 🚀 Installation

```bash
pip install -Uq "smolagents[mcp,litellm,openai]" huggingface_hub
```

---

## 🔑 Environment Setup

Set the required API keys:

```python
import os, getpass

os.environ["OPENAI_API_KEY"] = getpass.getpass("OpenAI API Key: ")
os.environ["FIRECRAWL_API_KEY"] = getpass.getpass("Firecrawl API Key: ")
os.environ["HF_TOKEN"] = getpass.getpass("Hugging Face Token: ")
```

---

## ⚙️ How It Works (High-Level)

### 1️⃣ Research Plan Generation

An LLM generates a **clear, structured plan** for the given query.

### 2️⃣ Task Decomposition

The plan is split into **independent subtasks** using strict JSON schemas.

### 3️⃣ Sub-Agent Execution

Each subtask is handled by a **dedicated research agent** with access to live web tools.

### 4️⃣ Coordination & Synthesis

A coordinator agent merges all sub-agent outputs into a **single, polished report**.

---

## 🤖 Core Agent Pattern

```python
@tool
def initialize_subagent(
    subtask_id: str,
    subtask_title: str,
    subtask_description: str
) -> str:
    """Spawn a focused research agent for one subtask"""

    subagent = ToolCallingAgent(
        tools=mcp_tools,
        model=subagent_model,
        name=f"subagent_{subtask_id}",
    )

    return subagent.run(subagent_prompt)
```

This pattern enables **parallel, focused research** while maintaining global coherence.

---

## 📌 Why This Matters

Traditional LLMs answer questions.
This system **thinks like a research team**.

It is especially useful for:

* Medical & scientific literature reviews
* Technical market intelligence
* Academic surveys
* Complex domain investigations

---

## 🔮 Future Improvements

* Parallel execution for faster research
* Persistent memory across research sessions
* Citation ranking & confidence scoring
* UI dashboard for agent monitoring

---

## 📜 License

This project is released for **research and educational purposes**.

---

## 🙌 Acknowledgements

* Hugging Face
* Firecrawl MCP
* smolagents community

---
