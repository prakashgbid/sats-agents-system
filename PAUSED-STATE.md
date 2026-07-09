# PAUSED-STATE — sats-agents-system

> **PAUSED 2026-07-08.** Focus shifted to Stolution. This is a lightweight archive doc — see §5 for related repos where the intent evolved.

## What this repo is

**SATS — Smart Agents Training System.** An open-source (MIT) TypeScript scaffold for a multi-LLM collaboration platform — the idea being to orchestrate ChatGPT, Gemini, Claude, and Llama together, have them internally debate, and reach democratic consensus so a single-model bias doesn't dominate decisions. The README pitches it as an enterprise-grade agent hierarchy (SME → Lead → Manager → Executive) with Qdrant vector memory, LangGraph.js orchestration, Langfuse observability, Redis queue, and Postgres metadata. Package name: `@sats/core`, version `0.1.0`, `publishConfig.access: public`.

The actual code shipped is a small scaffold — `SuperIntelligentAgent`, `DecisionEngine`, `OpenAIProvider`, `Logger`, and type definitions. The ambitious README describes a system that was never built beyond this initial scaffold.

## Where we paused

- **Last commit:** `f9fae9a feat: Initial SATS repository with multi-LLM collaboration system` — **2025-08-09 03:26 -0400**.
- **Total commits:** 1. Never touched again.
- **Branch:** `main` only.
- **PRs / issues:** 0 / 0.
- **State:** exploratory experiment, effectively abandoned at scaffold stage.

## To resume

If you find yourself back in this repo, decide first: **is SATS a real project, or was it a prototype that got subsumed by CAIA?**

The multi-LLM orchestration idea (agents debating, consensus decisions, hierarchical org) is now the space that `caia` occupies (`@caia/architect-kit`, `@caia/claude-spawner`, `@caia/critic`, `@caia/chain-runner`, `@caia/agent-contract-registry`, etc.). CAIA's approach is more Claude-first than multi-provider — but the underlying "agents collaborate under a governance layer" idea is the same.

Recommended path on resume:

1. **Read `caia`'s AGENTS.md and the multi-LLM primitives** — if what you want is already there, decide whether SATS is redundant.
2. **If SATS still has a distinct value** (e.g. public-npm publishable, MIT-licensed multi-provider debate — CAIA is private and Claude-centric), then decide whether to (a) build it out further, (b) rewrite from CAIA's `@caia/critic` + `@caia/chain-runner` primitives, or (c) archive and move on.
3. **If SATS is redundant** — archive on GitHub.

At pause, the operator's implicit judgment is: this was a spike that didn't survive. It sits pushed and untouched for ~11 months.

## To build (if resuming)

```bash
npm install
npm run typecheck   # tsc --noEmit
npm test            # jest — verify what's actually tested
npm run build       # tsc + typedoc
```

## Related repos — where the work continued

- **`caia`** — the current center of gravity for multi-agent / agent-orchestration work. Its `@caia/architect-kit`, `@caia/claude-spawner`, `@caia/critic`, `@caia/chain-runner`, `@caia/agent-contract-registry`, `@caia/reuse-searcher` packages together supply most of what SATS's README described — but as a private, Claude-first monorepo rather than a public multi-provider system.
- **`prakash-framework`** — sibling exploratory repo, also from ~early 2026, similarly untouched. Likely another spike in the same design space.
- **`omnimind`** — earlier autonomous-AI experiment (deprecated in this pause pass, superseded by `caia`).

## Notes for future me

- **The public/MIT positioning is the only unique thing here.** CAIA is private. If open-source multi-agent tooling ever matters, this repo's positioning is where to restart — but rewrite from CAIA's primitives, don't try to build up from the current scaffold.
- **The stack in the README is aspirational.** LangGraph, Qdrant, Langfuse, Redis, Postgres, K8s — none of it is wired in the actual code. The `src/` tree has ~5 files. Don't take the README at face value.
- **License is MIT.** If you archive, keep it MIT — the license was an intentional signal.

*Written 2026-07-08 during pause pass.*
