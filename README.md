# 🗺️ Hierarchical Planning Framework for Autonomous LLM Agents

**[Status: Ongoing Research & Development]** *The source code is currently private to protect ongoing research*

---

## 📌 Project Overview
This project introduces a novel framework designed to enhance the execution reliability of LLM agents in **complex, long-horizon enterprise workflows**.

Traditional agentic architectures often suffer from error propagation in multi-step tasks. To solve this, we implemented:
1.  **Hierarchical Task Mapping:** A structured approach to breaking down high-level goals into navigable sub-tasks.
2.  **Decoupled Planning & Execution:** A modular protocol that strictly separates strategic reasoning from tool interaction to minimize hallucination.

This architecture significantly improves task success rates in simulated business environments compared to standard ReAct-based agents.

---

## 🛠️ My Main Contributions

As a core member of the research team, I was responsible for the **Reasoning Engine**, **Server-Side Architecture**, and **Data Engineering**.

### 1. Advanced Reasoning Engine Development
Developed the core logic enabling agents to navigate complex decision trees autonomously.
* **Multi-Path Reasoning:** Implemented **Tree of Thoughts (ToT)** and **Graph of Thoughts (GoT)** algorithms, allowing the agent to explore multiple solutions and backtrack upon failure.
* **Strategic Prompt Engineering:** Designed system-level protocols to enforce the separation of "Strategic Planning" and "Action Execution."

### 2. Model Context Protocol (MCP) Server Architecture
Built a robust **MCP** server environment to standardize tool usage across various agent types.
* **Modular Infrastructure:** Decoupled business logic from the LLM via independent, scalable MCP servers.
* **Hallucination Mitigation:** Developed custom arithmetic and logic modules to ensure precision in calculation-heavy tasks.
* **Simulation Logic:** Implemented back-end logic to simulate realistic enterprise scenarios for agent stress testing.

### 3. Synthetic Enterprise Data Engineering
Constructed large-scale synthetic datasets to emulate real-world ERP(Enterprise Resource Planning) environments.
* **Complex Schema Design:** Generated interconnected CSV/SQL datasets simulating manufacturing and supply chain operations.
* **Data Integrity:** Ensured referential integrity across multiple tables to support complex query generation by the agent.

---

## 💻 Tech Stack
* **Language:** Python
* **LLM Frameworks:** LangChain, LangGraph
* **Protocol:** Model Context Protocol (MCP)
* **Database:** PostgreSQL (with Vector Search)
* **Reasoning:** Tree of Thoughts (ToT), Graph of Thoughts (GoT)

---