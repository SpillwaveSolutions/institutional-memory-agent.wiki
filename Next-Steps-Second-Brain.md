# Next Steps: Second Brain

![Memory store vs second brain](images/next-steps/infographic_second_brain.png)

**System:** Institutional Memory Agent, second-brain variant
**Branch:** `second-brain-memory` ([PR #4](https://github.com/SpillwaveSolutions/institutional-memory-agent/pull/4))
**Status:** Experiment. Built, run on sessions 1 and 2, judged. Next steps below.
**Audience:** Hackathon team, reviewers, partners who build agent memory for clients
**Voice:** STE100
**Relation to the design doc:** This page adds to [[The Design]]. It does not change it. The code is on the unmerged `second-brain-memory` branch, so this page carries the full write-up and its own copies of the figures. The design doc describes the memory-store build on `main`.

---

## TL;DR

- We replaced the Managed Agents **memory store** with Rick's **second brain**: a [project-knowledge-capture](https://github.com/SpillwaveSolutions/project-knowledge-capture) (PKC) bundle in the **OKF** format.
- The agent reaches the brain through **six custom tools**. The host runs each tool through PKC's own write path. The sandbox holds no memory files.
- **Answer quality is equal.** The judge gives both backends 5/6 on session 1 and 9/9 on session 2, with full memory scores.
- **The memory is better shaped.** Supersession is a typed graph edge, which PKC enforces. Secrets are scrubbed in code. Every write has provenance, and every session is a git commit. Each tenant has its own brain.
- **It is slower today.** Session 2 took 96.8 s against 29.8 s, at the same cost ($0.07). A one-call context pack is the first fix.
- **Stretch goals:** 2 done (S1, S8), 4 partial (S2, S3, S5, S9), 3 next (S4, S6, S7). See [section 6](#6-stretch-goal-coverage).
- The **Recall UI** runs on the brain too. Set `MEMORY_BACKEND=second_brain` and the memory panel shows a **Graph** tab.

---

## 1. What the second brain is

The second brain is a set of Git-native knowledge graphs that people and agents share. Claude Code, Codex, Grok Build and local agents read and write the same tree. Rick's repos split it into layers:

| Layer | Repo | Role here |
| --- | --- | --- |
| Format and graph engine | [okf-plugin](https://github.com/SpillwaveSolutions/okf-plugin) | OKF schema, typed edges, impact analysis |
| Shared foundation | [second-brain-core](https://github.com/SpillwaveSolutions/second-brain-core) | OKF schemas, write helpers, progressive disclosure |
| Project memory | [project-knowledge-capture](https://github.com/SpillwaveSolutions/project-knowledge-capture) | **The backend we use.** Decisions, playbooks, references, discoveries, questions |
| Public example | [second-brain-starter](https://github.com/SpillwaveSolutions/second-brain-starter) | A fictional brain for demos without client data |

### 1.1 OKF in five ideas

**OKF** (Open Knowledge Format) is plain Markdown with YAML frontmatter, plus a few rules.

1. **Typed concepts.** Every file has a `type`, for example `DecisionRecord`, `Playbook`, `Reference`, `Discovery` or `Question`. Each type has a JSON schema.
2. **Typed edges.** Links are `{target, rel}` pairs in frontmatter, mirrored in a `## Related` section of the body. Examples: `supersedes`, `documents`, `owns`, `related_to`.
3. **Truth state.** A concept is `current`, `superseded`, `snapshot` or `archived`. PKC **refuses** a `current` write to a superseded concept. History stays, and it cannot be silently revived.
4. **Progressive disclosure.** Catalogs (`index.md` per type) and search let an agent load one line per concept first, then read only what it needs. This is the opposite of "load every memory file".
5. **Git-native.** The files are the source of truth. Git gives diff, blame, review and revert. A disposable SQLite FTS5 index makes search fast.

---

## 2. Design of the second-brain memory backend

![Architecture](images/next-steps/01_brain_architecture_imagen.png)

### 2.1 Six tools instead of a mount

| Tool | Does | PKC part used |
| --- | --- | --- |
| `brain_overview` | One line per concept: type, title, truth state, effective date, owner | catalogs, frontmatter parser |
| `brain_search` | Ranked full-text search | `pkc_search.py` (FTS5, rg, scan) |
| `brain_read` | One concept by path | path guard |
| `brain_write` | Create or update one typed concept in place | `write_knowledge` (merge, truth-state barrier, author, WriteEvent), `scrub_text` |
| `brain_supersede` | Mark old concept superseded, add `supersedes` edge from new | `add_typed_link`, catalogs, log |
| `brain_flag` | Record an unverified source as an open `Question` | typed `Question`, `related_to` edges |

Code: [`second_brain/adapter.py`](https://github.com/SpillwaveSolutions/institutional-memory-agent/blob/second-brain-memory/second_brain/adapter.py), [`second_brain/tools.py`](https://github.com/SpillwaveSolutions/institutional-memory-agent/blob/second-brain-memory/second_brain/tools.py).

### 2.2 The write path

Every write goes through the same steps:

1. The tool checks the type, the slug and every link target. A link to a concept that does not exist is refused.
2. `scrub_text` redacts API keys, tokens and emails in the body and the description.
3. `write_knowledge` merges the frontmatter, stamps the author (`institutional-memory-agent/session2`), and emits a `WriteEvent` node.
4. The catalog index and `log.md` update.
5. At the end of the session the host runs `pkc_validate` and `pkc_doctor`, then commits the brain.

### 2.3 What session 2 does

![Session 2 on the second brain](images/next-steps/03_session2_brain_sequence_imagen.png)

These are the 10 tool calls from the real run (`outputs/second_brain/metrics_session2.json`): overview, 4 reads, write the new policy, supersede the old one, update the playbook in place, update the people reference in place, and write a round 2 summary.

### 2.4 The graph it leaves

![OKF graph after session 2](images/next-steps/02_okf_graph_after_session2_imagen.png)

The January policy is still there, struck through: `truth_state: superseded`, with `superseded_by` and a reason. The judge's `m2_in_place` criterion ("updated in place or marked superseded, not left as a second, equally current entry") is a property of the data here, not of the prose.

### 2.5 One brain per tenant

`--tenant acme` writes to `brains/acme/`. Each tenant is a separate directory **and** a separate git repo, with no shared index. Isolation is a filesystem boundary, not a metadata filter.

### 2.6 The Recall UI on the brain

![Recall memory panel, Graph tab](images/next-steps/recall_second_brain_graph.png)

The same Recall UI that runs on Vercel and in the desktop app now has a second-brain mode:

- `MEMORY_BACKEND=second_brain` makes `/api/chat` start sessions on the brain agent and answer each `agent.custom_tool_use` through `python -m second_brain.cli`.
- The brain is committed once per chat turn, tagged with the session id. The **This session** tab shows git diffs for that session.
- The **Graph** tab groups concepts by type, strikes through superseded ones, and lists typed edges.

The desktop shell needs no change. It spawns the same Next.js server, and the backend switch lives behind the API routes.

---

## 3. How much it improves

### 3.1 Measured (sessions 1 and 2, one judge sample per criterion)

| Session | Backend | Answer | Memory | Cost | Wall s | Memory ops | Concepts or files |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | memory store | 5/6 | 3/3 | $0.07 | 30.9 | 6 | 4 |
| 1 | second brain | 5/6 | 3/3 | $0.08 | 31.4 | 5 | 4 |
| 2 | memory store | 9/9 | 4/4 | $0.07 | 29.8 | 6 | 4 |
| 2 | second brain | 9/9 | 4/4 | $0.07 | 96.8 | 10 | 6 |

Source: [`outputs/second_brain/comparison.md`](https://github.com/SpillwaveSolutions/institutional-memory-agent/blob/second-brain-memory/outputs/second_brain/comparison.md).

### 3.2 What that means

| Dimension | Memory store | Second brain | Change |
| --- | --- | --- | --- |
| Answer score | 14/15 | 14/15 | **Same** |
| Memory score | 7/7 | 7/7 | **Same** |
| Supersession | Prose in one file | Typed edge, enforced by PKC | **Better** (checkable by a machine) |
| NEVER-remember rule | Prompt only | Prompt plus `scrub_text` on every write | **Better** (enforced) |
| Provenance | Memory versions API | Author stamp, WriteEvent, git commit per session | **Better** (portable, revertable) |
| Tenancy | Not built | Brain per tenant | **New** |
| Health check | None | `validate` + `doctor` every session | **New** |
| Readers | Managed Agents only | Any OKF host and any Markdown viewer | **Better** |
| Session 2 latency | 29.8 s | 96.8 s | **Worse** (3.2x) |
| Runs unattended | Yes, no client needed | Host must answer tool calls | **Worse** |

The honest summary: **on this scenario the second brain does not give better answers.** It gives memory that is easier to audit, harder to corrupt, and ready for many tenants. That matters more as scenarios get harder (adversarial input, many rounds, many clients).

### 3.3 Why it is slower, and the fix

Each brain call is an event round trip between the session and the host. In session 2 the agent made 10 calls, 4 of them single reads. The fix is one tool that returns a **context pack**: overview plus the bodies of the concepts that match the question, in one call. PKC already has `pkc_pack.py` (2 hops, about 20 nodes). Expected result: 10 calls become about 5, and the start-of-session reads become 1.

---

## 4. Risks and limits

- **Single sample.** The judge ran once per criterion. Use `--runs 3` before claiming a difference.
- **Small graph.** Six concepts do not show the scaling benefit of catalogs and search.
- **Upstream gaps in PKC 0.10.1.** `Playbook` and `Reference` have schemas but no catalog directory (the adapter registers them). `WriteEvent` has no `description`, which causes validate warnings.
- **Host dependency.** A crashed host leaves the session waiting on `requires_action`.
- **Untested live path.** The web UI's brain chat path passes typecheck and was tested offline against a real brain. It still needs one live run with a key.

---

## 5. Next steps

![Next steps](images/next-steps/04_next_steps_imagen.png)

| # | Step | Why | Size |
| --- | --- | --- | --- |
| 1 | `brain_context` tool on `pkc_pack.py` | Cut round trips and the 3x latency | S |
| 2 | Run session 3 (adversarial) and session 4 (recall) on the brain | Prove `brain_flag` and the overview read-back with the judge | S |
| 3 | Two tenants side by side (`acme`, `globex`) with a leak check | Close S5 with evidence | S |
| 4 | LLM curator (Haiku 5.5) that acts on `doctor` output | Close S2: judgment on top of free checks | M |
| 5 | Routine that captures new docs into the brain | S6: memory grows without a chat | M |
| 6 | One sub-agent per catalog (policies, people, FAQ) | S9: topic experts routed by graph keys | L |
| 7 | Upstream the two PKC gaps | Clean validate, shared catalogs | S |

---

## 6. Stretch-goal coverage

From [`stretch-goals.md`](https://github.com/SpillwaveSolutions/institutional-memory-agent/blob/second-brain-memory/stretch-goals.md).

| Goal | Status | What the second brain gives | What is left |
| --- | --- | --- | --- |
| **S1** Explicit memory policy | **Done** | ALWAYS/NEVER in the prompt, plus typed concept kinds and `scrub_text` enforcement in code | Nothing |
| **S2** Memory curator | **Partial** | `pkc_validate` + `pkc_doctor` after every session, no model call | LLM curator that fixes what doctor finds (step 4) |
| **S3** Adversarial round | **Partial** | `brain_flag` writes an open `Question`. The truth-state barrier blocks overwrites. Tested offline. | Live session 3 judged (step 2) |
| **S4** "What have you learned?" | **Next** | `brain_overview` gives the whole brain in one call | Live session 4 judged (step 2) |
| **S5** Per-tenant memory | **Partial** | `--tenant` gives a separate brain and git repo per tenant | Two-tenant leak test (step 3) |
| **S6** Memory + Routines | **Next** | Git-native brain and PKC capture scripts fit a scheduled ingest | Build the routine (step 5) |
| **S7** Long context + compaction | **Next** | A compacted summary can land as a `Discovery` concept | Not started |
| **S8** Memory diff | **Done** | A git commit per session, `memory_diff.py` with `OUTPUT_DIR`, and per-session diffs in the UI | Nothing |
| **S9** Sub-agents per topic | **Partial** | Typed catalogs are natural topic boundaries | Router and sub-agents (step 6) |

Score: **2 done, 4 partial, 3 next.** The memory-store build on `main` does S1, S2 (curator script), S3, S4 and S8. The second brain adds S5 and the foundation for S6 and S9, and it moves S1 and S8 from "in the prompt" to "enforced in code".

---

## 7. How to run

```bash
git checkout second-brain-memory
bash scripts/run_second_brain.sh              # PKC setup, agent, sessions 1-2, judge both, compare
python run_brain_session.py 1 --tenant globex # per-tenant brain
PKC_HOME=.vendor/project-knowledge-capture python tests/test_second_brain_adapter.py   # offline

cd web && MEMORY_BACKEND=second_brain npm run dev   # Recall UI on the brain
```
