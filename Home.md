# Institutional Memory Agent

![cover](https://raw.githubusercontent.com/SpillwaveSolutions/institutional-memory-agent/main/docs/images/cover.png)

An agent that **gets sharper across sessions**. We built it at a partner hackathon (Option 2: *Memory and context engineering*) on **Claude Managed Agents** with a persistent **memory store**.

**The demo in one line:** we ask the same question twice. The second session gets newer documents that contradict the first. The agent reads its memory, reconciles the conflict, updates memory in place, and opens with *"my earlier answer is out of date"*.

| Page | What you get |
|---|---|
| [[The Lab]] | The hackathon brief, the goal, and the stretch goals |
| [[The Project]] | What we built, how to run it, and real results from sessions 1 and 2 |
| [[The Design]] | Architecture, runtime flows, memory layout, and decisions, with figures |
| [Next Steps: Second Brain](Next-Steps-Second-Brain) | Rick's second brain (PKC + OKF) as the memory store: results, tradeoffs, stretch goals |
| [Retrieval Evals](Retrieval-Evals) | Lab 1 eval patterns applied: ground-truth questions, code + LLM-judge graders, self-improvement loops for both memory backends |

**Quick start**

```bash
git clone https://github.com/SpillwaveSolutions/institutional-memory-agent.git && cd institutional-memory-agent
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # add ANTHROPIC_API_KEY (gitignored)
python check_setup.py       # every line PASS
bash scripts/run_core.sh    # create agent, session 1, session 2, compare
```

**Results at a glance:** both sessions ended cleanly. Each cost about **$0.07** and took about **30 s**. Session 2 gave the new 2026-05-15 process and flagged what it could not confirm.

**Team:** Rick Hightower, lovelytics-tito, hartmamt, CptnKirk, maxsheahan. Based on the starter at [rosscrooke/institutional-memory](https://github.com/rosscrooke/institutional-memory).
