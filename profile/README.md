# PerformanceOD

**Practice automation powered by OpenClaw + Claude Code + Main Branch.**

---

We run 7 AI agents on a single OpenClaw gateway across a live business. This is the repo where we share what we build — tools, patterns, and architecture decisions from real operations, not theory.

---

## The Agent Stack

```
Iris (CEO — strategy, dispatch)
  ├── Netra     Domain agent #1
  ├── Amara     Domain agent #2
  ├── Maya      Workflows + marketing + distribution
  ├── Bodha     Specialty domain agent
  ├── Igor      Background research + overnight mining (invisible)
  └── Vani      Content creation (invisible)
```

Each agent has its own workspace, its own domain expertise, and its own memory scope. Corrections to one compound across all of them.

## The Memory Stack

| Layer | What It Does | Backend |
|-------|-------------|---------|
| **sqlite-vec** | Vector search across all knowledge | embeddinggemma-300m, 768 dims, ~56K chunks/agent |
| **Lossless Claw** | Saves every message — nothing lost to compaction | SQLite DAG with layered summaries |
| **Salience Scoring** | Ranks knowledge by usage frequency + recency + authority | Custom SQLite + cron sync |
| **File Memory** | Curated long-term memory, daily logs, cross-agent corrections | Markdown in version-controlled repos |

Salience is our contribution — frequency-based memory scoring inspired by [SpazTaz](https://github.com/spastasm) in the [Alex Finn](https://x.com/alexfinndev) community. It tracks what knowledge your agents actually use and surfaces the important stuff first.

## Tools

| Layer | What It Does |
|-------|-------------|
| **Firecrawl** | Authenticated web scraping via remote browser sandboxes. Persistent login profiles. |
| **MLX Whisper** | Apple Silicon accelerated transcription for mining video content |
| **Main Branch** | Claude Code engine — skills, reference structure, compound context |

## Community Tools

Open-source tools proven in our operations, packaged for anyone:

| Tool | What It Does |
|------|-------------|
| [**Salience Memory**](https://github.com/PerformanceOD/community-tools/tree/main/salience-memory) | Memory scoring system for AI agents. Tracks what matters, lets the rest fade. |
| *More coming* | Each tool is self-contained, reversible, and battle-tested. |

## Philosophy

Build it. Run it. Break it. Fix it. Share it.

Everything here runs in a live business first. If it works under real operational pressure, it gets packaged as a community tool. If it doesn't, it gets fixed or killed. Nothing ships as theory.

---

*Also known as Open Source OD / OSOD as the community evolves.*

[performanceod.com](https://performanceod.com)
