# n8n Workflows — Agentic AI & Automation Collection

A collection of **n8n** workflow exports built by **Sujith M** (Artificial Intelligence and Data Science, Velalar College of Engineering and Technology, Erode) covering Retrieval-Augmented Generation (RAG), AI research assistants, Model Context Protocol (MCP) integration, and multi-agent automation.

---

## Workflows Included

| Workflow File | Purpose | Key Nodes & Models |
| :--- | :--- | :--- |
| **`Agentic RAG.json`** | Document ingestion pipeline for RAG | Form Trigger, Extract from File, Default Data Loader, Google Gemini Embeddings, Simple Vector Store |
| **`RAG-workflow.json`** | Retrieval-augmented conversational assistant | Chat Trigger, AI Agent, Google Gemini Chat Model, Simple Memory, Simple Vector Store, Google Gemini Embeddings |
| **`Student research agent.json`** | Research assistant with live lookup tools | Chat Trigger, AI Agent, Google Gemini Chat Model, Simple Memory, HTTP Request Tool, Wikipedia Tool |
| **`n8n MCP.json`** | AI agent connected to external tools via MCP | Chat Trigger, AI Agent, DeepSeek Chat Model, Simple Memory, MCP Client Tool |
| **`College Placement Eligibility Checker.json`** | Five-agent placement eligibility evaluation pipeline | Form Trigger, 5 AI Agents, Google Gemini, DeepSeek, OpenAI, Moonshot Kimi, Qwen Cloud, Simple Memory, Calculator, Code Tool, MCP Client |

---

## Workflow Overviews

### 1. Agentic RAG (`Agentic RAG.json`)
Ingests uploaded documents through a form trigger, extracts file content, loads and chunks the text, generates embeddings using **Google Gemini Embeddings**, and stores them in an in-memory **Simple Vector Store** for semantic retrieval.

### 2. RAG Workflow (`RAG-workflow.json`)
A chat-based assistant powered by an **AI Agent** node paired with **Google Gemini Chat Model**, **Simple Memory**, and the **Simple Vector Store** (using **Google Gemini Embeddings**) to answer questions grounded in indexed documents.

### 3. Student Research Agent (`Student research agent.json`)
An interactive research assistant that combines **Google Gemini Chat Model** and **Simple Memory** with external lookup tools—**Wikipedia** and **HTTP Request**—to gather supporting context before responding.

### 4. n8n MCP (`n8n MCP.json`)
Demonstrates tool integration over the **Model Context Protocol (MCP)** using a chat trigger, an **AI Agent** node powered by **DeepSeek Chat Model**, **Simple Memory**, and an **MCP Client Tool** node.

### 5. College Placement Eligibility Checker (`College Placement Eligibility Checker.json`)
A multi-agent n8n workflow triggered by a form submission (`On form submission` → `Edit Fields`) that routes student academic data through five specialized AI agents:

1. **Read Student Details** — *Google Gemini Chat Model* + *Simple Memory*
2. **Academic Analyzer** — *DeepSeek Chat Model* + *Simple Memory* + *Calculator* + *Code Tool*
3. **Placement Criteria Matcher** — *OpenAI Chat Model* + *Simple Memory* + *Code Tool* + *MCP Client*
4. **Eligibility Verification Agent** — *Moonshot Kimi Chat Model* + *Simple Memory* + *Calculator*
5. **Placement Report Generator** — *Qwen Cloud Chat Model* + *Simple Memory* + *Code Tool*

---

## How to Import into n8n

1. Open your **n8n** instance (self-hosted or n8n Cloud).
2. Create a new workflow and open the menu (`⋮` in the top-right corner).
3. Select **Import from File** and choose any `.json` file from this repository.
4. Configure your own API credentials inside n8n for the required nodes before executing.
5. For `RAG-workflow.json`, ingest documents first using `Agentic RAG.json` so the in-memory vector store is populated.

---

## Credentials Note

These workflow exports do **not** include API keys or tokens. After importing, add your own credentials in n8n for the models and MCP servers used by each workflow (such as Google Gemini, DeepSeek, OpenAI, Moonshot Kimi, Alibaba Cloud / Qwen, and your MCP server URL/authentication).

---

## Author

- **Sujith M**
- Artificial Intelligence and Data Science
- Velalar College of Engineering and Technology, Erode
- GitHub: [@sujith-mg](https://github.com/sujith-mg)
- Learning Journal: [sujith-mg.github.io/AI-Learning-Journey](https://sujith-mg.github.io/AI-Learning-Journey/)
