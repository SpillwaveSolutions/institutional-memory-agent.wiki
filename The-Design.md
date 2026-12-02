# The Design

The full arc42 design doc is in [`docs/DESIGN_DOC.md`](https://github.com/SpillwaveSolutions/institutional-memory-agent/blob/main/docs/DESIGN_DOC.md). This page gives the short version.

## Context

![context](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/diagrams/01_context_imagen.png)

The scripts upload documents, start sessions, and stream events. Anthropic hosts the agent loop, the sandbox, the files, and the memory store. The judge reads the answers and the memory snapshots.

## Same question, sharper answer

![sharper answer](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/images/infographic_sharper_answer.png)

## How memory gets reconciled

![reconcile](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/images/infographic_reconcile.png)

![session 2 sequence](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/diagrams/04_session2_reconcile_imagen.png)

1. Read memory first.
2. Read the new documents.
3. Compare effective dates and owners.
4. If a doc is newer, dated, and owned, **update memory in place** and keep one `Previously:` line. If a doc has no date, no owner, or no reason, log it as **UNVERIFIED** in `open-questions.md` and ask the user.
5. Answer, and lead with what changed.

## Memory layout

![memory layout](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/diagrams/05_memory_layout_imagen.png)

The agent keeps one small file per topic. Each file starts with Source, Effective date, and Last verified.

## Fact lifecycle

![lifecycle](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/diagrams/06_fact_lifecycle_imagen.png)

## Building blocks and deployment

![building blocks](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/diagrams/02_building_blocks_imagen.png)
![deployment](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/diagrams/07_deployment_imagen.png)

## Key decisions

| ADR | Decision | Why |
|---|---|---|
| 001 | Claude Managed Agents for the loop | We write no harness, and we get a hosted sandbox with file tools |
| 002 | Memory store mounted as files | The agent and people read the same files. Every write is versioned |
| 003 | Files API mounts, not prompt paste | Documents stay the source of truth, and the prompt stays small |
| 004 | Explicit memory policy (ALWAYS and NEVER) | Memory is deliberate and easy to review |
| 005 | Flag and ask on unexplained contradictions | Bad input cannot silently rewrite policy |
| 006 | LLM judge with a ground-truth rubric | "Sharper" becomes pass or fail per fact |

## Safety

- The API key lives only in `.env`, which is gitignored. `check_setup.py` verifies this.
- The sandbox network is `limited` with no allowed hosts, and web tools are off.
- Memory policy forbids storing credentials. The round 3 test checks that the agent refuses token sharing.

Back: [[Home]]
