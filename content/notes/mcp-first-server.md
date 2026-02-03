---
title: MCP 101: Building Your First Model Context Protocol Server
description: A practical guide to building MCP servers that let AI agents call your tools and APIs.
date: 2025-01-22
tags: [Agents, MCP, AI]
---

# MCP 101: Building Your First Model Context Protocol Server

The Model Context Protocol (MCP) lets AI agents discover and invoke your tools, databases, and APIs in a standardized way. Instead of each agent vendor implementing custom integrations, MCP defines a common interface. If you have internal APIs, databases, or workflows you want agents to use, an MCP server is the cleanest path.

## What MCP Solves

Agents need to *do* things: search docs, query databases, call APIs, run code. Without MCP, every agent framework (Claude, GPT, Llama, etc.) ships its own plugins. MCP decouples tool providers from consumers. You build one server; any MCP-enabled client can use it.

**Core concepts:**
- **Resources:** Named data the agent can read (e.g., a file, a database view)
- **Tools:** Named functions the agent can call (e.g., `search_docs`, `create_ticket`)
- **Prompts:** Pre-built prompt templates the server exposes

The agent lists available tools, picks one, sends parameters, and receives a response. Simple. The complexity is in how you implement the server.

## Your First MCP Server (Python)

The official SDK is in TypeScript, but Python support exists via community libraries. Here's a minimal Python example using `mcp`:

```python
from mcp.server import Server
from mcp.types import Tool, TextContent

server = Server("my-first-server")

@server.tool()
async def search_docs(query: str) -> str:
    """Search internal documentation for the given query."""
    # Your search logic—RAG, vector DB, or API call
    results = your_search_function(query)
    return "\n".join(results[:5])

@server.tool()
async def get_user_email(user_id: str) -> str:
    """Fetch email for a user by ID."""
    user = db.users.get(user_id)
    return user.email if user else "Not found"
```

You register tools with `@server.tool()`, add a docstring (agents use this for tool selection), and return strings. The server runs over stdio or HTTP; clients connect and call tools by name.

## Design Patterns That Work

**1. Keep tools focused.** One action per tool. `search_docs` and `create_ticket` are better than `do_everything`. Agents reason better with clear, single-purpose tools.

**2. Return structured text.** Agents consume plain text. If you return JSON, make it readable. Bullet points and clear sections beat dense JSON blobs.

**3. Handle errors gracefully.** Return a clear error message instead of raising. "User 123 not found" is more useful than a stack trace.

**4. Add rate limits and auth.** MCP servers often sit in front of internal systems. Validate inputs, enforce auth, and throttle calls. Don't expose raw DB access without safeguards.

**5. Version your tools.** When you change tool signatures or behavior, consider namespacing (`search_docs_v2`) or version headers so clients don't break unexpectedly.

## Deployment Options

- **stdio:** Server runs as a subprocess; client communicates via stdin/stdout. Good for local dev and simple setups.
- **HTTP/SSE:** Server exposes an HTTP endpoint. Better for multi-tenant and remote access. Requires CORS and auth configuration.

Most production deployments use HTTP. The client sends a JSON-RPC request; the server responds. Same tool interface, different transport.

## When to Build an MCP Server

Build one if:
- You have internal APIs or DBs you want agents to query
- You're tired of maintaining per-agent integrations
- You want a single, auditable layer between agents and your systems

Skip it if:
- Your tools are trivial (e.g., a single REST endpoint)—a simple function call might suffice
- You need real-time streaming or complex state—MCP is request/response oriented

## Next Steps

1. Install the MCP SDK for your language.
2. Implement 2–3 tools with clear docstrings.
3. Test with an MCP client (Claude Desktop, Cline, or a custom script).
4. Add auth, logging, and error handling.
5. Document your tools for your team.

MCP is still evolving, but it's already the most practical way to give AI agents access to your infrastructure. One server, many agents—that's the goal.
