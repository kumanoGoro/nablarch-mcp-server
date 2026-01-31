# Nablarch MCP Server - Architecture

## Overview

This document describes the architecture of the Nablarch MCP Server, which provides
Nablarch framework knowledge to AI coding assistants via the Model Context Protocol (MCP).

## Architecture Diagram

```
┌──────────────────────────────────────────────┐
│           AI Coding Tools                     │
│  (Claude Code / Copilot / Cursor / VS Code)  │
│  ┌────────────────────────────────────────┐  │
│  │              MCP Client                │  │
│  └──────────────────┬─────────────────────┘  │
└─────────────────────┼────────────────────────┘
                      │ JSON-RPC 2.0
                      │ (STDIO / Streamable HTTP)
┌─────────────────────▼────────────────────────┐
│          Nablarch MCP Server                  │
│                                               │
│  ┌────────┐  ┌──────────┐  ┌────────┐       │
│  │ Tools  │  │ Resources│  │ Prompts│       │
│  └───┬────┘  └────┬─────┘  └───┬────┘       │
│      │            │            │             │
│  ┌───▼────────────▼────────────▼──────────┐  │
│  │        Knowledge Base                  │  │
│  │  ┌──────┐ ┌──────┐ ┌──────────┐      │  │
│  │  │ API  │ │Handler│ │  Code    │      │  │
│  │  │ Docs │ │Queue │ │ Template │      │  │
│  │  └──────┘ └──────┘ └──────────┘      │  │
│  └────────────────────────────────────────┘  │
└───────────────────────────────────────────────┘
```

## Components

### Tools (MCP Tools)

Tools are functions that AI models can call to perform actions.

| Tool | Description |
|---|---|
| `search_api` | Search Nablarch API documentation |
| `validate_handler_queue` | Validate handler queue XML configuration |

### Resources (MCP Resources)

Resources provide read-only access to Nablarch knowledge.

| Resource URI | Description |
|---|---|
| `nablarch://api/{module}/{class}` | API Javadoc reference |
| `nablarch://handler/{type}` | Handler specifications by app type |

### Knowledge Base

The Knowledge Base stores Nablarch framework knowledge:

- **handler-catalog.yaml**: Standard handler queue configurations for each application type
- **api-patterns.yaml**: Common API usage patterns and code examples

## Technology Stack

| Component | Technology | Rationale |
|---|---|---|
| Language | Java 17+ | Consistency with Nablarch |
| Framework | Spring Boot 3.x | MCP Boot Starter support |
| MCP SDK | MCP Java SDK 0.17.x | Official SDK, Spring AI integration |
| Transport | STDIO (Phase 1) | Local development with Claude Code |
| Build | Gradle (Kotlin DSL) | Modern build system |
| Test | JUnit 5 | Standard Java testing |

## Phases

- **Phase 1 (Current)**: MVP with STDIO transport, basic tools and resources
- **Phase 2**: Code generation tools, prompts, and pattern resources
- **Phase 3**: Streamable HTTP transport, authentication, containerization
- **Phase 4**: IDE integration, dynamic version tracking, plugin system
