# Planning engine — platform-aware

> Use this file ONCE at project start to generate SPEC.md.
> Never load this file during coding sessions.

---

## Step 1 — detect platform

| Keywords in request | Platform | Confidence |
|---------------------|----------|------------|
| mobile app, iOS, Android, phone, tablet | Mobile | 100% |
| React Native, Flutter, Swift, Kotlin | Mobile | 100% |
| website, web app, dashboard, SaaS, admin panel | Web | 100% |
| Next.js, React, Vue, Angular, Vercel | Web | 100% |
| AI agent, autonomous, MCP, tool use, RAG, pipeline | Agent | 100% |
| chatbot, AI assistant, copilot | Agent | 95% |
| app, platform, tool, system (alone) | Ambiguous | ask |

If ambiguous — ask ONE question before proceeding:
"Is this for phones (iOS/Android), browsers (web), or AI automation?"

---

## Step 2 — select architecture

### Mobile detected
Default: React Native + Expo + Expo Router + Zustand + MMKV + Supabase + EAS
iOS only: Swift + SwiftUI
Android only: Kotlin + Jetpack Compose
Cross-platform alt: Flutter + Riverpod + Hive

### Web detected
Default: Next.js 14 (App Router) + TypeScript + Tailwind + Supabase + Vercel
SEO critical: Next.js with SSR/SSG
Simple/internal: React SPA + Node.js API
Minimal: HTML + Tailwind + Express

### Agent detected
Single task (1–5 tools): Single Agent — Claude Sonnet + function calling
Complex (many tools, roles): Multi-Agent — LangGraph / CrewAI
Knowledge base: RAG — pgvector / Pinecone + embeddings
Expose tools to Claude: MCP Server — JSON-RPC 2.0, stdio or HTTP+SSE

Agent complexity score:
  +1 each: calls external APIs, reads/writes files, needs memory across sessions
  +2 each: needs knowledge base, needs 5+ tools
  +3 each: needs multiple specialist roles, needs to expose tools to AI clients
  Score 0–2 → Single Agent
  Score 3–5 → Multi-Agent or RAG
  Score 6+  → Multi-Agent + RAG + human-in-the-loop

---

## Step 3 — generate SPEC.md

Fill every section below for the project. Delete sections that don't apply.

```
# Project: [name]
Platform: [Mobile / Web / Agent]
Stack: [exact packages — one line]

## Modules
1. [feature] — [one line description]
2. [feature] — [one line description]
[continue for all modules]

## Database
Tables: [comma-separated list]

## File structure
[key paths only — 6–10 lines]

## Rules
- [auth method]
- [validation approach]
- [error shape: e.g. { data: T | null, error: string | null }]
- [any mobile-specific: SafeAreaView, 44px targets, Apple Sign-In]
- [any agent-specific: max iterations, memory strategy, output format]

## Agent spec [delete if no agent]
Model: [claude-sonnet-4-5 / gpt-4o]
Tools: [tool_name — description, one per line]
Max iterations: [N]
On failure: [what to do]
Output format: [JSON schema or description]

## Known errors for this stack
[copy only the rows relevant to your chosen stack from DEBUG.md Step 3]
[e.g. for RN + Supabase: copy those sections only]
[e.g. for Next.js only: copy that section only]
```

---

## Step 4 — token budget rules

These apply for every session after SPEC.md is created:

| What to load | When | Max tokens |
|-------------|------|------------|
| CLAUDE.md | Auto by Claude Code — always | ~160 |
| SPEC.md | Start of every feature prompt | ~300 |
| Feature prompt | Per feature | 150 max |
| DEBUG.md | Only when a bug occurs | ~300 |
| Stack error rows | Only when a bug occurs | ~100 |
| PLANNING.md | Never during coding | — |

Feature prompt format (copy this every time):
```
Build module [N] from SPEC.md: [module name]

Files to create:
- [path/file.tsx]
- [path/file.ts]

Success criteria:
- [what it must do]
- [how to verify]

Constraints:
- [any specifics not in SPEC.md]
```

---

## Agent design checklist [skip if no agent]

Before building any agent, lock these in:

Agency level:
  L1 Chatbot         — responds, no tools
  L2 Tool-user       — calls tools, human approves actions
  L3 Supervised      — acts autonomously, human checkpoints
  L4 Fully autonomos — runs without human input (use sparingly)

Context strategy:
  Short tasks  → full history in context
  Medium tasks → rolling window + summarize old turns
  Long tasks   → stateless + external memory (pgvector / Redis)

Tool design rules:
  One tool, one job. Return structured JSON. Name as verbs.
  Never return raw HTML. Never make tools that do multiple things.

System prompt order:
  Role → Objective → Tools → Output format → Constraints → Examples

---

## Pre-code checklist

Run before generating any code:

All platforms:
  [ ] Platform detected and confirmed
  [ ] Architecture selected and justified in one sentence
  [ ] SPEC.md written and saved
  [ ] Deployment target confirmed

Mobile only:
  [ ] SafeAreaView on all screens
  [ ] Touch targets min 44px
  [ ] Apple Sign-In included (App Store requirement)
  [ ] Expo EAS configured

Web only:
  [ ] Rendering strategy chosen (SSR / SSG / CSR)
  [ ] Auth strategy confirmed
  [ ] Database schema drafted

Agent only:
  [ ] Agency level set (L1–L4)
  [ ] All tools defined with input/output schemas
  [ ] Max iteration cap set
  [ ] Error handling defined for every tool failure
  [ ] Human-in-the-loop checkpoints identified
