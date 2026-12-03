# Retrieval Evals: two memory backends, one eval, self-improvement loops

> **Status: final.** Both loops stopped by the stop rule. Main: best **0.993** (from 0.794). Second brain: best **0.968** (from 0.913). Updated 2026-12-03.

## The self-improving loop

The agent doesn't get better by us eyeballing answers. A loop changes one thing, measures it against fixed ground truth, and keeps the change only if the number goes up. These are the **Basecamp Lab 1 eval patterns** wired into a loop:

```mermaid
flowchart LR
  Q[(Fixed ground truth<br/>18 questions, 59 facts,<br/>11 stale traps)] --> R
  B[Baseline config<br/>loop 0] --> R[Run all 18 questions<br/>new session each, no docs,<br/>memory read-only]
  R --> G[Graders<br/>code checks + Opus 5.5 judge]
  G --> S[Composite score<br/>+ latency + $/question]
  S --> D{Gain of 0.02 or more<br/>over the best so far?}
  D -- yes --> K[Keep: new best config]
  D -- no --> X[Revert to best]
  K --> C{3 loops in a row with no gain,<br/>or 10 loops?}
  X --> C
  C -- no --> H[Diagnose misses from the judge's reasons<br/>propose ONE change] --> R
  C -- yes --> E[Stop and report the table]
```

1. **Fixed ground-truth question set.** 18 questions with 59 expected facts and 11 stale-fact traps (`eval/retrieval/questions.json`). It never changes between loops, so scores compare.
2. **Graders.** Free, deterministic **code checks** (keyword recall, p50 latency, $/question, tool calls) plus an **LLM judge** (Opus 5.5, structured output). For each answer the judge marks every expected fact, lists superseded facts cited as current, lists invented claims, and gives a correct/incorrect verdict with its reason.
3. **Composite score.** `0.4 × fact_recall + 0.2 × (1 − staleness) + 0.2 × precision + 0.2 × correctness`. One number decides keep or discard.
4. **One change per loop.** It can be a prompt rule, a tool, a memory-writing rule (re-ingest) or a layout change. The judge's reasons for the misses pick the next change.
5. **Keep only if the composite rises by at least 0.02** over the best so far. That margin absorbs single-run judge noise. Otherwise the change is reverted.
6. **Stop rule.** Stop after 3 loops in a row with no gain, or after 10 loops.
7. **At the quality ceiling, optimise cost and latency.** Once the composite reaches about 0.99, a change is kept only if the composite stays within 0.01 of the best and p50 latency or $/question drops by 10% or more.
8. **Noise check.** Rerun the best config, or re-ingest with an unchanged prompt, to see how much the score moves on its own before trusting a gain.


