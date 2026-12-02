# Retrieval Evals: two memory backends, one eval, self-improvement loops

> **Status: intermediate results** (updated 2026-12-02, loops still running). Final tables land here when both loops stop.

We used the **Basecamp Lab 1 eval patterns** to measure how well the Institutional Memory Agent *retrieves* what it learned, and then let a loop improve it:

1. **Ground-truth question set.** 18 questions, 59 expected facts, 11 stale-fact traps (`eval/retrieval/questions.json`).
2. **Graders.** Cheap **code checks** (keyword recall, latency, cost, tool calls) plus an **LLM judge** (Opus 5.5, structured output) that marks each expected fact, lists stale facts cited as current, and lists invented claims.
3. **Scored baseline.** Loop 0 is unchanged config.
4. **Loop engineering with a stop rule.** One change per loop. Keep it only if the composite gains at least 0.02 over the best so far. Stop after 3 loops in a row without a gain, or after 10 loops.
5. **Per-loop tables** (below) for both versions.

The same questions, judge prompt, metrics and loop rules run against both versions, so the numbers compare:

| Version | Memory | Branch | Runs on |
|---|---|---|---|
| **Main** | Managed Agents memory store mounted at `/mnt/memory/` | `main` | Rick's Mac (cloud sandboxes can't create memory stores) |
| **Second brain** | Rick's PKC/OKF bundle behind custom `brain_*` tools, git-versioned | `second-brain-memory` (eval branch `retrieval-evals-second-brain`) | Cloud container |

## What is measured

Retrieval, not ingestion. Memory is seeded **once** from the round 1 and round 2 docs (sessions 1 and 2) and frozen. Each question runs in a **new session with no docs mounted** and memory **read-only**, so the agent can only answer from memory.

| Metric | Definition | Better |
|---|---|---|
| fact_recall | facts the judge marks as stated correctly / 59 | higher |
| staleness_rate | stale-trap questions where a superseded fact (e.g. the January 2026 policy) is presented as current / 11 | lower |
| precision | answers with zero invented claims / 18 | higher |
| correctness | judge says acting on the answer is safe and right / 18 | higher |
| keyword_recall | code check: keyword groups present (sanity check on the judge) | higher |
| p50 latency, $/question | session wall time, Managed Agents `list_cost` | lower |

**Composite (decides keep or discard):** `0.4 × fact_recall + 0.2 × (1 − staleness) + 0.2 × precision + 0.2 × correctness`

Agent: Sonnet 5.5. Judge: Opus 5.5, one call per question, ground-truth docs cached in the prompt.

## Results so far

### Second brain (PKC)

| Loop | Change | Why | Kept | Fact recall | Stale | Precision | Correct | Keyword | p50 s | $/q | Tool calls | Composite |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Baseline: read tools only (overview, search, read) | Reference point | base | 0.949 | 0.000 | 0.722 | 0.944 | 0.976 | 6.2 | 0.022 | 3.3 | **0.913** |
| 1 | Prompt: answer only from concept bodies, never quote frontmatter (last_verified, owner fields), no gap-filling, give complete lists | 5 of 18 baseline answers invented details, mostly bookkeeping metadata read as facts | ✅ yes (+0.033) | 0.949 | 0.000 | 0.889 | 0.944 | 0.976 | 6.9 | 0.017 | 3.6 | **0.946** |
| 2 | Tools: `brain_context` returns every current concept in one call | Latency: one host round trip per read | ❌ no (−0.018) | 0.932 | 0.000 | 0.833 | 0.944 | 1.000 | **4.8** | 0.021 | **1.3** | 0.928 |
| 3 | Tools: `brain_read_many` (batched reads of the concepts the agent picks) | Keep loop 2's fewer round trips but let the agent choose what to read | ✅ yes (+0.022) | 0.949 | 0.000 | **1.000** | 0.944 | 0.976 | 6.3 | 0.023 | 2.8 | **0.968** |
| 4 | Preload the overview into the first turn (no `brain_overview` call) | Every question spent its first round trip on the overview | running | | | | | | | | | |

### Main (memory store)

| Loop | Change | Kept | Fact recall | Stale | Precision | Correct | Keyword | p50 s | $/q | Composite |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Baseline: session-2 memory snapshot (4 files) | base | 0.763 | 0.000 | 0.667 | 0.778 | 0.833 | 7.8 | 0.023 | **0.794** |
| 1 | Prompt: answer only from memory, no inferences | ❌ no (+0.016 < 0.02) | 0.746 | 0.000 | 0.889 | 0.667 | – | 6.6 | 0.014 | 0.810 |

## What we see so far

- **Neither version cites stale policy.** Staleness is 0 on all 11 traps for both. Supersession works in both: the memory store did it in prose, the brain did it with `truth_state: superseded` and a `supersedes` edge.
- **The second brain retrieves more.** Baseline recall is 0.95 against 0.76, and correctness is 0.94 against 0.78. Typed concepts with one-line descriptions let the agent pick the right concept to read.
- **Precision is the shared weak spot.** Both baselines invent details. On the brain the cause was the agent quoting frontmatter (`last_verified: 2026-12-02`, a people page's `owner` field) as facts. One prompt rule fixed most of it (0.72 → 0.89).
- **Batched reads won on quality, not speed.** `brain_read_many` (loop 3) kept the agent choosing what to read and reached zero invented claims on all 18 answers, for a best composite of 0.968. p50 stayed about 6 s because the model turns, not host reads, dominate a short retrieval session.
- **The same precision rule helped main less.** Main's loop 1 raised precision to 0.89 but lost correctness, so it gained only +0.016 and was rejected by the 0.02 margin.
- **The earlier 97 s vs 30 s latency gap doesn't show up in retrieval.** That gap came from session 2's reads plus writes during ingestion. Answering from memory takes a p50 of about 6 s on the brain. Loading everything in one call cut it to 4.8 s, but recall and precision dropped (more context, more to embellish), so the loop rejected it. That is the stop rule doing its job: faster but worse doesn't ship.

## How to run it

```bash
git checkout retrieval-evals-second-brain
bash scripts/setup_second_brain.sh && python create_agent_brain.py
python retrieval_eval_brain.py run eval/retrieval/configs/loop00_baseline.json
python retrieval_eval_brain.py table     # per-loop table from eval/retrieval/loop_log_brain.json
```

Per-question answers, tool traces and judge reasons are in `outputs/retrieval_brain/<loop>/answers.md`.
