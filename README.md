# prompt-master

**A Claude AI skill that generates production-ready prompts for any AI tool — with full software architecture and system design pattern awareness built in.**

Drop `SKILL.md` into your Claude project and Claude will instantly know how to write optimized prompts for 30+ AI tools, while also naming the right design patterns for any engineering task.

---

## What it does

Most prompt generators are tool-agnostic and architecture-blind. `prompt-master` is neither.

**Tool-aware:** It knows the exact syntax, quirks, and failure modes of every major AI tool — from Claude and GPT to Midjourney, Cursor, ComfyUI, Devin, and 25+ others. It routes to the right template automatically.

**Architecture-aware:** It contains a compiled catalog of **~340 design patterns** across 8 tiers — GoF, Fowler, Kleppmann, Azure Cloud, microservices.io, Enterprise Integration Patterns, Game Programming Patterns, and System Design interview archetypes. When you ask it to build a prompt for an engineering task, it names the right patterns explicitly rather than leaving things vague.

---

## Quick start

1. Create a new [Claude Project](https://claude.ai) (or open an existing one)
2. Upload `SKILL.md` to the project's knowledge base
3. Start a conversation. Claude will automatically detect when to use the skill.

**Trigger phrases:**
> "Write me a prompt for Cursor to refactor this function"
> "Create a Midjourney prompt for a sci-fi cityscape"
> "Build a Claude Code prompt to add auth to my Express app"
> "Generate a prompt to design a rate-limited notification system"

---

## Supported tools

### LLMs & Chat
| Tool | Notes |
|---|---|
| Claude (claude.ai / API / Claude 4.x) | XML tags, Opus over-engineering fix, WHY reasoning |
| ChatGPT / GPT-5.x | Output contract, verbosity control |
| o3 / o4-mini | Short-only, no CoT, zero-shot first |
| Gemini 2.x / 3 Pro | Long-context, citation hallucination guard |
| Qwen 2.5 / Qwen3 | Thinking vs non-thinking mode split |
| DeepSeek-R1 | Reasoning-native, `<think>` tag handling |
| MiniMax M2.7 / M2.5 | 1M context, temperature 0–1 enforcement |
| Llama / Mistral | Flat structure, explicit instruction |
| Ollama | Model-specific routing, Modelfile system prompt |

### Coding & Agentic AI
| Tool | Notes |
|---|---|
| Claude Code | Stop conditions, scope locks, sequential prompts |
| Cursor / Windsurf | File anchor, "done when:", scope control |
| GitHub Copilot | Signature-first, no ambiguity |
| Devin / SWE-agent | Starting/target state, forbidden actions list |
| Bolt / v0 / Lovable | Anti-bloat, stack spec, component boundaries |
| Figma Make / Google Stitch | Design-to-code, Material Design 3 |
| Antigravity (Gemini IDE) | Outcome-first, browser verification steps |

### Image AI
| Tool | Notes |
|---|---|
| Midjourney | Descriptor syntax, parameters, `--no` negatives |
| DALL-E 3 | Prose, foreground/midground/background |
| Stable Diffusion | `(word:weight)`, CFG, steps, mandatory negatives |
| SeeDream | Style-first, mood descriptors |
| ComfyUI | Positive + Negative split, checkpoint-aware |

### 3D, Video, Voice, Workflow
| Tool | Notes |
|---|---|
| Meshy / Tripo / Rodin | Style + topology + export format |
| Unity AI / BlenderGPT | Editor-specific, Python script output |
| Sora / Runway / Kling / LTX Video / Dream Machine | Cinematic language, camera movement |
| ElevenLabs | SSML-like markers, emotion, pacing |
| Zapier / Make / n8n | Trigger → action → field mapping |
| Perplexity / Manus AI | Orchestrator-first, artifact type, verification checkpoints |
| Browser Agents (Atlas, Comet, Claude in Chrome) | Outcome-only, permission boundaries, stop conditions |

---

## Design pattern catalog (8 tiers, ~340 patterns)

The skill has the full pattern catalog inlined — no extra files needed.

| Tier | Source | Coverage |
|---|---|---|
| **1 — GoF** | Gang of Four + SourceMaking | 26 code-level patterns (Creational, Structural, Behavioral) |
| **2 — Fowler PoEAA** | Patterns of Enterprise Application Architecture | 51 enterprise patterns (ORM, MVC, Repository, Unit of Work…) |
| **3 — Kleppmann DDIA** | Designing Data-Intensive Applications | 36 data patterns (Replication, Consensus, CDC, MVCC, Raft…) |
| **4 — System Design** | Grokking, TechTakshila, Johnson, DeSantis, Liu | ~45 interview-proven patterns (Consistent Hashing, Rate Limiting, Fan-Out, Trie, Snowflake ID…) |
| **5 — Cloud / Microservices** | Azure Architecture Center + microservices.io | ~75 patterns (Circuit Breaker, Saga, Outbox, Strangler Fig, BFF…) |
| **6 — EIP** | Hohpe & Woolf Enterprise Integration Patterns | All 65 messaging patterns (Content-Based Router, Aggregator, Scatter-Gather…) |
| **7 — Game Programming** | Robert Nystrom | 19 patterns (Game Loop, ECS/Component, Object Pool, Dirty Flag…) |
| **8 — Architecture Styles** | Industry standard | 25+ styles + Frontend + DevOps patterns |

### Anti-patterns flagged automatically
God Object, Tight Coupling, Distributed Monolith, Shared Database anti-pattern, N+1 Query, Chatty Interface, Anemic Domain Model, Big Ball of Mud, Premature Optimisation, Shotgun Surgery, Magic Numbers

---

## How it works

The skill uses a **three-zone structure:**

```
PRIMACY ZONE    → Identity, hard rules, output format (read first, highest weight)
MIDDLE ZONE     → Tool routing, diagnostics, design patterns, memory block
RECENCY ZONE    → Verification checklist before output (read last, second highest weight)
```

This exploits LLM attention patterns — critical instructions at the top AND bottom survive long context better than instructions buried in the middle.

### Intent extraction (silent, every time)
Before writing any prompt, the skill silently extracts 9 dimensions: Task, Target tool, Output format, Constraints, Input, Context, Audience, Success criteria, Examples. Missing critical dimensions trigger clarifying questions (max 3).

### Design pattern routing
When the task involves engineering, the skill identifies the right tier and names the pattern explicitly in the generated prompt — e.g. instead of "use caching", it writes "implement a Cache-Aside pattern with Redis, with LRU eviction and a 5-minute TTL."

---

## File structure

```
prompt-master/
├── SKILL.md          ← Drop this into your Claude project. Everything is here.
└── README.md         ← This file
```

The entire skill — tool routing, design patterns, diagnostics, all 8 tiers — lives in one file. No external dependencies, no separate reference files to load.

---

## Sources compiled into the pattern catalog

Pattern data was scraped and compiled from:

- [refactoring.guru](https://refactoring.guru/design-patterns) — GoF catalog
- [sourcemaking.com](https://sourcemaking.com/design_patterns) — Extended GoF + anti-patterns
- **Design Patterns** — Gang of Four (Gamma, Helm, Johnson, Vlissides)
- **Patterns of Enterprise Application Architecture** — Martin Fowler
- **Designing Data-Intensive Applications** — Martin Kleppmann
- **Enterprise Integration Patterns** — Gregor Hohpe & Bobby Woolf
- **Game Programming Patterns** — Robert Nystrom (free at [gameprogrammingpatterns.com](https://gameprogrammingpatterns.com))
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/patterns/) — 42 cloud patterns
- [microservices.io](https://microservices.io/patterns/) — Chris Richardson's pattern language
- [github.com/DovAmir/awesome-design-patterns](https://github.com/DovAmir/awesome-design-patterns) — curated list
- **Grokking the System Design Interview** — Design Gurus
- **System Design Interview** — Richard Johnson
- **System Design Interview Fundamentals** — Rylan Liu
- **System Design Interview: The Ultimate Guide** — Liam DeSantis
- **System Design Interviews** — TechTakshila

---

## Contributing

PRs welcome. If you find a pattern missing from any tier, or a tool that needs its own routing section, open an issue or submit a PR directly to `SKILL.md`.

---

## License

MIT — use freely, modify freely, attribute appreciated.
