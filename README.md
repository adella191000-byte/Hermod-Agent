# Hermod — Autonomous Familiar Agent

> The messenger for your digital workflow.

Hermod is an autonomous AI agent that lives in your Telegram. It remembers across sessions, drives a real browser, runs terminal commands, writes code, and orchestrates 80+ tools through natural conversation.

Named for the Norse messenger of the gods. Built for the modern operator.

---

## Capabilities

- **Terminal & Files** — runs shell commands, reads/edits files, manages background processes under explicit safety scopes.
- **Stealth Browser** — driven by a stealth Chromium with persistent profiles. Logs in, fills forms, scrapes data, signs nothing without consent.
- **Persistent Memory** — remembers user preferences, environment quirks, and project conventions across every session. Compact, declarative, queryable.
- **Skills Registry** — reusable procedural workflows. Learns a recipe once, recalls it next time. 50+ skills in production.
- **Multi-Model Router** — heavy reasoning to flagship models, auxiliary tasks to lightweight tiers. Cost-aware, capability-aware, swappable.
- **Bilingual Native** — Indonesian and English with code-switching. Built for users underserved by English-only assistants.

---

## Architecture

A model-agnostic runtime with an OpenAI-compatible router at its core.

Every conversation enters the agent loop. Tasks are classified by complexity tier, then dispatched to the appropriate model through the router. Tool calls execute in a sandboxed runtime; results return to the loop until the agent decides the task is done.

| Tier | Purpose |
|------|---------|
| Main | Heavy reasoning, multi-step planning, code generation |
| Auxiliary | Title generation, search rewriting, conversation compression |
| Triage | Routing decisions, intent classification, light summaries |
| Coder | Refactor, debug, code review on real codebases |

### Sample provider config

```yaml
custom_providers:
  - name: agent-router
    base_url: https://router.example.com/v1
    models: [claude-opus, claude-haiku, glm-5, mimo-v2.5]

tiers:
  main:        flagship-reasoning
  auxiliary:   mimo-v2.5      # planned
  triage:      glm-5-flash
  coder:       fast-coding

tools: 80
skills: 50
memory: sqlite + fts5
```

---

## Why MiMo

Currently routing through Claude (Opus, Haiku) and GLM-5 across tiers. Integrating MiMo V2.5 unlocks three concrete wins:

1. **Auxiliary tier** — high-volume cost-sensitive tasks like title generation, conversation compression, and search rewriting. MiMo's pricing fits this tier precisely.
2. **Coder tier benchmark** — A/B test MiMo V2.5 against Claude Haiku on real refactor, debug, and code-review tasks. Publish results to the community.
3. **Reasoning evaluation** — validate MiMo's flagship reasoning model on production multi-step tasks. Compare against Claude Opus on plan quality, tool selection, and final task completion.

Direct integration via OpenAI-compatible API drops into the router config in a single file change.

---

## Stack at a glance

- **Runtime**: Hermes Agent (Python, async)
- **Surfaces**: Telegram (primary), CLI, web (planned)
- **Models**: Claude Opus/Haiku, GLM-5, MiMo V2.5 (planned)
- **Browser**: stealth Chromium with persistent profiles
- **Tools**: native registry, custom MCP servers, SQLite-backed persistent memory
- **Deployment**: VPS, systemd-managed gateway

---

## Roadmap

| Stage | What |
|-------|------|
| Now | Single-user production. Daily-driver in Telegram. Self-dogfooded across research, dev work, and ops automation. |
| Q3 2026 | MiMo V2.5 integration as auxiliary and coder tier providers. A/B benchmarks against incumbents. Public results. |
| Q4 2026 | Indonesian developer beta, invite-only. 50–100 developers. Local-language UX, persistent memory, mobile-first Telegram surface. |
| 2027 | Public skill marketplace. Community-contributed skills with versioning, signing, and cost-tier hints. |

---

## Landing page

A live landing page is included in this repo: open `index.html` in any browser, or deploy as a static site to Cloudflare Pages, Vercel, Netlify, or GitHub Pages.

---

## License

MIT
