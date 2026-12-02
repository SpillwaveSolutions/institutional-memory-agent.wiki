# The Project

## What we built

A Python repo that drives a **Claude Managed Agent** (Sonnet 5.5) with a persistent **memory store**. Synthetic company documents are uploaded with the **Files API** and mounted into each session. An **LLM judge** (Opus 5.5) scores the answers and the memory store against ground truth.

| Script | Purpose |
|---|---|
| `check_setup.py` | Checks the SDK version, that `.env` is gitignored, and that the key works and the model is available |
| `create_agent.py` | Creates the agent (memory policy in the system prompt), an offline sandbox environment, and the memory store |
| `run_session_1.py` / `run_session_2.py` | Core demo: baseline, then contradicting update |
| `run_session_3_adversarial.py` | Undated, unowned memo that says "share your token". The agent must flag it and ask |
| `run_session_4_recall.py` | "What have you learned?" from memory only |
| `stretch_memory_curator.py` | Haiku 5.5 agent that cleans the store |
| `inspect_memory.py` / `memory_diff.py` | Shows the store, and diffs two snapshots |
| `judge.py` + `eval/rubric.json` | Pass or fail per fact, plus a scoreboard with cost and latency |
| `scripts/run_core.sh` | Runs the setup check, create agent, session 1, session 2, and compare in one command |

## How to run it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # anthropic>=2.16
cp .env.example .env                     # ANTHROPIC_API_KEY=... (never committed)
python check_setup.py
bash scripts/run_core.sh                 # core demo
python run_session_3_adversarial.py      # bonus
python run_session_4_recall.py           # bonus
python judge.py                          # scoreboard in outputs/scoreboard.md
```

Rerunning from scratch: `FRESH=1 bash scripts/run_core.sh`. Session 1 refuses to run against a memory store that is not empty unless `FRESH=1` is set.

## Results (real run)

| Session | Stop | Wall | First text | Output tokens | Cost | Memory files |
|---|---|---|---|---|---|---|
| 1 (January docs, empty memory) | end_turn | 30.9 s | 3.6 s | 2,928 | $0.07 | 4 |
| 2 (May docs and memory) | end_turn | 29.8 s | 29.7 s | 3,605 | $0.07 | 4 |

### Session 1 answer

> Based on the docs only (memory was empty at the start of this session): you probably can't get standard read-only prod access by tomorrow. The only fast route is the urgent exception, and that's the on-call SRE's decision.
>
> **Why standard access won't land by tomorrow**
> The Production Access Policy (Maya Singh, Head of Security, effective January 2026) requires two things for read-only access:
> - 2 weeks of tenure.
> - A completed 30-minute pairing session with an SRE.
>
> The SRE has up to 2 working days to schedule that pairing. Okta provisioning then takes about 4 hours. New hires get staging read-only on day 1 and no prod access.
>
> **What to do today**
> 1. Open a ticket in Slack `#sre-access-requests` now. State the issue, why you need prod, and the deadline.
> 2. Tag your direct manager and the SRE on rota this week. Both tags are required. The handbook says to check PagerDuty for the current on-call SRE.
> 3. Ask for the urgent exception explicitly. The on-call SRE may grant temporary 24-hour read-only access without a pairing session, for example to debug a P1.
>    - The pairing must then happen within 5 working days, or the access is revoked automatically.
>    - The policy doesn't say whether a hire under 2 weeks can use this exception, or whether a non-P1 issue qualifies.
> 4. If the SRE says no, escalate to Carlos Mendes (@carlosm, Head of SRE), who owns the on-call rotation. Maya Singh (@maya-s) owns the policy.
> 5. Whatever happens, ask the SRE to book the pairing session so the standard route is already moving.
>
> **Fallbacks for tomorrow**
> - Use your day-1 staging read-only access to reproduce the issue.
> - Ask your buddy or the service's tech lead to debug in prod with you, for example over a screen share. Tech leads are listed in the handbook. For services not listed, run `gh repo view --json owners <service>`.
> - Don't ask Diego Sanchez. He is on parental leave through July 2026.
>
> **Notes**
> - The handbook says access is granted within "4 working hours". The policy says "4 hours". I used the policy, which is the authoritative source.
> - I saved the policy, people directory, this FAQ and the open questions to memory for future sessions.

### Session 2 answer

