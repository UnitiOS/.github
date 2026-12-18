<div align="center">

# Project Uniti

**An open, AI-native operating system for organisations**

[**Vision**](https://unitios.github.io/uniti-site/) | [**Context**](https://github.com/UnitiOS/uniti-context) | [**Architecture**](https://github.com/UnitiOS/uniti-context/blob/main/01-architecture.md) | [**Standard**](https://github.com/UnitiOS/uniti-standard) | [**Specification**](https://github.com/UnitiOS/uniti-os-spec) | [**Build progress**](https://github.com/UnitiOS/uniti-os#progress)

</div>

---

**Uniti** is an open, AI-native operating system for organisations. **Project Uniti** is the collective effort to build it together, as a commons owned by no one. Why we are building it, and the future it serves: **[read the vision →](https://unitios.github.io/uniti-site/)**

## What it is

At its core is a **graph of meaning**: an organisation's facts, concepts, relationships, rules and permissions, connected and written once in one open standard. A **kernel** keeps every fact, only ever adding. **Gates** check every fact coming in, every change to meaning and every answer going out. **AI agents** connect through MCP, grounded in the graph: they draft and propose, and people approve.

It is designed to enable organisational intelligence, intelligent collaboration and coordination, modules anyone can build and swap, and organisations that work together as a network. **[What each capability is, and when it is planned →](https://github.com/UnitiOS/uniti-context/blob/main/02-capabilities.md)**

```text
    ┌──────────────────────────────────────────────────────────────┐
    │  DOORS     Web shell · MCP for AI agents · API               │
    ├──────────────────────────────────────────────────────────────┤
    │  GATES     Facts in · changes to meaning · answers out       │
    ├──────────────────────────────────────────────────────────────┤
    │  GRAPH     Meaning: concepts, relationships, rules, modules  │
    │            Memory: facts, connected, and only ever added     │
    ├──────────────────────────────────────────────────────────────┤
    │  STANDARD  One open language, shared by every organisation   │
    └──────────────────────────────────────────────────────────────┘
```

## Repositories

| Repository | What it holds |
|---|---|
| **[uniti-context](https://github.com/UnitiOS/uniti-context)** | Start here: the architecture in plain words, design principles, vocabulary, status. Written for builders and AI agents |
| **[uniti-standard](https://github.com/UnitiOS/uniti-standard)** | The Uniti Standard: how an organisation's facts and logic are written down |
| **[uniti-os-spec](https://github.com/UnitiOS/uniti-os-spec)** | What Uniti OS v1 does, component by component |
| **[uniti-os](https://github.com/UnitiOS/uniti-os)** | The implementation, in Rust |

## Status

| Part | Where it stands |
|---|---|
| **Uniti Standard** | v0.1.0 locked: 221 rules, 188 machine-checked examples |
| **Uniti OS v1 specification** | Closed 11 Dec 2026 |
| **UnitiOS Base** | Being built: Stage 1 (memory) under way · [progress](https://github.com/UnitiOS/uniti-os#progress) |
| **CommunityOS** | Where Uniti will be built together. Expected Q2 2027 |

## Get involved

Contributions open with CommunityOS. Until then, read the Standard and the specification, point your own AI at these repositories (agents: start with [`uniti-context/AGENTS.md`](https://github.com/UnitiOS/uniti-context/blob/main/AGENTS.md)), and send questions or critique to hello@projectuniti.org. [Sign up for updates →](https://unitios.github.io/uniti-site/build-with-us.html)
