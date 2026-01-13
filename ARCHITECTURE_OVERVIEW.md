# OpenCode Architecture Overview

Welcome to the OpenCode team! This document provides a comprehensive overview of the codebase architecture, design decisions, and core concepts.

## Table of Contents
1. [High-Level Overview](#high-level-overview)
2. [System Architecture Diagram](#system-architecture-diagram)
3. [Monorepo Structure](#monorepo-structure)
4. [Core Components](#core-components)
5. [Data Flow](#data-flow)
6. [Key Design Decisions](#key-design-decisions)
7. [Technology Stack](#technology-stack)

---

## High-Level Overview

OpenCode is an **AI-powered coding assistant** that runs as a CLI tool, web app, or desktop application. It provides an intelligent agent that can read, write, and execute code while interacting with multiple LLM providers.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              USER INTERFACES                                 │
├─────────────────┬─────────────────┬─────────────────┬───────────────────────┤
│   CLI (TUI)     │    Web App      │  Desktop App    │   VS Code Extension   │
│  (Terminal UI)  │   (Solid.js)    │    (Tauri)      │                       │
└────────┬────────┴────────┬────────┴────────┬────────┴───────────┬───────────┘
         │                 │                 │                     │
         └─────────────────┴────────┬────────┴─────────────────────┘
                                    │
                          ┌─────────▼─────────┐
                          │   HTTP Server     │
                          │     (Hono)        │
                          │  REST + WebSocket │
                          └─────────┬─────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────┐
         │                          │                          │
┌────────▼────────┐      ┌──────────▼──────────┐    ┌─────────▼─────────┐
│  Session Layer  │      │    Agent System     │    │   Tool Registry   │
│                 │      │                     │    │                   │
│ • Messages      │◄────►│ • build (full)      │◄──►│ • bash, edit      │
│ • State         │      │ • plan (read-only)  │    │ • read, write     │
│ • Persistence   │      │ • general (tasks)   │    │ • glob, grep      │
└────────┬────────┘      └──────────┬──────────┘    │ • websearch       │
         │                          │               │ • MCP tools       │
         │               ┌──────────▼──────────┐    └─────────┬─────────┘
         │               │   LLM Providers     │              │
         │               │                     │              │
         │               │ • Anthropic         │              │
         │               │ • OpenAI            │              │
         │               │ • Google            │              │
         │               │ • Azure/Bedrock     │              │
         │               │ • 15+ more...       │              │
         │               └─────────────────────┘              │
         │                                                    │
         └────────────────────────┬───────────────────────────┘
                                  │
                       ┌──────────▼──────────┐
                       │   Storage Layer     │
                       │  (File-based)       │
                       │                     │
                       │ • Sessions          │
                       │ • Projects          │
                       │ • Config            │
                       └─────────────────────┘
```

---

## System Architecture Diagram

### Request Flow Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                   │
│  │   User       │    │   Web UI     │    │  Desktop     │                   │
│  │   (stdin)    │    │  (Browser)   │    │  (Tauri)     │                   │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘                   │
│         │                   │                   │                           │
│         │              WebSocket            WebSocket                       │
│         │                   │                   │                           │
│         └───────────────────┼───────────────────┘                           │
│                             │                                               │
│                    ┌────────▼────────┐                                      │
│                    │   API Server    │                                      │
│                    │    (Hono)       │                                      │
│                    │                 │                                      │
│                    │ /session/*      │     ┌─────────────────┐              │
│                    │ /message/*      │────►│   Event Bus     │              │
│                    │ /project/*      │     │  (Pub/Sub)      │              │
│                    │ /events (SSE)   │◄────│                 │              │
│                    └────────┬────────┘     └─────────────────┘              │
│                             │                                               │
│         ┌───────────────────┼───────────────────┐                           │
│         │                   │                   │                           │
│  ┌──────▼──────┐    ┌───────▼───────┐   ┌──────▼──────┐                     │
│  │  Session    │    │    Agent      │   │ Permission  │                     │
│  │  Manager    │    │   Executor    │   │  Manager    │                     │
│  │             │    │               │   │             │                     │
│  │ • create    │    │ • run()       │   │ • check()   │                     │
│  │ • resume    │    │ • tools[]     │   │ • grant()   │                     │
│  │ • compact   │    │ • prompts[]   │   │ • deny()    │                     │
│  └─────────────┘    └───────┬───────┘   └─────────────┘                     │
│                             │                                               │
│                    ┌────────▼────────┐                                      │
│                    │  Tool Registry  │                                      │
│                    │                 │                                      │
│                    │  Built-in:      │     ┌─────────────────┐              │
│                    │  • bash         │     │   MCP Servers   │              │
│                    │  • edit/write   │◄───►│  (External)     │              │
│                    │  • read/glob    │     │                 │              │
│                    │  • websearch    │     │ • Custom tools  │              │
│                    │  • task         │     │ • Resources     │              │
│                    └────────┬────────┘     └─────────────────┘              │
│                             │                                               │
│                    ┌────────▼────────┐                                      │
│                    │  LLM Provider   │                                      │
│                    │  Abstraction    │                                      │
│                    │                 │                                      │
│                    │ ┌─────────────┐ │                                      │
│                    │ │ Anthropic   │ │                                      │
│                    │ │ OpenAI      │ │                                      │
│                    │ │ Google      │ │                                      │
│                    │ │ Azure       │ │                                      │
│                    │ │ Bedrock     │ │                                      │
│                    │ │ ...15+ more │ │                                      │
│                    │ └─────────────┘ │                                      │
│                    └─────────────────┘                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Monorepo Structure

```
opencode/
│
├── packages/
│   │
│   ├── opencode/          ◄─── CORE ENGINE (Main package)
│   │   ├── src/
│   │   │   ├── agent/          # Agent system (build, plan, general)
│   │   │   ├── cli/cmd/        # CLI commands (run, serve, auth...)
│   │   │   ├── server/         # HTTP server (Hono)
│   │   │   ├── session/        # Session management
│   │   │   ├── tool/           # Tool implementations
│   │   │   ├── provider/       # LLM provider abstraction
│   │   │   ├── permission/     # Permission system
│   │   │   ├── mcp/            # Model Context Protocol
│   │   │   ├── storage/        # Persistence layer
│   │   │   ├── bus/            # Event bus
│   │   │   ├── config/         # Configuration
│   │   │   ├── lsp/            # Language Server Protocol
│   │   │   ├── file/           # File operations
│   │   │   ├── worktree/       # Git worktree handling
│   │   │   └── index.ts        # Entry point
│   │   └── script/             # Build scripts
│   │
│   ├── app/               ◄─── WEB APPLICATION (Solid.js)
│   │   ├── src/
│   │   │   ├── pages/          # Page components
│   │   │   ├── components/     # UI components
│   │   │   ├── context/        # React-like contexts
│   │   │   ├── hooks/          # Custom hooks
│   │   │   └── app.tsx         # Root component
│   │   └── index.html
│   │
│   ├── desktop/           ◄─── DESKTOP APP (Tauri wrapper)
│   │   ├── src-tauri/          # Rust backend
│   │   └── src/                # Desktop-specific UI
│   │
│   ├── ui/                ◄─── SHARED UI LIBRARY
│   │   ├── src/
│   │   │   ├── components/     # Reusable components
│   │   │   ├── theme/          # Theme system
│   │   │   └── styles/         # Tailwind styles
│   │   └── package.json
│   │
│   ├── sdk/js/            ◄─── JAVASCRIPT SDK
│   │   └── src/
│   │       └── client.ts       # Generated API client
│   │
│   ├── plugin/            ◄─── PLUGIN SDK
│   │   └── src/                # Plugin development kit
│   │
│   ├── console/           ◄─── CONSOLE/DASHBOARD
│   │   ├── app/                # Console application
│   │   ├── core/               # Core logic
│   │   └── function/           # Serverless functions
│   │
│   ├── web/               ◄─── MARKETING WEBSITE (Astro)
│   │
│   ├── extensions/        ◄─── IDE EXTENSIONS
│   │   └── vscode/             # VS Code extension
│   │
│   └── docs/              ◄─── DOCUMENTATION
│
├── script/                     # Monorepo scripts
├── turbo.json                  # Turborepo config
├── bun.lock                    # Bun lockfile
└── package.json                # Root package.json
```

---

## Core Components

### Agent System Architecture

```
                        ┌─────────────────────────────────────┐
                        │           AGENT SYSTEM              │
                        └─────────────────────────────────────┘
                                         │
            ┌────────────────────────────┼────────────────────────────┐
            │                            │                            │
            ▼                            ▼                            ▼
   ┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
   │   BUILD Agent   │         │   PLAN Agent    │         │  GENERAL Agent  │
   │                 │         │                 │         │                 │
   │ • Full access   │         │ • Read-only     │         │ • Multi-step    │
   │ • All tools     │         │ • Analysis      │         │ • Task executor │
   │ • Code changes  │         │ • No writes     │         │ • Sub-tasks     │
   └────────┬────────┘         └────────┬────────┘         └────────┬────────┘
            │                            │                            │
            └────────────────────────────┼────────────────────────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │   Agent.run()       │
                              │                     │
                              │ • System prompt     │
                              │ • Tool set          │
                              │ • Permission rules  │
                              │ • Model config      │
                              └──────────┬──────────┘
                                         │
                     ┌───────────────────┴───────────────────┐
                     │                                       │
                     ▼                                       ▼
          ┌─────────────────────┐               ┌─────────────────────┐
          │   LLM Generation    │               │   Tool Execution    │
          │                     │               │                     │
          │ • Stream response   │◄─────────────►│ • Validate schema   │
          │ • Parse tool calls  │               │ • Check permissions │
          │ • Handle errors     │               │ • Execute & return  │
          └─────────────────────┘               └─────────────────────┘
```

### Session Lifecycle

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         SESSION LIFECYCLE                                 │
└──────────────────────────────────────────────────────────────────────────┘

 ┌─────────┐      ┌─────────┐      ┌─────────┐      ┌─────────┐
 │  NEW    │─────►│ ACTIVE  │─────►│ PAUSED  │─────►│COMPLETED│
 └─────────┘      └─────────┘      └─────────┘      └─────────┘
      │                │                │
      │                │                │
      ▼                ▼                ▼
 Session.create() Session.run()  Session.resume()

 ┌─────────────────────────────────────────────────────────────────────────┐
 │                                                                         │
 │   SESSION STATE                                                         │
 │   ─────────────                                                         │
 │                                                                         │
 │   {                                                                     │
 │     id: "session_abc123",                                               │
 │     title: "Fix auth bug",                                              │
 │     messages: [                                                         │
 │       { role: "user", content: "..." },                                 │
 │       { role: "assistant", content: "...", toolCalls: [...] }           │
 │     ],                                                                  │
 │     metadata: {                                                         │
 │       model: "claude-3-5-sonnet",                                       │
 │       tokens: { input: 1234, output: 567 },                             │
 │       time: { created: ..., updated: ... }                              │
 │     }                                                                   │
 │   }                                                                     │
 │                                                                         │
 └─────────────────────────────────────────────────────────────────────────┘

                        ┌─────────────────┐
                        │   COMPACTION    │
                        │                 │
 Long sessions ────────►│ • Summarize     │────────► Shorter context
                        │ • Preserve key  │
                        │ • Reduce tokens │
                        └─────────────────┘
```

### Tool Registry Pattern

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          TOOL REGISTRY                                    │
└──────────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────────┐
                    │    ToolRegistry         │
                    │                         │
                    │  .tools(provider, agent)│
                    │  .execute(name, args)   │
                    └───────────┬─────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐      ┌───────────────┐      ┌───────────────┐
│  BUILT-IN     │      │  MCP TOOLS    │      │  CUSTOM       │
│  TOOLS        │      │               │      │  TOOLS        │
│               │      │  From MCP     │      │               │
│  • bash       │      │  servers      │      │  From config  │
│  • edit       │      │  defined in   │      │  or plugins   │
│  • read       │      │  config       │      │               │
│  • write      │      │               │      │               │
│  • glob       │      │  ┌─────────┐  │      │               │
│  • grep       │      │  │ Server1 │  │      │               │
│  • websearch  │      │  │ Server2 │  │      │               │
│  • webfetch   │      │  │ ...     │  │      │               │
│  • task       │      │  └─────────┘  │      │               │
│  • todo       │      │               │      │               │
│  • batch      │      │               │      │               │
└───────────────┘      └───────────────┘      └───────────────┘

                    TOOL EXECUTION FLOW
                    ───────────────────

    ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
    │  Parse   │────►│ Validate │────►│ Check    │────►│ Execute  │
    │  Call    │     │ Schema   │     │ Perms    │     │ Tool     │
    └──────────┘     └──────────┘     └──────────┘     └──────────┘
                                            │
                                            ▼
                                    ┌──────────────┐
                                    │ Permission   │
                                    │ Dialog       │
                                    │              │
                                    │ Allow/Deny?  │
                                    └──────────────┘
```

---

## Data Flow

### Message Processing Pipeline

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    MESSAGE PROCESSING PIPELINE                            │
└──────────────────────────────────────────────────────────────────────────┘

  USER INPUT                                                    OUTPUT
      │                                                            ▲
      ▼                                                            │
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│          │    │          │    │          │    │          │    │          │
│  Parse   │───►│  Build   │───►│   LLM    │───►│  Parse   │───►│ Execute  │
│  Input   │    │  Context │    │  Call    │    │ Response │    │  Tools   │
│          │    │          │    │          │    │          │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
                     │                               │               │
                     ▼                               ▼               │
              ┌──────────────┐              ┌──────────────┐         │
              │ • Session    │              │ • Text       │         │
              │ • History    │              │ • Tool calls │         │
              │ • System     │              │ • Metadata   │         │
              │   prompt     │              │              │         │
              └──────────────┘              └──────────────┘         │
                                                                     │
                            ┌────────────────────────────────────────┘
                            │
                            ▼
              ┌─────────────────────────────┐
              │      TOOL LOOP              │
              │                             │
              │  while (hasToolCalls) {     │
              │    results = execute(tools) │
              │    response = llm(results)  │
              │  }                          │
              │                             │
              └─────────────────────────────┘
```

### Event Bus System

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         EVENT BUS SYSTEM                                  │
└──────────────────────────────────────────────────────────────────────────┘

  PUBLISHERS                    EVENT BUS                    SUBSCRIBERS
  ──────────                    ─────────                    ───────────

┌──────────────┐                                          ┌──────────────┐
│   Session    │────┐                              ┌─────►│   Web UI     │
│   Manager    │    │                              │      │              │
└──────────────┘    │      ┌────────────────┐      │      └──────────────┘
                    │      │                │      │
┌──────────────┐    ├─────►│   Event Bus   │──────┤      ┌──────────────┐
│   Agent      │────┤      │               │      ├─────►│   TUI        │
│   Executor   │    │      │  • publish()  │      │      │              │
└──────────────┘    │      │  • subscribe()│      │      └──────────────┘
                    │      │  • filter()   │      │
┌──────────────┐    │      │               │      │      ┌──────────────┐
│   Tool       │────┤      └────────────────┘      ├─────►│   Storage    │
│   Executor   │    │                              │      │              │
└──────────────┘    │                              │      └──────────────┘
                    │                              │
┌──────────────┐    │                              │      ┌──────────────┐
│   Permission │────┘                              └─────►│   Logging    │
│   Manager    │                                          │              │
└──────────────┘                                          └──────────────┘

  EVENT TYPES
  ───────────

  • session.created    • message.created    • tool.started
  • session.updated    • message.updated    • tool.completed
  • session.deleted    • message.deleted    • tool.failed
  • project.changed    • permission.asked   • error.occurred
```

---

## Key Design Decisions

### 1. Instance-Based Context Isolation

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    INSTANCE PATTERN                                       │
└──────────────────────────────────────────────────────────────────────────┘

  WHY: Each project directory needs isolated state to prevent leakage

  ┌─────────────────────────────────────────────────────────────────────┐
  │                                                                     │
  │   Instance.provide({                                                │
  │     directory: "/path/to/project",                                  │
  │     fn: async () => {                                               │
  │       // All state is scoped to this directory                      │
  │       const session = Session.get()  // Gets project's session      │
  │       const config = Config.get()    // Gets project's config       │
  │     }                                                               │
  │   })                                                                │
  │                                                                     │
  └─────────────────────────────────────────────────────────────────────┘

  BENEFITS:
  ✓ Projects don't interfere with each other
  ✓ State cleanup on disposal
  ✓ Enables concurrent project handling
  ✓ Clear ownership boundaries
```

### 2. Hierarchical Permission System

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    PERMISSION HIERARCHY                                   │
└──────────────────────────────────────────────────────────────────────────┘

  PERMISSION LEVELS:
  ─────────────────

    allow ──► Action proceeds without prompt
    ask   ──► User must approve each occurrence
    deny  ──► Action is blocked

  PATTERN MATCHING:
  ─────────────────

    {
      "*": "allow",                    // Default: allow all
      "read": {
        "*.env": "ask",                // Ask before reading .env files
        "**/secrets/**": "deny"        // Never read secrets
      },
      "bash": {
        "rm -rf": "deny",              // Block dangerous commands
        "git push --force": "ask"      // Ask for force push
      },
      "external_directory": "deny"     // No access outside project
    }

  AGENT-SPECIFIC RULES:
  ────────────────────

    BUILD agent  ──► Full permissions (with safeguards)
    PLAN agent   ──► Read-only permissions
    GENERAL      ──► Configurable per-task
```

### 3. Provider-Agnostic LLM Layer

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    PROVIDER ABSTRACTION                                   │
└──────────────────────────────────────────────────────────────────────────┘

  WHY: Support any LLM without code changes

                         ┌─────────────────┐
                         │  Application    │
                         │     Code        │
                         └────────┬────────┘
                                  │
                                  ▼
                         ┌─────────────────┐
                         │   Provider      │
                         │   Interface     │
                         └────────┬────────┘
                                  │
       ┌──────────────────────────┼──────────────────────────┐
       │                          │                          │
       ▼                          ▼                          ▼
  ┌─────────┐              ┌─────────┐              ┌─────────┐
  │Anthropic│              │ OpenAI  │              │ Google  │
  └─────────┘              └─────────┘              └─────────┘
       │                          │                          │
       └──────────────────────────┼──────────────────────────┘
                                  │
  SUPPORTED: Anthropic, OpenAI, Google, Azure, Bedrock, Groq,
             Mistral, Cohere, Cerebras, XAI, OpenRouter, and 10+ more
```

### 4. Configuration Cascading

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    CONFIG PRECEDENCE                                      │
└──────────────────────────────────────────────────────────────────────────┘

  HIGHEST PRIORITY ────────────────────────────────► LOWEST PRIORITY

  ┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
  │  INLINE    │    │  PROJECT   │    │   USER     │    │  REMOTE    │
  │  (env var) │───►│  (local)   │───►│  (global)  │───►│ (org def)  │
  │            │    │            │    │            │    │            │
  │ OPENCODE_  │    │ opencode.  │    │ ~/.config/ │    │ .well-     │
  │ CONFIG_    │    │ jsonc      │    │ opencode/  │    │ known/     │
  │ CONTENT    │    │            │    │ config     │    │ opencode   │
  └────────────┘    └────────────┘    └────────────┘    └────────────┘

  MERGE STRATEGY: Deep merge with override
```

### 5. Client-Server Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    CLIENT-SERVER SPLIT                                    │
└──────────────────────────────────────────────────────────────────────────┘

  WHY: Multiple frontends can share the same engine

     ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
     │   TUI   │     │   Web   │     │ Desktop │     │   API   │
     │ Client  │     │ Client  │     │ Client  │     │ Client  │
     └────┬────┘     └────┬────┘     └────┬────┘     └────┬────┘
          │               │               │               │
          └───────────────┴───────┬───────┴───────────────┘
                                  │
                           WebSocket / REST
                                  │
                          ┌───────▼───────┐
                          │               │
                          │  OpenCode     │
                          │  Server       │
                          │               │
                          │  (Single      │
                          │   source of   │
                          │   truth)      │
                          │               │
                          └───────────────┘

  BENEFITS:
  ✓ Consistent behavior across UIs
  ✓ State shared between clients
  ✓ Real-time sync via events
  ✓ Headless operation possible
```

---

## Technology Stack

```
┌──────────────────────────────────────────────────────────────────────────┐
│                       TECHNOLOGY STACK                                    │
└──────────────────────────────────────────────────────────────────────────┘

  RUNTIME & TOOLING
  ─────────────────
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Bun 1.3+        │  Runtime, package manager, bundler                │
  │  TypeScript 5.8  │  Type-safe JavaScript                             │
  │  Turborepo       │  Monorepo build orchestration                     │
  │  Vite            │  Frontend build tool                              │
  └─────────────────────────────────────────────────────────────────────┘

  FRONTEND
  ────────
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Solid.js 1.9    │  Reactive UI library (like React, but faster)    │
  │  Tailwind CSS 4  │  Utility-first CSS                               │
  │  Kobalte         │  Accessible UI primitives                        │
  │  OpenTUI         │  Terminal UI framework                           │
  └─────────────────────────────────────────────────────────────────────┘

  BACKEND
  ───────
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Hono 4.10       │  Lightweight HTTP server                         │
  │  Vercel AI SDK   │  LLM provider abstraction                        │
  │  Zod 4.1         │  Schema validation                               │
  │  Remeda          │  Functional utilities                            │
  └─────────────────────────────────────────────────────────────────────┘

  DESKTOP
  ───────
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Tauri           │  Native desktop wrapper (Rust + WebView)         │
  └─────────────────────────────────────────────────────────────────────┘

  PROTOCOLS
  ─────────
  ┌─────────────────────────────────────────────────────────────────────┐
  │  MCP             │  Model Context Protocol (tool/resource sharing)  │
  │  ACP             │  Agent Communication Protocol                    │
  │  LSP             │  Language Server Protocol (code intelligence)    │
  └─────────────────────────────────────────────────────────────────────┘
```

---

## Getting Started

### Development Setup

```bash
# Install dependencies
bun install

# Start development mode (server + TUI)
bun dev <project-directory>

# Start web app only
bun run --cwd packages/app dev

# Build standalone binary
./packages/opencode/script/build.ts --single

# Regenerate SDK after API changes
./script/generate.ts
```

### Key Files to Explore

| File | Purpose |
|------|---------|
| `packages/opencode/src/index.ts` | CLI entry point |
| `packages/opencode/src/server/server.ts` | HTTP server & API routes |
| `packages/opencode/src/session/processor.ts` | Message/LLM interaction |
| `packages/opencode/src/agent/agent.ts` | Agent configuration |
| `packages/opencode/src/tool/registry.ts` | Tool management |
| `packages/app/src/app.tsx` | Web UI root component |
| `packages/opencode/src/permission/next.ts` | Permission system |

---

*Welcome to the team! Feel free to ask questions as you explore the codebase.*