## Setup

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
| 4 | Preload the overview into the first turn (no `brain_overview` call) | Every question spent its first round trip on the overview | ❌ no (−0.022) | 0.949 | 0.000 | 0.889 | 0.944 | 1.000 | 5.6 | 0.022 | 1.6 | 0.946 |
| 5 | Tool output: strip bookkeeping frontmatter (last_verified, timestamp, author) from reads | Remove the metadata the agent quoted as facts at the source | ❌ no (tie) | 0.949 | 0.000 | 1.000 | 0.944 | 0.976 | 7.2 | **0.016** | 2.9 | 0.968 |
| noise | Re-ingest sessions 1 and 2 with the **unchanged** prompt, then loop 3 config | Noise check on ingestion | not counted | 0.949 | 0.000 | 0.833 | 0.889 | 0.976 | 7.3 | 0.017 | 2.8 | 0.924 |
| 7 | Memory write rule (main's loop 2 idea): record every policy, norm, roster and ownership table in full, every stated reason, no inferences; re-ingested | Remaining misses are write-time gaps (auth-service team and tech lead, a dropped reason) | ❌ no (−0.019) | **0.983** | 0.000 | 0.833 | 0.944 | 1.000 | 7.0 | 0.016 | 2.7 | 0.949 |

**Stopped after loop 7:** loops 4, 5 and 7 were three in a row with no gain (the noise check isn't counted). **Final config = loop 3:** loop 1's precision prompt plus `brain_read_many`. That's 0.913 → **0.968**, with precision 0.72 → 1.00, recall 0.95, zero stale citations, about 6 s and $0.02 per question.

### Main (memory store)

| Loop | Change | Kept | Fact recall | Stale | Precision | Correct | Keyword | p50 s | $/q | Composite |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | Baseline: session-2 memory snapshot (4 files) | base | 0.763 | 0.000 | 0.667 | 0.778 | 0.833 | 7.8 | 0.023 | **0.794** |
| 1 | Prompt: answer only from memory, no inferences | ❌ no (+0.016 < 0.02) | 0.746 | 0.000 | 0.889 | 0.667 | – | 6.6 | 0.014 | 0.810 |
| 2 | Memory write rule: record every policy, norm, roster and ownership table; no inferences; re-ingested | ✅ **yes (+0.199)** | 0.983 | 0.000 | 1.000 | 1.000 | – | 8.9 | 0.018 | **0.993** |
| 3 | Prompt: self-check each sentence against memory | ✅ yes (ceiling rule: faster and cheaper) | 0.983 | 0.000 | 1.000 | 1.000 | – | 7.5 | 0.016 | 0.993 |
| 4 | Prompt: read every memory file in full | ❌ no (quality dropped) | 0.966 | 0.000 | 0.944 | 1.000 | – | 6.0 | 0.017 | 0.975 |
| 5 | Index: INDEX.md (file → headings), read it first | ✅ yes (ceiling rule: cheaper) | 0.983 | 0.000 | 1.000 | 1.000 | – | 6.8 | 0.013 | 0.993 |
| 6 | Layout: fixed file per fact type (roles, teams, services, norms), re-ingested | ❌ no (precision dropped) | 0.983 | 0.000 | 0.778 | 0.944 | – | 7.0 | 0.017 | 0.938 |
| 7 | Summaries: a current-facts.md sheet, re-ingested | ❌ no (precision dropped) | 0.983 | 0.000 | 0.889 | 0.944 | – | 6.9 | 0.019 | 0.960 |
| 8 | Prompt: lead with the direct answer, one "Previously" line | ❌ no (3rd miss in a row) | 0.966 | 0.000 | 0.833 | 0.944 | – | 6.2 | 0.015 | 0.942 |

**Stopped after loop 8.** **Final config = loop 5:** coverage write rule, self-check prompt and INDEX.md. A noise-check rerun of loop 5 also scored 0.993.

## Final comparison

| | Main (memory store) | Second brain (PKC) |
|---|---|---|
| Baseline composite | 0.794 | 0.913 |
| **Best composite** | **0.993** (loop 5) | **0.968** (loop 3) |
| Loops run | 8 (+1 noise check) | 7 (+1 noise check) |
| Changes kept | 3: write rule (re-ingest), self-check prompt, INDEX.md | 2: precision prompt, batched reads (`brain_read_many`) |
| Fact recall | 0.983 | 0.949 |
| Stale policy cited as current | 0 of 11 | 0 of 11 |
| Precision (answers with no invented claims) | 1.000 | 1.000 |
| Correctness | 1.000 | 0.944 |
| p50 latency / $ per question | 6.8 s / $0.013 | 6.3 s / $0.023 |
| Biggest single win | Write rule at ingestion: +0.199 | Precision prompt: +0.033 |

**Takeaways**

- **Fix memory at write time first.** Main's 0.794 → 0.993 came almost entirely from one memory-writing rule. You can't retrieve what was never written.
- **Precision is the fragile metric.** Every rejected change on both sides (new layouts, summary sheets, context packs, answer formats, fuller notes) lost on invented claims, not on recall. More text in context gave the agent more to paraphrase loosely.
- **Supersession held on both backends.** Zero stale citations in every loop. Typed `truth_state: superseded` in the brain and in-place prose in the memory store both worked for retrieval.
- **The second brain started stronger but ended lower.** Its typed concepts helped on day one (0.913 against 0.794). Main overtook it after the write rule. Main's rule raised the brain's recall to match (loop 7, 0.983) but hurt precision, so the brain's write path is the next thing to tune.
- **The stop rule and noise checks earned their keep.** Several changes looked good on one metric (faster, cheaper or higher recall) and were rejected on the composite. Re-ingesting with the same prompt alone moved the brain from 0.968 to 0.924, which is why the 0.02 keep margin exists.

## What we learned (during the loops)

- **Neither version cites stale policy.** Staleness is 0 on all 11 traps for both. Supersession works in both: the memory store did it in prose, the brain did it with `truth_state: superseded` and a `supersedes` edge.
- **The biggest win for main was at write time, not read time.** Main's baseline (0.794) lost facts because they were never written to memory. A coverage rule at ingestion took it to **0.993** in one loop. Retrieval quality is capped by what was remembered.
- **The second brain started higher.** Baseline recall was 0.95 against 0.76, and correctness 0.94 against 0.78. Typed concepts with one-line descriptions let the agent pick the right concept to read. Its remaining misses were also write-time gaps. Main's write rule (loop 7) raised its recall to 0.983, the same as main's, but the fuller notes gave the agent more to paraphrase loosely ("held" instead of "written" within 48 hours, a co-owner named as "the contact for questions"), so precision fell and the loop rejected it.
- **Ingestion is noisy.** Re-ingesting with the same prompt moved the second brain's composite from 0.968 to 0.924. That's why the loop keeps a 0.02 margin and why write-rule changes need a noise check.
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
