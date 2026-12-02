<div align="center">

# Duncan MacKinnon

Computing @ Queen's University · [duncanmackinnon.xyz](https://duncanmackinnon.xyz)

</div>

I build AI infrastructure, developer tools and software around problems I find interesting. My current interests are inference efficiency, model evaluation and agentic systems.

## Selected Projects

### [Orchize](https://github.com/duncanmackinnon/orchize-core)

Started as an attempt to get more out of the AI coding tools I was already paying for. Evolved into a local-first execution runtime with zero-token routing, quota-aware scheduling, deterministic execution and output verification.

**42.9%** lower simulated cost per accepted outcome · **39.1%** lower simulated mean latency · **0** LLM tokens for route admission

*18-case offline benchmark against an always-strong policy, with identical acceptance rates. Simulated results are not guaranteed live savings.*

[Case Study](https://duncanmackinnon.xyz/studies/orchize) /
[Source](https://github.com/duncanmackinnon/orchize-core) /
[Architecture](https://github.com/duncanmackinnon/orchize-core/blob/main/docs/ARCHITECTURE.md) /
[Benchmark Report](https://github.com/duncanmackinnon/orchize-core/blob/main/docs/benchmarks/outcome-economics.md)

### [VibeCheckResume](https://github.com/duncanmackinnon/vibecheckresume)

An end-to-end job-search workspace with layout-aware document ingestion, evidence-backed résumé analysis, LaTeX generation and application tracking. Built with private storage, database-level access controls and automated testing.

[Case Study](https://www.duncanmackinnon.xyz/studies/resume-analyzer) /
[Source](https://github.com/duncanmackinnon/vibecheckresume) /
[Architecture](https://github.com/duncanmackinnon/vibecheckresume/blob/main/docs/ARCHITECTURE.md) /
[Verification](https://github.com/duncanmackinnon/vibecheckresume/blob/main/docs/VERIFICATION.md)

### [Note KB](https://github.com/duncanmackinnon/note-kb)

An exploration of how handwritten notes, lecture recordings and knowledge graphs can work together. Combines BM25 retrieval, timestamped audio citations and prerequisite graphs while preserving the distinction between recorded evidence and AI-generated interpretations.

[Case Study](https://www.duncanmackinnon.xyz/studies/lecture-workspace) /
[Source](https://github.com/duncanmackinnon/note-kb) /
[Architecture](https://github.com/duncanmackinnon/note-kb/blob/main/docs/architecture.md) /
[Evaluation](https://github.com/duncanmackinnon/note-kb/blob/main/docs/evaluation.md)

### [Mafia with Agents](https://github.com/duncanmackinnon/mafia-with-agents)

A multiplayer social deduction game where AI agents reason with incomplete information, bluff and interact with humans. Built around server-authoritative game state, evidence-linked agent beliefs, real-time voice and budget-constrained inference.

**200 tactical regression fixtures across 40 scenario families.**

[Case Study](https://www.duncanmackinnon.xyz/studies/nightfall) /
[Source](https://github.com/duncanmackinnon/mafia-with-agents) /
[Game Engine](https://github.com/duncanmackinnon/mafia-with-agents/blob/main/src/domain/multiplayerEngine.ts) /
[Agent Evaluation](https://github.com/duncanmackinnon/mafia-with-agents/blob/main/evals/README.md)

### [MusiCue](https://github.com/duncanmackinnon/musicue)

A music-guessing game built around progressively revealing individual instrument layers. Combines Demucs and PyTorch source separation, sample-aligned Web Audio playback, automated audio processing and server-authoritative game state.

Includes private media delivery, reproducible audio fixtures and cross-browser testing.

[Case Study](https://www.duncanmackinnon.xyz/studies/musicue) /
[Source](https://github.com/duncanmackinnon/musicue) /
[Technical Documentation](https://github.com/duncanmackinnon/musicue/blob/main/README.md) /
[Implementation Plan](https://github.com/duncanmackinnon/musicue/blob/main/PLAN.md)


## Currently Exploring

`Recursive Language Models` `Inference Efficiency` `Model Evaluation` `Agent Behaviour`

I document the engineering decisions, experiments and trade-offs behind my work on my [personal website](https://duncanmackinnon.xyz).
