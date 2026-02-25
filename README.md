# PEI Board of Directors

> A personal AI advisory system for people living in Prince Edward Island — built on Claude Code.

Five specialised AI advisors who learn your situation and give you real opinions, strong recommendations, and specific action plans. Not generic advice from the internet. Advice grounded in **your** life in PEI.

---

## Who It's For

Anyone living in PEI who wants a thinking partner for navigating:

- **Social life** — making friends, dating, building community, overcoming loneliness
- **Career** — job hunting in PEI, immigration pathways, skill building, career changes
- **PEI life** — things to do, where to go, seasonal activities, local resources
- **Personal growth** — confidence, habits, mental health, life decisions
- **Health** — evidence-based research on anything health-related

Whether you're a student at UPEI or Holland College, a newcomer to Canada, a worker building a life here, or a long-time Islander — this system adapts to your situation.

---

## Prerequisites

- **Claude Pro** ($20/mo) or **Claude Max** ($100/mo recommended) subscription — [get it here](https://claude.ai)
- **Claude Code** installed:

```bash
npm install -g @anthropic-ai/claude-code
```

> ⚠️ Make sure you do NOT have `ANTHROPIC_API_KEY` set (the system runs on your subscription, not an API key)

```bash
# Check — should return empty
echo $ANTHROPIC_API_KEY

# If set, unset it
unset ANTHROPIC_API_KEY
```

---

## Quick Start (5 minutes)

### 1. Get the system

```bash
# Clone the repo (replace with actual URL when published)
git clone <repo-url>
cd pei-board-of-directors
```

Or download and unzip directly.

### 2. Launch Claude Code

```bash
claude
```

### 3. Set up your profile

```
/setup
```

This runs a short interview (5 minutes) that builds your personal profile. Your advisors reference this profile in every piece of advice — the more honest you are, the better it works.

**All data is stored locally on your machine. Nothing is sent anywhere except to Claude's AI models.**

### 4. Start asking

```bash
# Full multi-advisor research with action plan
/research how to make more friends in Charlottetown

# Quick single-advisor lookup
/quick-research best cafes to study in downtown Charlottetown

# Go deeper on a specific aspect
/deep-dive meeting-people — dating apps that work in small Canadian cities

# Compare two options
/compare staying in PEI vs moving to Halifax after graduation

# See your life dashboard
/review

# Update your profile as things change
/update-profile I just started a new job at [company]

# Weekly memory cleanup
/memory-consolidate
```

---

## Your Board of Directors

| Advisor | Role | Best For |
|---------|------|----------|
| **Social Advisor** | Warm, honest friend for your social and romantic life | Dating, friendships, loneliness, social confidence |
| **PEI Life Guide** | Your local friend who knows all the spots | Events, activities, groups, seasonal life, community |
| **Evidence Researcher** | "Actually, the research shows..." | Health, career research, anything needing real data |
| **Career Advisor** | Pragmatic mentor for your career in PEI | Job hunting, immigration pathways, skills, employers |
| **Real Talk** | The final word — direct, honest, actionable | Synthesis, strong opinions, specific action plans |

### Smart Orchestration

Not every question needs all 5 advisors. The system auto-classifies your question and dispatches only the relevant ones:

| Question Type | Example | Advisors |
|---|---|---|
| Social | "how to meet people in PEI" | Social Advisor + PEI Life Guide + Real Talk |
| Career | "job hunting strategy in Charlottetown" | Career Advisor + Evidence Researcher + Real Talk |
| PEI Life | "what sports leagues exist in the city" | PEI Life Guide only |
| Health | "sleep optimisation for shift workers" | Evidence Researcher only |
| Personal Growth | "building confidence as a newcomer" | Evidence Researcher + Social Advisor + Real Talk |
| Complex | "should I stay in PEI or move after graduation" | ALL advisors + Real Talk |

---

## Commands

| Command | What It Does |
|---------|-------------|
| `/setup` | **Start here** — builds your personal profile through a guided interview |
| `/research [topic]` | Full multi-advisor deep research with action plan |
| `/quick-research [question]` | Light 1-2 advisor lookup for simpler questions |
| `/deep-dive [topic] — [aspect]` | Go deeper on a specific aspect of prior research |
| `/compare [A] vs [B]` | Head-to-head comparison with a clear winner |
| `/review` | Life dashboard across all your research and priorities |
| `/update-profile [info]` | Update your profile as things change |
| `/memory-consolidate` | Weekly cleanup — keeps memory files lean and accurate |

---

## How It Works

```
Your Question
     ↓
Orchestrator reads your profile + prior research
     ↓
Classifies question → dispatches relevant advisors (in parallel)
     ↓
Advisors do web research, read sources, write findings
     ↓
Real Talk synthesises → gives THE verdict + action plan
     ↓
Memory updated for next session
```

All research outputs are saved to `/research/[topic]/` so you can review them anytime.

---

## Memory & Privacy

```
memory/
├── profile.md          # YOU — filled by /setup, updated by /update-profile
├── research-log.md     # Running log of all advisory topics (auto-managed)
├── decisions.md        # Decisions made (append-only log)
└── open-questions.md   # Unresolved questions to revisit

research/
├── meeting-new-people/     # One folder per research topic
│   ├── pei-findings.md
│   ├── social-findings.md
│   ├── evidence-findings.md
│   └── final-report.md
└── career-planning/
    └── ...
```

**Privacy:** `memory/` and `research/` are in `.gitignore` — they never get committed to git. Your personal info stays on your machine only.

---

## Tips for Best Results

### Be Honest in Your Profile
- The advisors reference YOUR situation, not generic demographics
- Be honest about what's hard — the system handles sensitive topics with care
- Update your profile whenever something changes with `/update-profile`

### Go Deep, Not Shallow
- After `/research`, follow up with `/deep-dive` on the most important aspects
- Ask specific questions: `/deep-dive career-planning — which PEI companies hire newcomers`
- The agents WebFetch full pages for important sources, not just search snippets

### Manage Your Claude Usage
- **Pro ($20/mo):** ~10-40 prompts per 5-hour window. A full `/research` uses 10-20 prompts. Budget ~2-3 sessions per window.
- **Max 5x ($100/mo):** ~50-200 prompts per window. Can comfortably run 5+ full sessions.
- Use `/quick-research` for follow-ups to save quota
- Single-agent dispatches (PEI-LIFE, HEALTH) are the cheapest

### Keep Memory Healthy
- Run `/memory-consolidate` every week or two
- Check `/review` periodically to spot patterns and next priorities
- Update profile.md whenever something significant changes

---

## Built With

- [Claude Code](https://claude.ai/claude-code) — AI terminal assistant by Anthropic
- Runs on Claude Pro or Max subscription — no API key needed

---

*Built for PEI. All data stays on your machine.*
