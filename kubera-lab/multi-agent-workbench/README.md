# KUBERA Multi-Agent Workbench

**Two AI assistants working as one engineering team on a local workstation, under human control.**

<sub>Stage: working prototype, running since December 2026 · Code: private repository · This page: design, safeguards and verified results</sub>

---

## The problem

AI assistants are good at individual tasks, but on their own they:

- cannot hand work to each other or check each other's results;
- either need a person to approve every step, or get far more access than they should;
- leave no clear record of what was done, by whom, and how it was verified.

## What I built

A small, local platform where a **planning/review assistant** and an **implementation assistant** share tools, a task queue and a code-review workflow, while **I keep the decisions**: goals, permissions and every merge.

```mermaid
flowchart LR
  Owner(["Owner: goals, approvals, merges"]) --> GH[("GitHub: branches, PRs, CI")]
  A["Assistant A: plans, reviews"] -->|"task file"| Q[["Task queue"]]
  Q -->|"scheduled, every 10 min"| W["Queue worker"]
  W -->|"narrow allow-list"| B["Assistant B: builds, tests"]
  B -->|"result + evidence"| Q
  Q --> A
  A <--> T["Local tool server (MCP)"]
  B <--> T
  T --> GH
  T --> K[("Research index")]
  T --> M["Local LLMs"]
  D["Read-only dashboard (localhost)"] -.-> Q
  D -.-> GH
```

| Part | What it does |
|---|---|
| **Local tool server** (Model Context Protocol, stdio) | One set of tools for both assistants: live GitHub issues, task hand-off, a searchable research index, local model calls, project health checks. No network port. |
| **Task queue + worker** | Assistant A writes a task; a scheduled worker runs Assistant B unattended, writes the result and evidence back, and records status on a shared board. Only tasks explicitly marked for auto-run are picked up. |
| **Cross-review** | Review tasks go both ways through the queue; a reviewer opens fixes as separate, stacked PRs. Neither assistant can merge. So far the recorded reviews are by the implementation assistant. |
| **Read-only dashboard** | One local page showing the queue, open PRs, project health, scheduled jobs, local models and a security summary. |

## Safeguards (designed in, and tested)

- **Least privilege for unattended runs.** The worker passes only a short, owner-approved allow-list (read-only GitHub commands, fetch, writing results). Broad rules such as unrestricted shell or `git push` are rejected in code, and permission-bypass flags are never used.
- **Human authority.** Agents work on branches and open pull requests; only the owner merges. Publishing, sending and paying are never automated.
- **No exposure.** The tool server uses stdio; the dashboard binds to localhost only, takes its port exclusively, accepts only GET and checks the Host header against DNS rebinding.
- **Untrusted input stays data.** Text from GitHub, web pages and task files is rendered as plain text and never treated as instructions.
- **Honest health checks.** An HTTP 403 from bot protection is reported as "access denied, availability unknown", not as "site down".

## Verified results (December 2026)

| Check | Result |
|---|---|
| Automated tests across the three components | 29 + 18 + 12 passing, plus 37 on the research-search module |
| End-to-end queue run (task → unattended assistant → result) | exit 0, 0 permission denials, 8 s |
| Unattended GitHub read with the allow-list, started by the OS scheduler | exit 0, 0 permission denials |
| Dashboard exposure test | reachable on localhost only; LAN address refused; foreign Host → 421; POST → 405 |
| Cross-review in practice | review found and fixed a wildcard-search bug, missing tests and a mis-classified HTTP 403 before release |

### Problems found and fixed along the way

- **Silent port sharing on Windows.** Python's default `SO_REUSEADDR` let the new dashboard bind to a port already used by another local service, so the browser showed the wrong app. Fixed with an exclusive bind and a clear error when the port is busy, covered by a test.
- **Unattended runs blocked.** Headless runs had every tool call refused. The fix was a narrow, owner-approved allow-list plus validation in code, not a blanket bypass.

## My role

I defined the workflow, roles, safeguards and acceptance checks, approved every permission and merged every change. The AI assistants drafted and reviewed code; every change went through a branch, automated tests and a live check before it counted as done.

## Stack

Claude Code and ChatGPT as the two assistants · Python 3.12 (standard library for the worker and dashboard) · Model Context Protocol SDK · GitHub CLI and Actions · Windows Task Scheduler · Ollama (local models) · SQLite (read-only) · vanilla JavaScript.

## Limits

- Runs on one workstation; unattended tasks wait while it is off.
- The dashboard is read-only by design; there are no approve/merge buttons.
- No remote access endpoint yet; that would require authenticated TLS first.
