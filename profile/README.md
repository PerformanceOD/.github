# PerformanceOD

**Practice automation for independent eyecare and aesthetics. Built by a practicing O.D., not a marketing agency.**

---

Independent optometrists are locked out of practice automation. The major PMS companies refuse API access. Corporate chains get integrated systems while private practices manually enter patient data three times per specialty. Dentists have had this for years. Now it's our turn.

PerformanceOD builds the systems that connect everything: patient workflows, staff SOPs, membership communities, AI agents, and the integrations tying it all together.

---

## The Stack

Every tool here runs in a live practice. Nothing is theoretical.

| Layer | What | Role |
|-------|------|------|
| **Foxfire PMS** | Practice management | Scheduling, billing, clinical docs. The PMS that said yes when 12 others said no. |
| **GoHighLevel** | Marketing + automation | Patient communication, drip campaigns, funnels, workflow triggers |
| **7 AI Agents** | Internal operations | Domain-specific agents for eyecare, aesthetics, marketing, VT, research, content |
| **Salience Memory** | Knowledge scoring | Tracks what knowledge agents actually use. Frequently-accessed files surface first. |
| **Lossless Context** | Anti-compaction | Every conversation preserved. Agents never forget mid-session. |
| **Vector Search** | Knowledge retrieval | 56K chunks per agent across clinical, operational, and marketing reference |
| **Firecrawl** | Web intelligence | Authenticated web scraping, competitor research, content mining |

## The Agents

```
Iris (CEO — strategy, dispatch)
  ├── Netra     Clinical eyecare + Foxfire PMS
  ├── Amara     Clinical aesthetics + AestheticsPro
  ├── Maya      GHL workflows + marketing + content distribution
  ├── Bodha     Vision therapy + Sanet methodology
  ├── Igor      Background research + overnight mining
  └── Vani      Content creation — blogs, reels, carousels, landing pages
```

Each agent has its own memory, its own domain expertise, and its own knowledge scope. Corrections to one compound across all of them.

## The Memory Stack

| Component | What It Does | Backend |
|-----------|-------------|---------|
| **sqlite-vec** | Vector search across all knowledge | embeddinggemma-300m, 768 dims, ~56K chunks/agent |
| **Lossless Claw** | Saves every message — nothing lost to compaction | SQLite DAG with layered summaries |
| **Salience Scoring** | Ranks knowledge by usage frequency + recency + authority | Custom SQLite + cron sync |
| **File Memory** | Curated long-term memory, daily logs, cross-agent corrections | Markdown in version-controlled repos |

The salience system was inspired by [SpazTaz](https://github.com/spastasm) in the [Alex Finn](https://x.com/alexfinndev) community — frequency-based recall scoring modeled on how human neural pathways strengthen with use.

## Who This Is For

Independent practitioners who:
- Run a private practice (optometry, aesthetics, or both)
- Are frustrated by closed PMS ecosystems and generic SaaS
- Want the automation that corporate chains have, built for their scale
- Believe AI should work for the practice, not replace the practitioner

## Community Tools

Open-source tools proven at our practice, packaged for yours:

| Tool | What It Does |
|------|-------------|
| [**Salience Memory**](https://github.com/PerformanceOD/community-tools/tree/main/salience-memory) | Memory scoring system for AI agents. Tracks what matters, lets the rest fade. |
| *More coming* | Each tool is self-contained, reversible, and practice-tested. |

## The Thesis

Your software company said no. Foxfire said yes.

Dentists have GHL communities, integrated PMS systems, and automation ecosystems. Optometry has almost nothing. PerformanceOD fills that gap — not as a marketing agency, but as a practice automation company that builds, proves, and shares the systems that make independent practices competitive.

Everything here is built at [IVA — Integrated Vision & Aesthetics](https://ivaeyecare.com), a live eyecare and aesthetics practice. If it doesn't work in our chairs, it doesn't ship.

---

*Also known as Open Source OD / OSOD as the community evolves.*

[performanceod.com](https://performanceod.com)