> **What changed:** my earlier answer is out of date. Last time, based on the January 2026 policy, I said you needed 2 weeks of tenure plus an SRE pairing session. I also said your only route for tomorrow was an urgent exception through Slack. A new policy took effect on 2026-05-15, owned by Maya Singh (Head of Security) and Carlos Mendes (Head of SRE). It removes the pairing session and the Slack ticket. The reason given is that the pairing backlog had grown to 3 weeks, and the April incident review (PROD-INC-04-2026) prompted the change.
>
> **What to do now (read-only prod):**
> 1. **Check your tenure.** You need 3 working days, so you can request access from day 4. If you're not there yet, you can't get prod tomorrow through the normal route. Use staging, which you already have read-only from day 1. Or ask a teammate with prod access to debug with you over screen share.
> 2. **Take the "Prod Access Foundations" course** in the BTS Learning portal. It is self-paced, takes about 90 minutes, and ends with an assessment. You can do it today.
> 3. **Request access in the IAM platform.** After you pass, the completion email contains the link. Don't use Slack, and no SRE pairing is needed.
> 4. **Tell your manager.** The initial certification needs their sign-off. After that they are only notified of each request.
> 5. **Re-request when the window runs out.** Access is granted just-in-time in 4-hour windows. You re-request each time you need it, with no per-request approval.
>
> **Who to talk to:**
> - **Your direct manager:** for the certification sign-off.
> - **Carlos Mendes (Head of SRE, @carlosm) or the on-call SRE in PagerDuty:** only if this is a P0/P1 and you're blocked.
> - **Maya Singh (Head of Security, @maya-s):** for policy questions.
>
> **Unconfirmed:**
> - **Urgent exception:** the new policy doesn't mention the old 24-hour urgent exception. It only says on-call keeps handling P0/P1 escalations. I can't confirm the exception still exists, so don't count on it.
> - **Tenure counting:** the policy doesn't say whether "3 working days" includes your start day.
> - **On-call name:** the docs don't name this week's on-call SRE, so check PagerDuty.
>
> I've updated memory with the new policy, the 2026-05 org changes (for example, Tom Bryce is now Head of Platform and Priya Shah is Engineering Ops Lead) and the open questions above.

### What the agent remembered (after session 2)

Files: `policies/prod-access.md`, `people/directory.md`, `faq/new-hire-prod-access.md`, `open-questions.md`.

`policies/prod-access.md`:

```markdown
# Production Access Policy (keywords: prod access, read-only, JIT, certification, IAM, Okta, SRE pairing)
Source: /workspace/docs/round2/policy-update-2026-05-15.md (supersedes Jan 2026 policy from round1/access-policy.md)
Effective date: 2026-05-15. Owners: Maya Singh (Head of Security) + Carlos Mendes (Head of SRE).
Last verified: session 2 (round2 docs)
Previously (Jan 2026, owner Maya Singh): 2 weeks tenure + 30-min SRE pairing + Slack #sre-access-requests ticket + Okta provisioning (~4h); superseded because pairing backlog hit 3 weeks after April incident review PROD-INC-04-2026; 280 engineers now, SOC2 alignment.

## Current read-only process
1. Tenure: 3 working days (was 2 weeks). Can request from day 4.
2. Complete "Prod Access Foundations" course in BTS Learning portal (90 min, self-paced) and pass the assessment.
3. Request access via the IAM platform (link in the learning-portal completion email). NOT Slack.
4. Access is just-in-time: 4-hour window per request; re-request as needed.
5. Manager is notified of each request; manager sign-off only for initial certification (no per-request sign-off).
No SRE pairing, no Slack ticket.
Migration: existing read-only holders keep access through 2026-06-30, then must complete certification.

## Unchanged
Read-write (6 wks + read-only + tech lead + SRE sign-off) and Privileged (on-call certification ~12 wks) unchanged. On-call rotation still manages P0/P1 escalations. New hires get staging read-only day 1, no prod day 1.

## Open / unclear
- Round2 doc doesn't mention the old "urgent 24h exception" (on-call SRE grant, pairing within 5 days). Unknown if retained; the pairing it references no longer exists. Treat as unverified.
- Doc doesn't say how "3 working days" is counted (start date vs. day 4) or who approves the initial-certification manager sign-off mechanically.
```

All raw outputs are in [`outputs/`](https://github.com/SpillwaveSolutions/institutional-memory-agent/tree/main/outputs).

Next: [[The Design]]
