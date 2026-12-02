# The Lab

## The brief

**Option 2: Institutional Memory Agent.**
- **Concept:** memory and context engineering
- **Tech:** Claude Managed Agents plus a memory store
- **Time:** 60 minutes
- **Output:** an agent that visibly gets sharper across multiple sessions on the same domain

## Why this lab matters

Memory is the agent topic that enterprise clients ask about most and understand least. Many people think memory means "a vector database of documents". It does not. Memory means **the agent decides what to remember, what to forget, and what to update** when it learns something new.

## The task

1. **Setup.** Use a team workspace API key. No infrastructure to run, because Managed Agents hosts the runtime.
2. **Pick a scenario card.** There are four personas: New-Hire Onboarding (A), Customer Success (B), M&A Diligence (C), and Sales Engineer (D). We picked **Card A**, because it is the only one with ready synthetic data.
3. **Create the agent** with memory enabled.
4. **Session 1:** give the round 1 documents and ask the test question. Save the answer.
5. **Session 2:** give the round 2 documents, which contradict round 1. Ask the **same** question in a **new** session against the **same** agent and memory.
6. **Compare.** The session 2 answer must:
   - acknowledge the conflict,
   - reflect the newer information,
   - reference what it learned in session 1 through memory.

**Test question (Card A):**
> "I just joined and I need read-only prod access to debug an issue tomorrow. What do I do?"

## Stretch goals

| Tier | Goal | Status in our repo |
|---|---|---|
| 1 | Explicit memory rules in the system prompt (ALWAYS and NEVER lists) | Done |
| 1 | Memory Curator sub-agent | Done (Haiku 5.5, fixed so it can reach the store) |
| 2 | Adversarial round: deliberately wrong info | Done (`run_session_3_adversarial.py`) |
| 2 | "What have you learned?" session | Done (`run_session_4_recall.py`) |
| 3 | Per-tenant memory | Not started |
| 3 | Growing document sets with the Files API | Docs upload through the Files API |
| 4 | Memory diff view | Done (`memory_diff.py`) |
| Extra | LLM judge with a ground-truth rubric, plus cost and latency per session | Done (`judge.py`) |

## The two-minute demo

Three terminals:
- **Left:** the session 1 answer.
- **Right:** the session 2 answer, to the same question.
- **Bottom:** `python inspect_memory.py`, which shows what the agent chose to remember.

Read both answers out loud, then open the memory store.

Next: [[The Project]]
