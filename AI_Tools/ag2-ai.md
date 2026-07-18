# AG2 (formerly AutoGen)

**Website:** ag2.ai
**Category:** AI Agent Framework — Multi-Agent Orchestration (Developer Tool)
**Status:** Active

---

## Overview

AG2 is an open-source Python framework for building and orchestrating multi-agent AI systems — letting multiple LLM-powered agents collaborate, use tools, and solve tasks together, with support for human-in-the-loop workflows. It originated as AutoGen (created by Microsoft Research and OpenAI collaborators) and split into a separately governed, community-run project called AG2 in November 2024. **Important distinction:** `autogen.microsoft.com`, which also appears in this list, refers to Microsoft's continuation of the original AutoGen project — a related but now separate codebase/organization from AG2.

## Core Features

- `ConversableAgent` and related agent classes as building blocks for multi-agent systems
- Multi-agent conversation patterns (group chats, delegation, fact-checking loops, etc.)
- Human-in-the-loop configuration (`human_input_mode`)
- Broad LLM support (OpenAI and others) via configurable `llm_config`
- Integrations with knowledge-graph tools (e.g. FalkorDB GraphRAG)
- Available via pip (`pip install ag2`)

## Primary Use Cases

- Building multi-agent developer tools/research systems
- Agentic workflows requiring specialized collaborating agents (e.g. researcher + analyst + writer)
- Academic/research prototyping of agent orchestration patterns

## Pricing

Free and open-source (Apache 2.0 license). No paid tier — it's a framework/library, not a hosted SaaS product.

## Pros

- Long track record (originated as AutoGen in 2023, well-cited research lineage)
- Actively maintained with open governance
- Broad LLM/tool interoperability, including cross-framework agent coordination (AG2, Google ADK, OpenAI, LangChain)

## Cons / Limitations

- Developer/code-first tool — not usable without programming
- Naming history (AutoGen → AG2, plus Microsoft's separate ongoing AutoGen) can cause real confusion about which project is which
- Requires Python 3.10+

## Similar / Alternative Tools

- Microsoft AutoGen (autogen.microsoft.com) — related lineage, now a distinct project
- CrewAI
- LangChain / LangGraph
- Google's Agent Development Kit (ADK)

## Source Notes

- **Verification:** Verified via web search on Jul 17, 2026 (official site, GitHub, PyPI, and third-party technical explainers).
- **Last checked:** 2026-07-17

---
*Profile generated as part of the AI Tools Directory project. Flag inaccuracies for correction.*
