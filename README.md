<div align="center">

# Duncan MacKinnon

**Computing @ Queen's University**

[duncanmackinnon.xyz](https://duncanmackinnon.xyz)

</div>

---

I build AI infrastructure, developer tools and software around
problems I find interesting. Lately, I've been particularly
interested in inference efficiency, model evaluation and the
engineering behind agentic systems.

## Selected Projects

### [Orchize](https://github.com/duncanmackinnon/orchize-core)
*AI execution infrastructure*

Started as an attempt to get more out of the AI coding tools
I was already paying for. Evolved into a local-first execution
runtime with zero-token model routing, quota-aware scheduling,
deterministic execution and output verification.

<table>
<tr>
<td align="center" width="50%">
<h2>42.9%</h2>
Lower simulated cost<br>per accepted outcome
</td>
<td align="center" width="50%">
<h2>39.1%</h2>
Lower simulated<br>mean latency
</td>
</tr>
</table>

<sub>18-case paired offline benchmark against an always-strong
policy, at identical acceptance rates. Simulated results do not
guarantee live provider savings.</sub>

[Source](https://github.com/duncanmackinnon/orchize-core) ·
[Architecture](https://github.com/duncanmackinnon/orchize-core/blob/main/docs/ARCHITECTURE.md) ·
[Benchmark Report](https://github.com/duncanmackinnon/orchize-core/blob/main/docs/benchmarks/outcome-economics.md)

---

### [VibeCheckResume](https://github.com/duncanmackinnon/vibecheckresume)
*Applied AI & document intelligence*

An end-to-end job-search workspace with layout-aware document
ingestion, evidence-backed résumé analysis, LaTeX generation
and application tracking. Built with private storage,
database-level access controls and automated testing.

[Source](https://github.com/duncanmackinnon/vibecheckresume) ·
[Architecture](https://github.com/duncanmackinnon/vibecheckresume/blob/main/docs/ARCHITECTURE.md) ·
[Verification](https://github.com/duncanmackinnon/vibecheckresume/blob/main/docs/VERIFICATION.md)

---

### [Note KB](https://github.com/duncanmackinnon/note-kb)
*Information retrieval & knowledge systems*

An exploration of how handwritten notes, lecture recordings
and knowledge graphs can work together. Combines BM25 retrieval,
timestamped audio citations and prerequisite graphs while
maintaining a strict separation between recorded evidence
and AI-generated interpretations.

[Source](https://github.com/duncanmackinnon/note-kb) ·
[Architecture](https://github.com/duncanmackinnon/note-kb/blob/main/docs/architecture.md) ·
[Evaluation](https://github.com/duncanmackinnon/note-kb/blob/main/docs/evaluation.md)

---

### [Mafia with Agents](https://github.com/duncanmackinnon/mafia-with-agents)
*Multi-agent & real-time systems*

A multiplayer social deduction game where AI agents reason
with incomplete information, bluff and interact with humans.
Features server-authoritative game state, evidence-linked
agent beliefs, real-time voice and budget-constrained inference.

Agent regression suite: **200 tactical fixtures across
40 scenario families.**

[Source](https://github.com/duncanmackinnon/mafia-with-agents) ·
[Game Engine](https://github.com/duncanmackinnon/mafia-with-agents/blob/main/src/domain/multiplayerEngine.ts) ·
[Agent Evaluation](https://github.com/duncanmackinnon/mafia-with-agents/blob/main/evals/README.md)

---

## Currently Exploring

`Recursive Language Models` `Inference Efficiency`
`Model Evaluation` `Agent Behaviour`

I document the engineering decisions, experiments and
trade-offs behind my work on my personal website.

---

<div align="center">

**[duncanmackinnon.xyz](https://duncanmackinnon.xyz)**

</div>
