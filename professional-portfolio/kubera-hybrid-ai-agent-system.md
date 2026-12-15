# KUBERA AGENT OS — Hybrid AI Agent System

## Purpose
A human-led, local-first AI engineering workspace for coordinating research, software development, data quality, documentation and business automation. It combines specialist AI assistants with local execution and a traceable GitHub workflow rather than relying on a single model.

## Team and responsibilities
| Participant | Role |
| --- | --- |
| Human project owner | Defines business problems, priorities, acceptance criteria and approves consequential actions. |
| Claude | Implementation, code review, tests and technical documentation. |
| ChatGPT | Research, evidence verification, task preparation, authorized tool execution and independent review. |
| DeepSeek | Independent architectural and text-based review; manual handoff where direct integration is unavailable. |
| Ollama | Local model runtime for suitable private or low-risk tasks, subject to model evaluation. |
| GitHub | Version control, branches, pull requests, CI and durable engineering records. |
| Local console and MCP | Task queues, controlled tool access, execution and status inspection. |

## Operating workflow
```mermaid
flowchart TD
 A[Human task and acceptance criteria] --> B[Task queue and orchestration]
 B --> C[Claude / ChatGPT]
 B --> D[Ollama local models]
 C --> E[Review and evidence checks]
 D --> E
 F[DeepSeek independent review] --> E
 E --> G[GitHub branch and pull request]
 G --> H[CI and human approval]
 H --> I[Verified result and project records]
```
The diagram describes the operating model, not a claim that every handoff is fully automated. The local model router, evidence ledger, privacy controls and verified-release gate are documented in the existing Agent OS architecture. Cloud assistants can also work through authorized tools and human-mediated handoffs.

## Practical applications
- KUBERA GeoAI: source checks, data quality and software review.
- RIDGE: business workflow prototyping and production-process documentation.
- KUBERA Intelligence: structured research and evidence collection.
- KUBERA Academy: practical learning and evaluation.

## Verification and limits
Reviewed on 15 December 2026: the internal Agent OS README and remote-agent architecture documentation describe the model router, Ollama support, MCP tools, evidence ledger, privacy and approval boundaries. GitHub access was demonstrated by this documentation workflow. The remote device registry reported the primary lab computer offline; current local model availability, console health, scheduled workers and end-to-end multi-agent execution were not independently verified. DeepSeek review may require manual transfer. No production uptime, fully autonomous integration or measured business savings are claimed.

Public engineering reference: [Agent OS notes](../kubera-lab/agent-os/) and [technical dossier](../KUBERA_AGENT_OS.md). Internal source code, credentials, local paths and operational configuration are not published here.
