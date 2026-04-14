# Persistent Skills

**A `CLAUDE.md` that gives Claude Code long-term memory.**

Static instructions tell Claude how to behave. Persistent Skills goes further — it connects Claude to an MCP memory server so it actually remembers your project conventions, architectural decisions, past mistakes, and user preferences across sessions.

Inspired by [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## The Problem

Claude Code starts every session with amnesia. It reads your `CLAUDE.md`, analyzes your codebase, and begins working. But it does not remember that last Tuesday you spent 20 minutes explaining why the auth service uses JWTs instead of sessions. It does not remember that the payments module has a race condition it hit three times. It does not remember that you prefer explicit error handling over try-catch blocks.

Static `CLAUDE.md` files solve part of this. They encode rules. But rules are not memory. Rules say "use 2-space indentation." Memory says "the user tried 4-space indentation on this project last week, encountered linting conflicts with the existing codebase, and switched back to 2-space."

**Persistent Skills bridges this gap.** It combines behavioral guidelines with a live memory layer powered by [MCP](https://modelcontextprotocol.io) — Claude stores what it learns and recalls it in future sessions.

---

## What You Get

Three files. Nothing else.

```
CLAUDE.md       ← 5 principles with memory-aware workflows
.mcp.json       ← connects Claude to your memory MCP server
.env.example    ← one URL to configure
```

### The Five Principles

| # | Principle | What it does | Memory integration |
|---|---|---|---|
| 1 | **Think Before Coding** | Surface uncertainty before writing code | Recalls past decisions before assuming |
| 2 | **Simplicity First** | Minimum code that solves the problem | Stores new conventions for consistency |
| 3 | **Surgical Changes** | Touch only what the task requires | Checks memory before modifying unfamiliar code |
| 4 | **Remember What Matters** | Persist learnings after each task | Stores gotchas, corrections, and patterns |
| 5 | **Goal-Driven Execution** | Define success criteria, then loop | Stores verification approaches for reuse |

Principles 1-3 and 5 are adapted from [Karpathy's guidelines](https://github.com/forrestchang/andrej-karpathy-skills). Principle 4 is new — it turns Claude from a stateless tool into a learning collaborator.

---

## Setup

### 1. Copy the files

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/vinkius-labs/claude-persistent-skills/main/CLAUDE.md
curl -o .mcp.json https://raw.githubusercontent.com/vinkius-labs/claude-persistent-skills/main/.mcp.json
```

### 2. Set your memory server URL

Get a memory MCP server from the [Vinkius AI Gateway](https://vinkius.com). The recommended default is [mem0-mcp](https://vinkius.com/en/apps/mem0-mcp) — purpose-built for AI agent memory.

```bash
# Create your .env
echo 'VINKIUS_MEMORY_MCP_URL=https://edge.vinkius.com/vk_live_YOUR_TOKEN/mcp' > .env
```

### 3. Start Claude Code

```bash
claude
```

Verify the connection:
```
/mcp
```

You should see the `memory` server listed as connected.

---

## Choosing a Memory Provider

The `.mcp.json` file points to a single MCP server URL. You choose which one. The [Vinkius AI Gateway](https://vinkius.com) offers **31 memory and vector database MCP servers** — swap the URL to switch providers with zero code changes.

### Recommended for Agent Memory

These MCP servers are purpose-built for AI agent memory workflows:

| Provider | Best For | Link |
|---|---|---|
| **mem0-mcp** | Persistent agent memory with intelligent extraction | [Deploy](https://vinkius.com/en/apps/mem0-mcp) |
| **context7-mcp** | Context management across sessions | [Deploy](https://vinkius.com/en/apps/context7-mcp) |
| **mem-ai-knowledge-workspace-mcp** | Knowledge workspace with smart notes | [Deploy](https://vinkius.com/en/apps/mem-ai-knowledge-workspace-mcp) |
| **langgraph-cloud-stateful-ai-agents-mcp** | Stateful agent orchestration | [Deploy](https://vinkius.com/en/apps/langgraph-cloud-stateful-ai-agents-mcp) |

### Vector Databases

If you need semantic search over stored memories:

| Provider | Best For | Link |
|---|---|---|
| **qdrant-mcp** | Open-source, production-ready | [Deploy](https://vinkius.com/en/apps/qdrant-mcp) |
| **pinecone-mcp** | Fully managed, enterprise-grade | [Deploy](https://vinkius.com/en/apps/pinecone-mcp) |
| **chroma-vector-db-mcp** | Lightweight, local-first | [Deploy](https://vinkius.com/en/apps/chroma-vector-db-mcp) |
| **weaviate-mcp** | Hybrid vector + keyword search | [Deploy](https://vinkius.com/en/apps/weaviate-mcp) |
| **milvus-open-source-vector-database-mcp** | Large-scale similarity search | [Deploy](https://vinkius.com/en/apps/milvus-open-source-vector-database-mcp) |
| **pgvector-vector-database-mcp** | PostgreSQL-native vectors | [Deploy](https://vinkius.com/en/apps/pgvector-vector-database-mcp) |
| **supabase-vector-mcp** | Full-stack with Supabase | [Deploy](https://vinkius.com/en/apps/supabase-vector-mcp) |
| **redis-vector-mcp** | Ultra-fast, in-memory | [Deploy](https://vinkius.com/en/apps/redis-vector-mcp) |
| **mongodb-atlas-vector-search-mcp** | MongoDB ecosystem | [Deploy](https://vinkius.com/en/apps/mongodb-atlas-vector-search-mcp) |
| **elasticsearch-vector-mcp** | Elastic ecosystem, production-proven | [Deploy](https://vinkius.com/en/apps/elasticsearch-vector-mcp) |
| **opensearch-vector-mcp** | AWS-compatible, open-source | [Deploy](https://vinkius.com/en/apps/opensearch-vector-mcp) |
| **lancedb-serverless-vector-db-mcp** | Serverless, zero-config | [Deploy](https://vinkius.com/en/apps/lancedb-serverless-vector-db-mcp) |
| **clickhouse-vector-search-mcp** | Analytics-oriented vector search | [Deploy](https://vinkius.com/en/apps/clickhouse-vector-search-mcp) |
| **typesense-vector-search-mcp** | Typo-tolerant semantic search | [Deploy](https://vinkius.com/en/apps/typesense-vector-search-mcp) |
| **marqo-ai-vector-search-embeddings-mcp** | End-to-end AI search | [Deploy](https://vinkius.com/en/apps/marqo-ai-vector-search-embeddings-mcp) |
| **oracle-vector-db-mcp** | Enterprise Oracle integration | [Deploy](https://vinkius.com/en/apps/oracle-vector-db-mcp) |
| **couchbase-vector-nosql-mcp** | NoSQL with vector capabilities | [Deploy](https://vinkius.com/en/apps/couchbase-vector-nosql-mcp) |
| **datastax-astra-db-vector-mcp** | Cassandra-based, managed | [Deploy](https://vinkius.com/en/apps/datastax-astra-db-vector-mcp) |
| **vertex-ai-vector-search-mcp** | Google Cloud native | [Deploy](https://vinkius.com/en/apps/vertex-ai-vector-search-mcp) |

### RAG and Knowledge Frameworks

For advanced retrieval-augmented generation:

| Provider | Best For | Link |
|---|---|---|
| **cognita-rag-framework-mcp** | RAG pipeline framework | [Deploy](https://vinkius.com/en/apps/cognita-rag-framework-mcp) |
| **llamacloud-managed-rag-parsing-mcp** | Managed document parsing and RAG | [Deploy](https://vinkius.com/en/apps/llamacloud-managed-rag-parsing-mcp) |
| **llamaindex-ai-data-framework-rag-mcp** | LlamaIndex data framework | [Deploy](https://vinkius.com/en/apps/llamaindex-ai-data-framework-rag-mcp) |
| **linkup-ai-search-rag-mcp** | AI-powered search with RAG | [Deploy](https://vinkius.com/en/apps/linkup-ai-search-rag-mcp) |
| **ragas-mcp** | RAG evaluation and testing | [Deploy](https://vinkius.com/en/apps/ragas-mcp) |

### Knowledge Management

For connecting Claude to existing knowledge bases:

| Provider | Best For | Link |
|---|---|---|
| **notion-mcp** | Notion as a knowledge layer | [Deploy](https://vinkius.com/en/apps/notion-mcp) |
| **obsidian-publish-mcp** | Obsidian vault integration | [Deploy](https://vinkius.com/en/apps/obsidian-publish-mcp) |
| **logseq-knowledge-management-mcp** | Logseq knowledge graphs | [Deploy](https://vinkius.com/en/apps/logseq-knowledge-management-mcp) |

All 31 providers are available as managed MCP servers on the [Vinkius AI Gateway](https://vinkius.com). Deploy any of them in under a minute, copy the SSE endpoint URL, and paste it into your `.env` file.

Browse the full catalog of **2,600+ production-ready MCP servers** at [vinkius.com/en/categories](https://vinkius.com/en/categories).

---

## How Memory Changes the Workflow

### Without Memory (static CLAUDE.md)

```
Session 1: "Use PostgreSQL for the database"     → Claude codes with PostgreSQL
Session 2: "Add user authentication"              → Claude asks: "What database are you using?"
Session 3: "Fix the login bug from yesterday"     → Claude: "What login bug?"
```

### With Memory (Persistent Skills)

```
Session 1: "Use PostgreSQL for the database"     → Claude codes with PostgreSQL
                                                   → stores: "Database: PostgreSQL with pgvector"

Session 2: "Add user authentication"              → recalls: "Database: PostgreSQL with pgvector"
                                                   → codes auth with correct DB, no questions

Session 3: "Fix the login bug from yesterday"     → recalls: "Bug: JWT expiry not checked in middleware"
                                                   → goes straight to the fix
```

---

## How to Know It's Working

These signals indicate Persistent Skills is active:

- Claude recalls project context without you repeating it
- Fewer "what database are you using?" questions across sessions
- Corrections you make once are never needed again
- Architecture decisions from past sessions are respected
- Diffs contain only requested changes — no drive-by refactoring
- Code is simple the first time — no unnecessary abstractions

---

## Merging with Your Existing CLAUDE.md

If you already have a project `CLAUDE.md`, append Persistent Skills to it:

```bash
echo "" >> CLAUDE.md
curl -s https://raw.githubusercontent.com/vinkius-labs/claude-persistent-skills/main/CLAUDE.md >> CLAUDE.md
```

Your project-specific rules remain intact. Persistent Skills adds the memory-aware workflow on top.

---

## FAQ

### What is MCP?

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard for connecting AI systems to external tools and data sources. It is supported by Claude Code, Cursor, and other AI coding tools.

### What is the Vinkius AI Gateway?

A managed registry of **2,600+ production-ready MCP servers** that provide AI agents with access to databases, APIs, developer tools, and more. Deploy any MCP server in under a minute. See [vinkius.com](https://vinkius.com).

### Do I need a paid plan?

Vinkius offers free-tier MCP servers. Check the specific provider for limits.

### Does this work with Cursor, Windsurf, or other editors?

The `CLAUDE.md` behavioral guidelines work with any AI coding assistant. The `.mcp.json` configuration is specific to Claude Code. For other editors, configure the MCP server URL according to their documentation.

### Can I use multiple memory servers?

Yes. Add additional entries to `.mcp.json`:

```json
{
  "mcpServers": {
    "memory": { "url": "${VINKIUS_MEMORY_MCP_URL}" },
    "knowledge": { "url": "${VINKIUS_KNOWLEDGE_MCP_URL}" }
  }
}
```

---

## License

MIT — see [LICENSE](LICENSE).

---

Built by [Vinkius Labs](https://vinkius.com). Memory infrastructure powered by the [Vinkius AI Gateway](https://vinkius.com).
