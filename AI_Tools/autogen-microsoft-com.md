# AutoGen (Microsoft)

**Website:** autogen.microsoft.com
**Category:** AI Agent Framework — Multi-Agent Orchestration (Developer Tool)
**Status:** Active

---

## Overview

AutoGen is Microsoft's open-source framework for building multi-agent AI systems — enabling multiple LLM-powered agents to converse with each other, use tools, and solve tasks collaboratively, with human-in-the-loop options. **Important distinction (also noted in this directory's ag2-ai.md profile):** in November 2024, the AutoGen project split — a community-run continuation became **AG2** (ag2.ai, also covered separately in this directory), while Microsoft has continued developing AutoGen under its own banner at autogen.microsoft.com. These are related but now organizationally separate projects with the same original lineage; don't assume feature parity or shared roadmaps between them.

## Core Features

- Multi-agent conversation patterns and orchestration
- Tool/function-calling support for agents
- Human-in-the-loop workflow configuration
- Pre-built demo applications (e.g. "Magentic-One," a multi-agent collaborative-problem-solving demo referenced in third-party coverage)
- Backed by Microsoft Research's ongoing AI agent research

## Primary Use Cases

- Developers building multi-agent systems (research assistants, collaborative task-solving bots)
- Enterprise workflows wanting a Microsoft-backed/supported agent framework rather than the community-run AG2 fork
- Academic/research prototyping of agent architectures

## Pricing

Free and open-source, consistent with its research-project origins — no separate paid tier for the framework itself (though running it requires your own LLM API costs, e.g. Azure OpenAI or other providers).

## Pros

- Backed directly by Microsoft Research, with institutional continuity and resources
- Well-documented lineage and active development history (dating to 2023)
- Natural fit if you're already in the Microsoft/Azure ecosystem

## Cons / Limitations

- The AutoGen/AG2 split (Nov 2024) means older tutorials, StackOverflow answers, and course material may reference either the pre-split project or one of the two post-split forks — check which version any given resource is describing
- Developer/code-first tool — no-code users should look elsewhere

## Similar / Alternative Tools

- AG2 (ag2.ai — see separate profile in this directory; the community-run continuation of the original AutoGen)
- CrewAI
- LangGraph

## Source Notes

- **Verification:** Based on general knowledge of the AutoGen project and its documented Nov 2024 split into AG2 and Microsoft's continuation, cross-referenced with research conducted for the ag2-ai.md profile in this same directory. Not independently re-verified via a fresh live search of autogen.microsoft.com specifically this batch.
- **Last checked:** 2026-07-17

---
*Profile generated as part of the AI Tools Directory project. Flag inaccuracies for correction.*
