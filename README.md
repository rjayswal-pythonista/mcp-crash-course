# MCP Crash Course — Model Context Protocol 🚀

> **A hands-on, project-based repository for mastering the Model Context Protocol (MCP) — from fundamentals to advanced integrations**

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-Latest-8B5CF6?style=flat-square)](https://modelcontextprotocol.io)
[![FastMCP](https://img.shields.io/badge/FastMCP-2.0-FF6B6B?style=flat-square)](https://github.com/jlowin/fastmcp)

---

## 🧠 About This Repository

This repository provides a complete, hands-on exploration of the **Model Context Protocol (MCP)** — the open standard that connects AI agents and LLM applications to external tools, APIs, and data sources.

Each `project/*` branch covers a specific MCP concept or integration pattern. Commits within each branch are ordered chronologically — follow them one by one to build up your understanding from the ground up.

---

## 💡 What is MCP?

The **Model Context Protocol** is an open protocol that enables seamless integration between LLM-powered applications and external tools/data sources. It provides a standardized way to:

- Expose tools and resources to AI agents
- Stream real-time data via Server-Sent Events (SSE)
- Containerize and deploy MCP servers with Docker
- Build reusable, composable AI tooling

---

## 🚀 Projects

| Branch | Topic | Description |
|--------|-------|-------------|
| `project/sse` | 📡 Server-Sent Events | Implement real-time streaming MCP servers using SSE transport |
| `project/langchain-mcp-adapters` | 🔗 LangChain Integration | Integrate MCP tools directly into LangChain agent pipelines |
| `project/docker-mcp` | 🐳 Docker MCP | Containerize and deploy MCP servers using Docker |
| `project/prompts` | 💬 MCP Prompts | Implement reusable prompt templates with FastMCP 2.0 |
| `project/resources` | 📦 MCP Resources | Expose structured data resources to LLM clients |
| `project/fastmcp` | ⚡ FastMCP | Build MCP servers rapidly with the FastMCP framework |

---

## 📚 What You'll Learn

- Core MCP architecture — servers, clients, tools, resources, prompts
- SSE transport for real-time AI data streaming
- Integrating MCP with LangChain and LangGraph agents
- Containerizing MCP servers with Docker for production deployment
- Building reusable prompt templates with FastMCP 2.0
- Exposing structured data resources to LLM applications

---

## ⚡ Quick Start

### Prerequisites

- Python 3.10+
- `uv` (fast Python package manager)
- Claude Desktop or any MCP-compatible client
- Docker (for `project/docker-mcp`)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/rjayswal-pythonista/mcp-crash-course
cd mcp-crash-course

# 2. Checkout the topic branch you want to explore
git checkout project/sse        # for SSE transport
git checkout project/docker-mcp # for Docker containerization

# 3. Install dependencies
uv sync

# 4. Configure environment
cp .env.example .env
# Add your API keys

# 5. Run
uv run python main.py
```

### Navigate Lessons

```bash
git log --oneline --reverse    # see all commits in order
git checkout <commit_hash>     # jump to any specific lesson
```

---

## 🗂️ Tech Stack

| Layer | Tools |
|-------|-------|
| **Protocol** | Model Context Protocol (MCP) |
| **MCP Framework** | FastMCP 2.0 |
| **LLM Integration** | LangChain MCP Adapters |
| **Transport** | SSE (Server-Sent Events), stdio |
| **Containerization** | Docker |
| **Client** | Claude Desktop, custom MCP clients |
| **Language** | Python 3.10+ |

---

## 🏗️ Repository Structure

```
mcp-crash-course/
├── main.py              # Entry point for each project branch
├── pyproject.toml       # Dependencies (uv/pip)
├── .env.example         # Environment variable template
└── static/              # Static assets (demo GIFs, images)
```

Each `project/*` branch is fully self-contained.

---

## 🤝 Contributing

1. Fork the repository
2. Create a branch following the naming convention: `project/your-mcp-feature`
3. Commit changes — each commit should represent a logical learning step
4. Open a Pull Request against `main`

---

## 📄 License

Licensed under the [Apache License 2.0](LICENSE).

---

<div align="center">

**Built with ❤️ by [Roshan Jayswal](https://github.com/rjayswal-pythonista)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roshan-jayswal-ab4aa382/)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=flat-square&logo=googlechrome&logoColor=white)](https://roshanjayswal-github-io.vercel.app)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:roshanjayswal15@gmail.com)

</div>
