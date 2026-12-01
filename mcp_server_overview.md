# Model Context Protocol (MCP) Server Overview

An **MCP (Model Context Protocol) server** is a lightweight backend program that exposes local data, databases, or external APIs to an AI model using a standardized protocol. 

Think of it as a **USB-C port for AI**: instead of writing custom glue code for every tool an LLM needs to interact with, the MCP server translates the tool's capabilities into a universal format that any MCP-compatible AI host (such as VS Code side agents, Open WebUI, or Claude Desktop) can understand.

---

## 1. Main Purpose

By default, a Large Language Model (LLM) is isolated—it can only process text inside its prompt window and cannot read local files, query a MySQL database, or fetch live web pages on its own. The main purpose of an MCP server is to **safely bridge the gap between the AI model and external context or actions** using JSON-RPC.

An MCP server exposes three core primitives to the AI:

* **Tools:** Executable functions the model can call (e.g., `run_sql_query`, `write_file`, `search_web`).
* **Resources:** Read-only data streams the model can inspect (e.g., local log files, database schemas, or documentation).
* **Prompts:** Pre-built instruction templates tailored to specific workflows on that server.

---

## 2. Why It Is Used

* **Plug-and-Play Tool Integration:** You can attach pre-built MCP servers (for SQLite, local filesystems, Git, or web search) directly to an AI client without writing custom function-calling wrappers from scratch.
* **Local-First Privacy and Control:** When running local models (such as via Ollama), MCP servers run locally on your machine via `stdio` or local HTTP/SSE. Your files and database credentials stay on your system rather than passing through third-party cloud middleware.
* **Granular Security Boundaries:** You control exactly which directories, database tables, or API permissions a specific MCP server can access, preventing an agent from touching unrelated parts of your operating system.

---

## 3. Why It Is Important

Before MCP, connecting $M$ AI models to $N$ different tools required building and maintaining $M \times N$ custom integrations. Every time an API or model framework changed, the tool wrappers broke.

| Aspect | Traditional Function Calling | MCP Architecture |
| :--- | :--- | :--- |
| **Integration Effort** | Custom glue code per app and model | Write once, reuse across any MCP host |
| **Maintenance** | Tightly coupled to specific app code | Decoupled standalone server process |
| **Portability** | Locked to one agent framework | Works across IDEs, chat UIs, and CLI agents |

MCP reduces that integration complexity from $M \times N$ down to $M + N$: you build **one** MCP server for a service (like your local filesystem or a REST API), and every compatible AI interface can immediately discover and use its tools.