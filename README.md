# Research Report: Claude Code Multi-Agent Coordination for Software Development

*Researched March 2026 | Sources: Anthropic official docs, practitioner case studies, comparative analyses*

---

## Table of Contents
1. [Architecture Primer: The Three Layers](#1-architecture-primer-the-three-layers)
2. [Human Direction vs. Claude Orchestration — The Core Question](#2-the-core-question-human-direction-vs-claude-orchestration)
3. [Subagents: Design Patterns & Best Practices](#3-subagents-design-patterns--best-practices)
4. [Agent Teams: When to Escalate](#4-agent-teams-when-to-escalate)
5. [The "Context Rot" Problem & Why It Changes Everything](#5-the-context-rot-problem--why-it-changes-everything)
6. [OpenCode vs. Claude Code: Real Comparison](#6-opencode-vs-claude-code-real-comparison)
7. [Cost Reality Check](#7-cost-reality-check)
8. [Decision Framework: Quick Reference](#8-decision-framework-quick-reference)
9. [Opinionated Recommendations](#9-opinionated-recommendations)
10. [Sources](#sources)

---

## 1. Architecture Primer: The Three Layers

Claude Code multi-agent work exists at **three distinct levels**. Confusing them causes most of the mistakes people make:

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 3: AGENT TEAMS (Experimental)                    │
│  Multiple full Claude Code sessions, shared task list,  │
│  direct peer-to-peer messaging, lead + teammates        │
├─────────────────────────────────────────────────────────┤
│  LAYER 2: SUBAGENTS (Stable)                            │
│  Isolated context windows, custom prompts & tool rules, │
│  spawned from main session, report back to parent       │
├─────────────────────────────────────────────────────────┤
│  LAYER 1: MAIN SESSION (Always available)               │
│  Your primary conversation context, orchestrates        │
│  everything above, where you interact directly          │
└─────────────────────────────────────────────────────────┘
```

**Built-in subagents** (pre-configured, no setup needed):

| Agent | Model | Purpose |
|---|---|---|
| **Explore** | Haiku (fast) | Read-only codebase search & navigation |
| **Plan** | Inherits | Codebase research during plan mode |
| **General-purpose** | Inherits | Complex multi-step tasks needing read+write |
| **Bash** | Inherits | Terminal commands in isolated context |

**Custom subagents** are Markdown files with YAML frontmatter stored in:
- `.claude/agents/` — project-level, version-controlled, shared with team
- `~/.claude/agents/` — user-level, available across all your projects

---

## 2. The Core Question: Human Direction vs. Claude Orchestration

This is the most important question and the answer is **nuanced and task-dependent**.

### The Spectrum

```
FULLY HUMAN-DIRECTED                          FULLY CLAUDE-DIRECTED
       │                                               │
       │  "Do X, then Y, then Z"              "Build feature F"
       │  You assign each agent               Claude decomposes,
       │  You review each output              spawns, synthesizes
       │                                               │
       └──────────────────────────────────────────────┘
                   HYBRID (usually optimal)
```

### When to Direct Yourself (High Human Control)

| Scenario | Why Human Direction Wins |
|---|---|
| **Architectural decisions with long-term consequences** | Claude doesn't know your org's political/strategic context |
| **Security-sensitive operations** (auth, crypto, permissions) | Mistakes here are catastrophic; you want deliberate checkpoints |
| **Cross-team coordination** | Claude can't negotiate with your infra team |
| **Anything touching production** | You need a human in the loop before deploys |
| **Novel/unfamiliar codebase** | Claude's codebase model may be wrong; your intuition matters |
| **Tasks requiring business logic only you know** | Claude cannot infer undocumented business rules |

**How this looks in practice:** You write a structured prompt that explicitly names which subagent does what, in what order, with what deliverables. The manager agent pattern is the extreme version of this.

### When to Let Claude Orchestrate (Low Human Control)

| Scenario | Why Claude Orchestration Wins |
|---|---|
| **Well-defined, self-contained tasks** | Clear specs → Claude can decompose reliably |
| **Parallel research/review** | Claude is better at managing 3-5 simultaneous investigators than you |
| **Repetitive workflows you've already validated** | Once you trust the pattern, automate it |
| **Large codebase exploration** | Claude's Explore agent + synthesis beats doing it manually |
| **Test suite generation** | Claude can parallelize unit/integration/contract test writers effectively |

**How this looks in practice:** You describe the *outcome* you want, not the steps. Claude creates the team, assigns tasks, manages dependencies, and synthesizes results.

### The Hybrid Model (Recommended Default)

The research consensus — from Anthropic's own docs to practitioner blogs — is:

> **You own intent and validation. Claude owns decomposition and execution.**

Specifically:
1. **You define the outcome** with clear success criteria (what does "done" look like?)
2. **You define the constraints** (don't touch auth module, no new dependencies, tests must pass)
3. **Claude decomposes** into tasks and assigns to subagents/teammates
4. **You review checkpoints** — especially when tasks complete or agents go idle
5. **You validate the final result** — don't just accept "COMPLETE"

---

## 3. Subagents: Design Patterns & Best Practices

### The YAML Frontmatter Format

```markdown
---
name: code-reviewer
description: Expert code review specialist. Proactively reviews code for
  quality, security, and maintainability. Use immediately after code changes.
tools: Read, Grep, Glob, Bash
model: sonnet
memory: project
---

You are a senior code reviewer. When invoked:
1. Run `git diff` to see recent changes
2. Check modified files for: security holes, error handling, test gaps
3. Output findings by priority: Critical → Warning → Suggestion
```

### Critical Design Rules

**1. Description is the routing key.**
Claude reads the `description` to decide when to delegate. Write it as a trigger condition:
- ❌ `"A tool that reviews code"`
- ✅ `"Expert code review specialist. Use proactively after writing or modifying any code."`

**2. Scope tools to the minimum needed.**
A read-only reviewer that can't accidentally edit files is safer and more predictable:
```yaml
tools: Read, Grep, Glob, Bash
disallowedTools: Write, Edit
```

**3. Model selection matters for economics:**
| Model | Use For | Cost |
|---|---|---|
| `haiku` | Exploration, search, simple lookups | Fast, cheap |
| `sonnet` | Code review, debugging, analysis | Balanced |
| `opus` | Architectural decisions, complex reasoning | Expensive |
| `inherit` | Default — uses whatever the main session uses | Matches main |

**4. Use `memory: project` for institutional knowledge.**
Subagents start with fresh context every invocation. With `memory: project`, they write to `.claude/agent-memory/<name>/MEMORY.md` and reload it next time — building up codebase-specific knowledge over time.

**5. Use `isolation: worktree` for risky operations.**
```yaml
isolation: worktree
```
Runs the subagent in a temporary git worktree copy. If it makes no changes, the worktree is deleted automatically. Protects your working branch.

### The 5 High-Value Custom Subagents for Software Dev

Based on practitioner research, these are the highest-ROI subagents to build:

| Subagent | Tools | Model | Value |
|---|---|---|---|
| `code-reviewer` | Read, Grep, Glob | Sonnet | Consistent quality gate after every change |
| `test-writer` | Read, Write, Bash | Sonnet | Generate tests from spec/implementation |
| `debugger` | Read, Edit, Bash, Grep | Inherit | Root cause → fix → verify loop |
| `explorer` | Read, Grep, Glob | Haiku | Fast codebase nav, keeps main context clean |
| `spec-checker` | Read, Grep | Haiku | Verify code matches spec requirements |

### Hooks: Automated Quality Gates

Hooks enforce rules without you babysitting. Two patterns that work:

```yaml
# Auto-lint after any file edit
hooks:
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: "golangci-lint run ./..."

# Block write operations on a read-only agent
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-readonly.sh"
```

The `TeammateIdle` and `TaskCompleted` hooks (in agent teams) let you enforce quality gates before a task is marked done — exit with code 2 to block completion and send feedback.

---

## 4. Agent Teams: When to Escalate

Agent teams are **experimental** (as of March 2026) and require opt-in:
```json
{ "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
```

### Subagents vs. Agent Teams

| | Subagents | Agent Teams |
|---|---|---|
| **Communication** | Report to main agent only | Teammates message each other directly |
| **Coordination** | Main agent manages everything | Shared task list, self-coordinating |
| **Context** | Results summarized back | Each teammate has full independent context |
| **Token cost** | Lower | ~15x more than single session |
| **Stability** | Stable | Experimental, known bugs |
| **Best for** | Focused tasks, results matter | Debate, competing hypotheses, peer review |

### When Agent Teams Beat Subagents

- ✅ **Multiple investigators attacking the same bug with competing theories** — they actively challenge each other; the surviving theory is more likely correct
- ✅ **Large feature spanning frontend + backend + tests** — each teammate owns a layer, no file conflicts
- ✅ **Parallel code review with different lenses** — security + performance + test coverage simultaneously
- ✅ **Research requiring synthesis from multiple angles** — teammates share findings and challenge each other

### The Practical Limits

- **Start with 3-5 teammates** — coordination overhead grows faster than parallelism benefits beyond that
- **5-6 tasks per teammate** keeps everyone productive without context-switching overhead
- **No nested teams** — a teammate cannot spawn its own team
- **No session resumption** for in-process teammates — if the session dies, teammates die with it
- **One team per lead session** — you can't run two teams simultaneously

---

## 5. The "Context Rot" Problem — Why It Changes Everything

This is the most underappreciated insight from practitioners.

### What Happens When Claude Implements Directly on Complex Tasks

```
Turn 1:  Full architectural plan in context ✓
Turn 10: Still good, following plan ✓
Turn 30: Attention weights shifting to recent code ↗
Turn 60: Original architecture fading from effective attention ↘
Turn 80: Implementation drift — final output diverges from intent ✗
```

When Claude implements directly on complex multi-domain tasks, its attention increasingly focuses on **recent implementation details**, causing earlier architectural specifications to fade. Result: your final code diverges from your original design.

### The Orchestration-Only Fix

```
Main Agent (NEVER implements, only orchestrates)
    ↓ spawns
Subagent A: Fresh context → implements module A → reports summary back
Subagent B: Fresh context → implements module B → reports summary back
Subagent C: Fresh context → writes tests → reports summary back
Main Agent: Synthesizes summaries (never saw implementation detail noise)
```

Each subagent gets a **fresh context window** with only the relevant spec excerpt. The main agent's context stays clean — it only sees summaries, not 30,000 tokens of implementation detail.

**The tradeoff:** Subagents may re-read the same files (costing ~30,000 tokens vs ~20,000 for direct implementation). But the redundant reads are cheap insurance against a complete architecture drift that requires a full rewrite.

**The rule of thumb:**
- Simple, single-domain task? → Direct implementation is fine
- Complex, multi-domain task with cross-cutting concerns? → Orchestration is mandatory

---

## 6. OpenCode vs. Claude Code: Real Comparison

### What is OpenCode?

OpenCode is an **open-source MIT-licensed terminal coding agent** (~48K GitHub stars as of March 2026) that decouples the agent interface from the model layer. You bring your own API keys for 75+ providers.

### The January 9, 2026 Event

Anthropic silently blocked OpenCode from using Claude via consumer OAuth tokens (the tokens that power Claude Pro/Max subscriptions). OpenCode removed Claude Pro/Max support, citing "Anthropic legal requests." Significant developer backlash followed.

**Current state:** You can still use Claude models in OpenCode via **direct Anthropic API keys** — it's the subscription token bypass that was blocked. OpenCode launched proprietary gateways (Black: $20-200/mo, Zen: pay-as-you-go) as alternatives.

### Head-to-Head Comparison

| Dimension | Claude Code | OpenCode |
|---|---|---|
| **Model access** | Anthropic models only | 75+ providers (Claude, GPT-4, Gemini, local via Ollama) |
| **Cost** | $17-100/mo subscription + API | Free tool + BYOK; commercial gateways $20-200/mo |
| **Multi-agent** | Native subagents + agent teams | User-configurable MD agents, Tab switching, @mentions |
| **SWE-bench score** | 57.5% (Pro) | Lower (~29% more tests generated) |
| **Speed** | ~45% faster overall | Slower |
| **Session persistence** | In-session only | Server-side (survives terminal close) |
| **Checkpoint/undo** | Instant rewind (Esc×2) | Manual git operations |
| **Privacy** | Anthropic cloud only | Self-hostable, air-gapped mode with Ollama |
| **Setup friction** | Low — works out of box | Higher — configuration required |
| **Community** | Anthropic official | 2.5M monthly devs, OSS |

### System Prompt Architecture

| | Claude Code | OpenCode |
|---|---|---|
| Core system prompt | Fixed 2,896 tokens | Modular YAML frontmatter |
| Agent definition | Markdown + YAML | Markdown + YAML (similar) |
| Tool count | 20 integrated | Similar core + full MCP flexibility |

### Multi-Agent Specifically: Where Each Excels

**Claude Code's multi-agent advantages:**
- Tighter integration between orchestrator and subagents
- Built-in Explore agent (516 tokens) pre-optimized for codebase navigation
- Agent teams feature with direct peer-to-peer messaging
- Hooks system for automated quality enforcement
- Context compaction built-in (`/compact`)

**OpenCode's multi-agent advantages:**
- Tab-switching between agents mid-session
- `@mention` inline agent invocation
- HTTP API for external orchestration scripts
- Mix different models per agent (Haiku for search, Opus for architecture)
- Server-side persistence — agent state survives terminal close

### Who Should Use OpenCode?

- ✅ Teams in regulated industries (defense, healthcare, fintech) needing air-gapped or self-hosted deployment
- ✅ Teams already paying for multiple AI API subscriptions who want one interface
- ✅ Cost-optimizers routing cheap tasks to cheap models and expensive tasks to powerful ones
- ✅ Teams experimenting with local models via Ollama
- ✅ Developers who want remote/mobile control via the HTTP API

### Who Should Stick with Claude Code?

- ✅ Teams prioritizing raw task completion speed — 45% faster is significant
- ✅ Teams who want zero configuration friction
- ✅ Teams needing enterprise support
- ✅ Teams doing complex multi-agent work — native integration is more mature
- ✅ Teams where Anthropic model quality matters (57.5% vs lower on SWE-bench)

---

## 7. Cost Reality Check

Multi-agent systems are **expensive**. Know this before committing.

| Approach | Relative Token Cost | When it's Worth It |
|---|---|---|
| Single Claude session | 1x | Simple, linear tasks |
| Single session + built-in subagents | 2-4x | Most day-to-day development |
| Custom subagent workflow | 3-6x | Complex feature with clear decomposition |
| Agent teams (3 teammates) | ~15x | Research, parallel investigation, large features |
| Agent teams (5+ teammates) | ~25x+ | Diminishing returns territory |

Steve Yegge reportedly runs **three concurrent Claude Max accounts** to maintain pace using multi-agent workflows. This is not cheap.

**The economic viability test:** Is the time saved worth 15x the token cost? For a $100 single-session task, you're looking at ~$1,500 in agent team costs. The math only works for high-value, time-critical work.

**Optimization strategies:**
- Use `haiku` for exploration/search subagents (dramatically cheaper)
- Use `sonnet` for code review and implementation (balanced)
- Reserve `opus` for architectural decisions only
- Set `maxTurns` to prevent runaway subagents
- Run subagents in the background for non-critical work

---

## 8. Decision Framework: Quick Reference

### "Should I use multi-agent at all?"

```
Is the task clearly decomposable into independent pieces?
├── No  → Single session, direct implementation
└── Yes → Does each piece need more context than fits cleanly in one session?
           ├── No  → Single session with built-in subagents (Explore, Plan)
           └── Yes → Custom subagents or agent teams
```

### "Subagents or Agent Teams?"

```
Do the parallel workers need to communicate with each other?
├── No  → Subagents (cheaper, stable)
└── Yes → Do they need to challenge each other's findings?
           ├── No  → Subagents with chaining
           └── Yes → Agent Teams (experimental, expensive, powerful)
```

### "How much should I direct vs. let Claude orchestrate?"

```
How critical is it that architecture/design stays faithful to intent?
├── Very critical   → High human direction (you define the decomposition)
├── Moderately      → Hybrid (you define outcome, Claude decomposes)
└── Low stakes      → Let Claude orchestrate
```

### "OpenCode or Claude Code?"

```
Do you need models other than Anthropic's?
├── Yes → OpenCode
└── No  → Do you need self-hosting / air-gapped operation?
           ├── Yes → OpenCode
           └── No  → Is raw speed and task completion rate your top priority?
                     ├── Yes → Claude Code
                     └── Are you cost-optimizing across providers?
                               ├── Yes → OpenCode (BYOK)
                               └── No  → Claude Code
```

---

## 9. Opinionated Recommendations

### 1. Start with custom subagents, not agent teams
Agent teams are experimental. They have known bugs around session resumption, task status lagging, and shutdown behavior. For production workflows, build a robust subagent library first. Agent teams are great for research and investigation tasks, not reliable production pipelines.

### 2. The Manager Pattern is right for complex work
A structured orchestrator that never implements, only coordinates, is the most battle-tested approach. This isn't overkill for complex tasks — it's the only reliable way to prevent context rot and keep the plan faithful to intent through 80+ turns of implementation.

### 3. Version-control your subagent library
Put your subagents in `.claude/agents/` and commit them. Your team builds institutional knowledge in these agent prompts over time. A code-reviewer agent that knows your specific style guide, your tech stack, and your security patterns is dramatically more valuable than a generic one.

### 4. Instrument hooks for automated quality gates
Don't rely on the agent "remembering" to run linters, tests, or checks. Use `PostToolUse` hooks to enforce these automatically. This is the difference between a subagent that *might* run tests and one that *always* does.

### 5. On OpenCode — good for cost-optimizing teams who can handle configuration
The January 2026 OAuth block means you need your own Anthropic API key either way if you want Claude in OpenCode. But OpenCode's ability to route different tasks to different model providers is a genuine economic advantage for high-volume teams. The 45% speed disadvantage vs Claude Code is real though — measure whether that matters for your workflow.

### 6. Plan for the token cost shock
Budget 5-10x your current API costs for the first month of experimentation. The cost-to-value ratio is real, but it's easy to overspend before you understand which tasks justify the overhead and which don't.

### 7. The validation gap is the biggest risk
The most common failure mode: trusting agent outputs without verification. Build verification steps into your workflows explicitly — not as an afterthought. An agent that says "COMPLETE" with broken tests or missing implementations is worse than no agent at all, because you've paid the cost without getting the value.

---

## Sources

- [Orchestrate teams of Claude Code sessions — Official Docs](https://code.claude.com/docs/en/agent-teams)
- [Create custom subagents — Official Docs](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Agent Teams: The Complete Guide 2026](https://claudefa.st/blog/guide/agents/agent-teams)
- [Claude Code Sub-Agents: Parallel vs Sequential Patterns](https://claudefa.st/blog/guide/agents/sub-agent-best-practices)
- [Claude Code Subagents: The Orchestrator's Dilemma](https://responseawareness.substack.com/p/claude-code-subagents-the-orchestrators)
- [Shipyard: Multi-agent orchestration for Claude Code in 2026](https://shipyard.build/blog/claude-code-multi-agent/)
- [OpenCode vs Claude Code (2026): Open Source Freedom vs Anthropic Polish](https://www.morphllm.com/comparisons/opencode-vs-claude-code)
- [OpenCode vs Claude Code vs Cursor: Complete Comparison for 2026](https://www.nxcode.io/resources/news/opencode-vs-claude-code-vs-cursor-2026)
- [How we built our multi-agent research system — Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Claude Code's Hidden Multi-Agent Orchestration now Open-source](https://www.theunwindai.com/p/claude-code-s-hidden-multi-agent-orchestration-now-open-source)
- [Multi-Agent Orchestration: Running 10+ Claude Instances in Parallel](https://dev.to/bredmond1019/multi-agent-orchestration-running-10-claude-instances-in-parallel-part-3-29da)
- [GitHub: wshobson/agents — Claude Code orchestration](https://github.com/wshobson/agents)
- [Claude Code multiple agent systems: Complete 2026 guide](https://www.eesel.ai/blog/claude-code-multiple-agent-systems-complete-2026-guide)
- [OpenCode vs Claude Code — Daniel Miessler](https://danielmiessler.com/blog/opencode-vs-claude-code)
