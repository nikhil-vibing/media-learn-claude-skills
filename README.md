# 🧠 Media-Learn Claude Skills

> A curated library of **Claude Skills**, **AI agent personalities**, and a **research-first execution engine** — purpose-built for media, content, branding, and engineering workflows.

This repository packages two things you can drop straight into [Claude Code](https://claude.com/claude-code) (or adapt for Cursor, Aider, Windsurf, Gemini CLI, and others):

1. **Skills** (`.skill` packages) — self-contained, single-shot pipelines that take a brief and produce a polished deliverable (a script, a copy deck, a brand book, a carousel, a content bible).
2. **Agents** (`.md` personalities) — 180+ specialized AI personas spanning engineering, marketing, design, product, game-dev, and more.

Everything here is research-grounded: most skills first study the *proven masters* of a field, extract their patterns, then apply those patterns to your specific context and goal.

---

## 📑 Table of Contents

- [What's Inside](#-whats-inside)
- [Repository Structure](#-repository-structure)
- [Quick Start](#-quick-start)
- [The Skills](#-the-skills)
  - [`Claude_skills/` — v1 library](#claude_skills--v1-library)
  - [`Claude_skills_v2/` — refined editions](#claude_skills_v2--refined-editions)
  - [v1 vs v2](#v1-vs-v2)
- [The Agents](#-the-agents)
  - [The Agency (agency-agents)](#the-agency-agency-agents)
  - [Knuth Coder](#knuth-coder)
- [How Skills Work](#-how-skills-work)
- [Installing & Using](#-installing--using)
- [Contributing](#-contributing)
- [Credits & License](#-credits--license)

---

## ✨ What's Inside

| Category | Count | Format | Purpose |
|---|---|---|---|
| **v1 Skills** | 16 `.skill` files | Zipped `SKILL.md` + references | Content, copy, branding & teaching pipelines |
| **v2 Skills** | 5 `.skill` files | Zipped `SKILL.md` + references | Refined, tightened editions of the core engines |
| **Agency Agents** | 181 `.md` files | Markdown personas | Drop-in specialists across 16 disciplines |
| **Knuth Coder** | 1 `.md` agent | Markdown persona | Correctness-first, literate algorithmic engineering |

---

## 🗂 Repository Structure

```
Skills/
├── README.md                         ← you are here
├── Claude_skills/                    ← v1 skill library + agents
│   ├── *.skill                       ← 16 zipped skill packages
│   ├── agents/
│   │   └── knuth_coder.md            ← Knuth-grade algorithmic engineer agent
│   └── AI-Research/
│       ├── agency-agents/            ← 181 specialist agent personas (16 categories)
│       │   ├── engineering/          ← 23 agents (backend, frontend, SRE, security…)
│       │   ├── marketing/            ← 26 agents (growth, SEO, content, social…)
│       │   ├── game-development/     ← 19 agents (Unity, Unreal, Godot, Roblox)
│       │   ├── specialized/          ← 23 niche/cross-functional agents
│       │   ├── strategy/             ← 16 agents + runbooks & playbooks
│       │   ├── integrations/         ← Cursor, Aider, Windsurf, Copilot, etc.
│       │   ├── design/ sales/ product/ testing/ support/ paid-media/
│       │   ├── project-management/ spatial-computing/ examples/ scripts/
│       │   ├── README.md  CONTRIBUTING.md  LICENSE
│       └── agency-agents.zip         ← archived snapshot of the agency
└── Claude_skills_v2/                 ← refined editions of 5 core skills
    └── *.skill
```

---

## 🚀 Quick Start

### Use a Skill in Claude Code

`.skill` files are **zip archives** containing a `SKILL.md` (the instructions Claude follows) plus optional `references/`. To install one:

```bash
# Unzip a skill into your Claude Code skills directory
unzip Claude_skills/copywriter.skill -d ~/.claude/skills/

# It will expand to ~/.claude/skills/copywriter/SKILL.md
```

Then invoke it in a session by describing the task — Claude auto-triggers the right skill based on its description, or you can call it explicitly:

```
/copywriter write landing-page copy for my SaaS onboarding tool
```

### Use an Agent in Claude Code

```bash
# Copy agent personas into your Claude Code agents directory
cp -r Claude_skills/AI-Research/agency-agents/* ~/.claude/agents/
cp Claude_skills/agents/knuth_coder.md ~/.claude/agents/

# Then activate one in a session:
# "Activate the Frontend Developer agent and build me a React data table"
```

> 💡 **Inspect a skill without installing it:** `unzip -p Claude_skills/master.skill "*/SKILL.md"` prints the instructions to stdout.

---

## 🧩 The Skills

Each skill is a **single-shot pipeline**: give it an input, it runs research → analysis → build → deliver, pausing only where it needs your approval. Most produce a tangible artifact (a `.docx`, an HTML carousel, a finished script).

### `Claude_skills/` — v1 library

| Skill | What it does |
|---|---|
| **`master`** | Research-first execution engine. Finds the proven masters of *any* field, studies their methods, extracts shared patterns, and applies them to your context + goal. Domain-agnostic — careers, content, fundraising, learning, design, sales. |
| **`ai-content-engine`** | Full-stack AI-content pipeline: researches a real audience pain, discovers & verifies the AI tool that solves it, then writes a story-driven script (5 Rules + PAST framework) for non-technical audiences. |
| **`storyteller-engine`** | 60–90s short-form video script engine for AI/tech creators. Three-layer system (Natural Script + 5 Rules + PAST) with two creator blueprints (Deep Dive, Cascading Loop). Outputs in Hinglish or US English. |
| **`copywriter`** | Brand copywriting engine. From a brand input → a polished copy deck with 3 strategic directions, grounded in competitor research and user-language mining. Landing pages, ads, taglines, emails, sales pages. |
| **`brand-builder`** | End-to-end brand identity builder: market research → positioning → philosophy → a deliverable `.docx` brand-guidelines document. |
| **`content-engineer`** | Builds a complete content-production "bible" for any content type on any platform — current algorithm, KPIs, proven master patterns — delivered as a `.docx` playbook. |
| **`carousel-creator`** | Turns a Markdown file into social-media-ready carousel slides (LinkedIn, Instagram, X) as a fully interactive, exportable HTML artifact. |
| **`linkedin-scripter`** | World-class LinkedIn post/carousel/article writer. Combines baked-in master patterns (Welsh, Alić, Bloom, Cole) with live platform intelligence. QUICK and RESEARCH modes. |
| **`reel-scripter`** | Instagram Reels / Shorts / TikTok script generator. Beat-synced, hook-optimized, inspired by Hormozi, Varun Mayya, Gadzhi, Dan Koe, Nas Daily. QUICK and RESEARCH modes. |
| **`enterprise-trainer`** | Builds a complete enterprise-training business: market research → framework → curriculum → business model → GTM, delivered as a `.docx` business plan. |
| **`tech-explainer-engine`** | Translates any technical concept into non-technical teaching material — 3 explanation angles with analogies, business impact, and objection-handling scripts. |
| **`jessica-walsh-klypp`** | Art-direction & design-brainstorming persona modeled on Jessica Walsh (&Walsh) for social-media creative direction. |

> The library also includes `(1)`-suffixed duplicate snapshots of `ai-content-engine`, `content-engineer`, `master`, and `reel-scripter` (alternate/earlier versions kept for reference).

### `Claude_skills_v2/` — refined editions

Tightened, re-engineered versions of the five core engines:

- **`master`** — sharper research-first execution engine
- **`ai-content-engine`** — streamlined audience → solution → script pipeline
- **`content-engineer`** — leaner content-bible builder
- **`copywriter`** — refined copy-deck pipeline
- **`storyteller-engine`** — three-layer scripting system, updated

### v1 vs v2

- **v1 (`Claude_skills/`)** is the broad library — 16 skills covering the full media/content/branding/teaching surface.
- **v2 (`Claude_skills_v2/`)** contains improved editions of the five most-used engines, with tighter prompts and cleaner pipelines.

If a skill exists in both folders, **prefer the v2 edition**.

---

## 🎭 The Agents

### The Agency (agency-agents)

181 specialized agent personas — each a deep-domain expert with its own identity, workflow, deliverables, and success metrics. Spread across 16 categories:

| Category | Agents | Examples |
|---|---|---|
| **engineering** | 23 | backend-architect, frontend-developer, sre, security-engineer, database-optimizer, devops-automator, solidity-smart-contract-engineer |
| **marketing** | 26 | growth-hacker, content-creator, app-store-optimizer, carousel-growth-engine, SEO specialists, social strategists |
| **specialized** | 23 | cross-functional & niche experts |
| **game-development** | 19 | Unity, Unreal Engine, Godot, Roblox Studio specialists |
| **strategy** | 16 | + `runbooks/`, `playbooks/`, `coordination/` |
| **integrations** | 12 | Cursor, Aider, Windsurf, GitHub Copilot, Gemini CLI, OpenCode, MCP-memory, Claude Code, Antigravity |
| **design** | 8 | UI/UX, brand, visual specialists |
| **sales** | 8 | outbound, enablement, closing |
| **testing** | 8 | QA, automation, performance |
| **paid-media** | 7 | ad-platform & performance-marketing specialists |
| **support** | 6 | customer success & success-ops |
| **spatial-computing** | 6 | AR/VR/XR |
| **project-management** | 6 | delivery & coordination |
| **product** | 4 | PM, research, discovery |
| **examples** | 6 | usage examples |
| **scripts** | — | `convert.sh` / `install.sh` for multi-tool installs |

Each agent file follows a consistent shape: **Identity & personality → Core mission → Workflows → Technical deliverables (with code) → Success metrics → Communication style.** See `agency-agents/README.md` and `agency-agents/CONTRIBUTING.md` for the full catalog and authoring guide.

### Knuth Coder

`Claude_skills/agents/knuth_coder.md` — an algorithmic-engineering agent distilled from Donald Knuth's *The Art of Computer Programming* (Vols. 1–4A). Use it when **correctness, algorithmic efficiency, and rigor** matter more than speed: core algorithms, hot inner loops, numerical/combinatorial routines, data-structure design, or any code you want provably correct, complexity-analyzed, and literately documented.

> *"Programs are meant to be read by humans and only incidentally for computers to execute."*

---

## ⚙️ How Skills Work

A `.skill` file is just a zip with this internal layout:

```
copywriter/
├── SKILL.md            ← YAML frontmatter (name + description) + the full pipeline
└── references/         ← optional supporting docs the skill loads on demand
    └── *.md
```

The **`description`** in the frontmatter is what Claude uses to decide *when* to auto-trigger the skill — it's deliberately keyword-rich. The body of `SKILL.md` defines the persona, the pipeline phases, and the output format.

To peek at any skill's instructions:

```bash
unzip -p Claude_skills/storyteller-engine.skill "*/SKILL.md" | less
```

---

## 📥 Installing & Using

### With Claude Code (recommended)

```bash
# Skills
for f in Claude_skills_v2/*.skill; do unzip -o "$f" -d ~/.claude/skills/; done
for f in Claude_skills/*.skill;    do unzip -o "$f" -d ~/.claude/skills/; done

# Agents
cp -r Claude_skills/AI-Research/agency-agents/* ~/.claude/agents/
cp Claude_skills/agents/knuth_coder.md ~/.claude/agents/
```

### With other tools (Cursor, Aider, Windsurf, Copilot, Gemini CLI, OpenCode)

The agency ships conversion/install scripts:

```bash
cd Claude_skills/AI-Research/agency-agents
./scripts/convert.sh                 # generate integration files for all supported tools
./scripts/install.sh                 # interactive install (auto-detects what you have)
./scripts/install.sh --tool cursor   # or target one tool directly
```

### As reference

Every skill and agent is readable plain text (skills after `unzip`). Browse, copy, and adapt the parts you need into your own prompts.

---

## 🤝 Contributing

Contributions are welcome — new skills, new agents, or refinements to existing ones.

- **New agent?** Follow the structure and guidelines in `Claude_skills/AI-Research/agency-agents/CONTRIBUTING.md`.
- **New skill?** Match the `SKILL.md` frontmatter convention (rich, trigger-friendly `description`) and keep the pipeline single-shot where possible.
- Open a PR with a clear summary of what the skill/agent does and the deliverable it produces.

---

## 📜 Credits & License

- The **agency-agents** collection originated from a community Reddit thread and ongoing iteration (see its own `README.md` and `LICENSE` — MIT). Credit to the original authors and contributors of that project.
- The **skills** and **Knuth Coder** agent in this repo are curated/authored for media-learning and content-engineering workflows.

Unless a subdirectory states otherwise (e.g. `agency-agents/LICENSE`), treat code and content here as available for personal and educational use. Check each component's own license before commercial use.

---

<div align="center">

**Built for [Claude Code](https://claude.com/claude-code) · Skills + Agents for media, content & engineering**

</div>
