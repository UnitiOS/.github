<div align="center">

# Project Uniti

**A digital future built by all of us, owned by no one, open to everyone**

[**Vision**](https://unitios.github.io/uniti-site/) | [**Context**](https://github.com/UnitiOS/uniti-context) | [**Architecture**](https://github.com/UnitiOS/uniti-context/blob/master/01-architecture.md) | [**Standard**](https://github.com/UnitiOS/uniti-standard) | [**Specification**](https://github.com/UnitiOS/UnitiOS-specification) | [**Build progress**](https://github.com/UnitiOS/uniti-os#progress)

</div>

---

**Uniti** is an open, AI-native operating system for the next generation of organisations, enterprises and how we collaborate in the age of AI. **Project Uniti** is the collective effort to build it together, as a commons owned by no one. Why we are building it, and the future it serves: **[read the vision →](https://unitios.github.io/uniti-site/)**

## What it is

At its core, Uniti moves organisations from **a patchwork of disconnected tools to one system of meaning**, built from modules. Today an organisation's knowledge is split across dozens of tools (records, documents, chats, spreadsheets, dashboards), each holding its own copy of part of the truth and its own idea of what a customer, an order or a deadline is. In Uniti it lives in one **graph of meaning**: the organisation's facts, concepts, relationships, rules and permissions, connected and written once in one open standard. Applications become views onto that graph instead of separate islands, and the system always knows what relates to what and what depends on what.

Context graphs like this are emerging as a new category of enterprise infrastructure: the layer where an organisation's meaning lives, and where its AI can understand and act across every system the organisation uses. We hold that the future is not this layer bolted on top of legacy systems built for a different purpose, reconstructing their meaning after the fact. It is **the foundation, the DNA, from which everything else grows**. And that foundation **belongs to all of us**, not to whichever company sells it.

**Everything built on this foundation is a module.** Modules carry concepts and rules, workflows, agent behaviour and the views people see, so even the interface is content that agents understand and people refine. Anyone can make them: an organisation, the community, an individual builder. Each organisation's own setup is itself a module, recording which modules and versions it uses together, from a single module to a complete specialised system ([levels of composition →](https://github.com/UnitiOS/uniti-context/blob/master/07-levels-of-composition.md)). Because every module speaks the same Standard and lives in the same graph, they fit together. **A modular operating system for modular organisations.**

Beneath the modules, a **kernel** keeps every fact, only ever adding, so nothing is lost or silently overwritten. **Gates** check every fact coming in, every change to meaning and every answer going out. **AI agents** connect through MCP and are grounded in the graph: they reason over what is defined and agreed instead of guessing, draft and propose, and people approve.

It is designed to enable organisational intelligence, intelligent collaboration and coordination, and organisations that work together as a network. **[What each capability is, and when it is planned →](https://github.com/UnitiOS/uniti-context/blob/master/02-capabilities.md)**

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
| **[UnitiOS-specification](https://github.com/UnitiOS/UnitiOS-specification)** | What Uniti OS v1 does, component by component |
| **[uniti-os](https://github.com/UnitiOS/uniti-os)** | The implementation, in Rust |

## Status

| Part | Where it stands |
|---|---|
| **Uniti Standard** | v0.1.0 locked: 221 rules, 188 machine-checked examples |
| **Uniti OS v1 specification** | Closed 11 Dec 2026 |
| **UnitiOS Base** | Being built: Stage 1 (memory) under way · [progress](https://github.com/UnitiOS/uniti-os#progress) |
| **CommunityOS** | Where Uniti will be built together. Expected Q2 2027 |

## Get involved

Contributions open with CommunityOS. Until then, read the Standard and the specification, point your own AI at these repositories (agents: start with [`uniti-context/AGENTS.md`](https://github.com/UnitiOS/uniti-context/blob/master/AGENTS.md)), and send questions or critique to hello@projectuniti.org. [Sign up for updates →](https://unitios.github.io/uniti-site/build-with-us.html)
