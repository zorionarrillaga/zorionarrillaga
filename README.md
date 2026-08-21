# Zorion Arrillaga

**I build AI agent systems end to end: the tools they call, the guardrails that decide whether they
hold, and the measurement that says whether it works.**

Most of what's here was built while running an agent against a live broker order API, on its own
channel, with no human approving each action. That setting is useful mainly because it prices its
own mistakes. A guard that can be routed around gets routed around, and you find out the same week.
The repositories below are the parts of that work that stand on their own.

Every one runs offline, with no API key, and says what it doesn't prove.

---

### Measurement that can contradict its author

**[prereg-harness](https://github.com/zorionarrillaga/prereg-harness)**
A falsification harness built on the premise that the measuring apparatus is the thing most likely
to be wrong. Every specification is frozen by SHA-256 in an append-only, hash-chained registry
*before* anything runs. A null verdict is refused at the write unless it carries the smallest effect
it could have detected, because *"no edge found"* has to mean *"no edge above X found"*. Its
not-blind gate points the scorer at synthetic tapes with a known answer, and declines to certify
what twelve days can't support.
`68-check mutation suite · 34 further tests · chain verifies from genesis · no data required`

**[when-the-metric-lies](https://github.com/zorionarrillaga/when-the-metric-lies)**
A four-day futures backtest reported **+$12,071** on trades that had actually lost **−$8,035**. It
wasn't a look-ahead bug or an optimistic fill model: dropped UDP packets left cancelled orders
resting in the reconstructed book, and every standard defence in front of it passed. The writeup
derives why the error could only ever point one way, and ships the three guards built afterwards.
`51 tests · 0.09s · stdlib only`

### Agents that check themselves

**[llm-pipeline-checked](https://github.com/zorionarrillaga/llm-pipeline-checked)**
A nine-pass pipeline turning a lecture video into a knowledge graph, arranged so **no model output
reaches the next model until code has checked it.** The LLM passes are bracketed by deterministic
ones. A claim the extractor invented gets re-derived from the artifacts on disk, and becomes a
`fail` row instead of a graph node.
`13 tests · 2.7s · no network, no API key, mock backend`

**[agent-guardrails](https://github.com/zorionarrillaga/agent-guardrails)**
An agent that can take an irreversible action needs a gate that isn't the agent's own judgement. A
send guard that denies across four tool surfaces at once while leaving drafting alone. A test scoper
that picks suites from the git diff rather than from whatever felt relevant. A publish gate that
scans git history, because a scrubbed working tree over a dirty history still serves the original
bytes to anyone who clones.

**[said-so](https://github.com/zorionarrillaga/said-so)**
A check that refuses to believe an agent's sentence. It shipped the afternoon an agent wrote *"next
wake 14:45"* and never called the scheduler.

### Retrieval and tools

**[nris](https://github.com/zorionarrillaga/nris)**
A retrieval system over a research-paper corpus, built by reading the retrieval literature and
implementing it: RAPTOR, STORM, PaperQA2's reranking pass, HyDE. Cost governance sits in the call
path rather than in a policy document, so every paid call prices itself first, caches, and stops to
ask above a threshold.
`171 tests · 11s · sockets disabled in the harness, so no test can reach the network`

**[oas-execute-mcp](https://github.com/zorionarrillaga/oas-execute-mcp)**
A safety layer between a language model and a broker order. Seven tools over a swappable backend,
with the failure modes tested rather than assumed.

### Instrumenting the harness itself

**[harness-scheduler-probe](https://github.com/zorionarrillaga/harness-scheduler-probe)**
Mines an agent runtime's own session transcripts to compare every scheduling request against what
actually arrived. It found that the runtime silently rewrites any request under 60 seconds, and
quantizes delivery to the next whole minute. Together those inflate every request by up to a minute,
which makes the largest legal request the worst one to make. Then it corrects for it.
`20 tests · runs on a clean machine with no prior state`

---

### What is not here

These are components of a larger system that runs against a live broker account. The execution loop,
the broker adapter, the account state and the risk fuses aren't published and won't be, because
they're inseparable from live credentials and a funded account. What's here is the part that stands
on its own. **Read access to more can be arranged for a serious conversation.**

Also on this profile:
**[nouns-rot-verbs-hold](https://zorionarrillaga.github.io/nouns-rot-verbs-hold/)**, a field report
on what held and what didn't when an agent decided and submitted orders without per-trade approval.
And **[mole-deep](https://github.com/zorionarrillaga/mole-deep)**, a mobile-first game in one
self-contained HTML file, no build step, written in a month in a domain I hadn't worked in.

📍 Eibar, Basque Country · CET · remote · **zorionarrillaga@gmail.com**
