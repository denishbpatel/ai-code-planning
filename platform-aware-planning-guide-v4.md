# 🎯 Platform-Aware Planning Engine v4
# Mobile · Web · AI Agents · Error Diagnosis · Layered Loading

> Four files. One permanent system. Works for every project.
> Karpathy principles + platform detection + debug protocol.

---

## How this works

Three files are permanent — copy them into every project, never change them.
One file is generated fresh per project in 2 minutes.

| File | Purpose | Tokens | When loaded |
|------|---------|--------|-------------|
| `CLAUDE.md` | Behaviour rules (Karpathy) | ~160 | Auto by Claude Code — always |
| `DEBUG.md` | Error triage + known errors | ~766 | Only when a bug hits |
| `PLANNING.md` | Platform detection + templates | ~1,207 | Once to generate SPEC.md, then shelved |
| `SPEC.md` | Your project spec (generated) | ~260 | Every feature prompt |

**Never load PLANNING.md during coding.**
**Never load the full DEBUG.md when there is no bug.**
**Never re-explain your project in a prompt — SPEC.md does it.**

---

## ─────────────────────────────────────────
## FILE 1 — CLAUDE.md
## Copy to every project root. Never change.
## ─────────────────────────────────────────

```markdown
# Coding principles

## Think before coding
State assumptions before starting. If uncertain, ask — don't guess.
Present tradeoffs when multiple approaches exist.
Stop and ask when confused. Never silently pick an interpretation.

## Simplicity first
Minimum code that solves the problem. Nothing speculative.
No features beyond what was asked. No abstractions for single-use code.
If 200 lines could be 50, rewrite it.
Test: would a senior engineer say this is overcomplicated? If yes, simplify.

## Surgical changes
Touch only what you must. Match existing style.
Don't improve adjacent code, comments, or formatting unless asked.
Remove only imports/variables YOUR changes made unused.
If you notice unrelated dead code, mention it — don't delete it.

## Goal-driven execution
State success criteria before coding.
For multi-step tasks write: 1. [step] → verify: [check]
Write failing test first when fixing bugs. Loop until verified.
```

---

## ─────────────────────────────────────────
## FILE 2 — DEBUG.md
## Copy to every project root. Never change.
## ─────────────────────────────────────────

```markdown
# Debug protocol

## Step 1 — classify before pasting
RUNTIME — crash / red screen / null error
BUILD   — compile fails in terminal
TYPE    — TypeScript underline
LOGIC   — wrong output, app still runs
API     — 4xx / 5xx from any endpoint
AUTH    — 401 / 403 / session error

## Step 2 — fill this template (not the whole file)
Error class: [from above]
File: [filename only]
Error: [exact message, 5 lines max]
Code: [the failing function, 30 lines max]
Expected: [one sentence]
Actual: [one sentence]
Tried: [list what you already tried]

## Step 3 — known errors

### React Native + Expo
Unable to resolve module X        → npx expo install X
Metro ENOENT / cache corrupt      → npx expo start --clear
null is not an object (X.Y)       → add optional chaining X?.Y
Text strings must be in Text      → wrap all string literals in <Text>
Invariant Violation: main not reg → check package.json main vs app.json
Unhandled promise rejection       → add try/catch or .catch()
Cannot read property navigate     → check NavigationContainer wraps app
EAS Build iOS signing error       → run eas credentials

### Expo Router
Route not found /X                → create app/X.tsx or fix router.push path
useRouter outside provider        → ensure app/_layout.tsx has <Stack>
Dynamic route not matching        → filename must be [param].tsx with brackets

### Supabase (any platform)
403 / RLS violation               → check Auth → Policies in Supabase dashboard
JWT expired                       → call supabase.auth.refreshSession() on mount
relation X does not exist         → check exact table name — case sensitive
permission denied for table X     → add CREATE POLICY for authenticated role
CORS error (web)                  → add domain in Supabase → Settings → API
Invalid API key                   → server ops need SUPABASE_SERVICE_ROLE_KEY
AuthSessionMissingError           → call getSession() before protected route

### Next.js
Hydration failed                  → wrap client code in useEffect or dynamic(ssr:false)
useRouter must be inside app      → add 'use client' to component
cookies() outside request scope   → only call in Server Components / Route Handlers
NEXT_PUBLIC_ var undefined        → rename env var with NEXT_PUBLIC_ prefix
API route 404                     → file must be app/api/[name]/route.ts
Module not found                  → npm install [package], check import spelling

### TypeScript
Type X not assignable to Y        → check function signature — fix types, avoid 'as'
Property X does not exist on Y    → check interface — may need optional chaining ?.
Object is possibly null           → add if (x) guard before use
Cannot find module @types/X       → npm install -D @types/X

### AI Agent / Claude API
429 Too Many Requests             → exponential backoff: wait 1s, 2s, 4s
Context length exceeded           → summarize old turns or truncate
Tool not found                    → validate tool names against registry
Invalid JSON in tool response     → wrap JSON.parse in try/catch with fallback
Function call loop                → add iteration counter, break after N
Anthropic overloaded_error        → retry after 30s

## Step 4 — fix loop
Attempt 2+: send NEW error only — never repaste the full file.
  "Still failing. New error: [2 lines]. Your fix changed [what]."

After 3 failed attempts: restate goal, not code.
  "I'm trying to [goal]. My approach was [approach]. Better way?"

## Pre-debug checklist (run before asking AI)
□ Package installed? (check node_modules or run npm install)
□ Env variable set? (check .env.local / app.json / eas.json)
□ Error in your code or a library? (check stack trace line numbers)
□ All files saved?
□ Cache cleared? (expo start --clear / rm -rf .next)
□ Fails on both iOS and Android?
□ Did this work before? What changed? (git diff)
□ Simpler version that works? (binary search the bug)
All 8 checked and still broken → fill Step 2 template above.
```

---

## ─────────────────────────────────────────
## FILE 3 — PLANNING.md
## Copy to every project root. Never change.
## Use once to generate SPEC.md. Then shelved.
## ─────────────────────────────────────────

```markdown
# Planning engine — platform-aware

> Use this file ONCE at project start to generate SPEC.md.
> Never load during coding sessions.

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

If ambiguous — ask ONE question:
"Is this for phones (iOS/Android), browsers (web), or AI automation?"

---

## Step 2 — select architecture

### Mobile detected
Default: React Native + Expo + Expo Router + Zustand + MMKV + Supabase + EAS
iOS only: Swift + SwiftUI
Android only: Kotlin + Jetpack Compose
Alt cross-platform: Flutter + Riverpod + Hive

### Web detected
Default: Next.js 14 (App Router) + TypeScript + Tailwind + Supabase + Vercel
SEO critical: Next.js SSR/SSG
Simple/internal tool: React SPA + Node.js API
Minimal: HTML + Tailwind + Express

### Agent detected
Single task (1–5 tools): Single Agent — Claude Sonnet + function calling
Complex (many tools, roles): Multi-Agent — LangGraph / CrewAI
Knowledge base: RAG — pgvector / Pinecone + embeddings
Expose tools to Claude: MCP Server — JSON-RPC 2.0

Agent complexity score:
  +1 each: calls external APIs, reads/writes files, needs memory across sessions
  +2 each: needs knowledge base, needs 5+ tools
  +3 each: needs multiple specialist roles, needs to expose tools to AI clients
  Score 0–2  → Single Agent
  Score 3–5  → Multi-Agent or RAG
  Score 6+   → Multi-Agent + RAG + human-in-the-loop

---

## Step 3 — generate SPEC.md (fill and save as SPEC.md)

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
- [validation: e.g. Zod on all inputs]
- [error shape: e.g. { data: T | null, error: string | null }]
- [mobile: SafeAreaView, 44px targets, Apple Sign-In if App Store]
- [agent: max iterations, memory strategy, output format]

## Agent spec [delete if no agent]
Model: [claude-sonnet-4-5 / gpt-4o]
Tools: [tool_name — description, one per line]
Max iterations: [N]
On failure: [what to do]
Output format: [JSON schema or prose]

## Known errors for this stack
[paste only the relevant rows from DEBUG.md Step 3 for your stack]

---

## Step 4 — token budget rules

| What | When | Max tokens |
|------|------|------------|
| CLAUDE.md | Auto by Claude Code — always | ~160 |
| SPEC.md | Every feature prompt | ~300 |
| Feature prompt | Per feature | 150 |
| DEBUG.md | Only when bug hits | ~766 |
| Stack error rows | Only when bug hits | ~100 |
| PLANNING.md | Never during coding | — |

Feature prompt format:
  Build module [N] from SPEC.md: [module name]

  Files to create:
  - [path/file.tsx]

  Success criteria:
  - [what it must do]
  - [how to verify]

  Constraints:
  - [anything not already in SPEC.md]

---

## Agent design checklist [skip if no agent]

Agency level — pick one:
  L1 Chatbot         — responds, no tools
  L2 Tool-user       — calls tools, human approves
  L3 Supervised      — autonomous with checkpoints
  L4 Fully autonomous — no human input (use sparingly)

Context strategy — pick one:
  Short tasks  → full history in context
  Medium       → rolling window + summarize old turns
  Long tasks   → stateless + external memory (pgvector / Redis)

Tool rules:
  One tool, one job. Return JSON. Name as verbs.
  Never return raw HTML. Never combine multiple actions in one tool.

System prompt order:
  Role → Objective → Tools → Output format → Constraints → Examples

Failure modes — define before building:
  Tool error      → retry once → fallback → tell user
  Empty result    → try alternative tool
  Context limit   → summarize older turns, continue
  Loop detected   → hard cap at N iterations, exit
  Ambiguous input → ask ONE clarifying question

---

## Pre-code checklist

All platforms:
  □ Platform detected and confirmed
  □ Architecture selected and justified in one sentence
  □ SPEC.md written and saved
  □ Deployment target confirmed

Mobile only:
  □ SafeAreaView on all screens
  □ Touch targets min 44px
  □ Apple Sign-In included (App Store requirement)
  □ Expo EAS configured

Web only:
  □ Rendering strategy chosen (SSR / SSG / CSR)
  □ Auth strategy confirmed
  □ Database schema drafted

Agent only:
  □ Agency level set (L1–L4)
  □ All tools defined with input/output schemas
  □ Max iteration cap set
  □ Error handling for every tool failure mode
  □ Human-in-the-loop checkpoints identified
  □ Cost-per-run estimate calculated
```

---

## ─────────────────────────────────────────
## FILE 4 — SPEC.md
## Generate once per project using PLANNING.md.
## Replace contents for every new project.
## ─────────────────────────────────────────

```markdown
# Project: [your project name]
Platform: [Mobile — React Native + Expo] / [Web — Next.js 14] / [Agent]
Stack: [e.g. TypeScript, Expo Router, Zustand, MMKV, Supabase, EAS]

## Modules
1. [feature] — [one line]
2. [feature] — [one line]
3. [feature] — [one line]

## Database
Tables: [e.g. users, habits, completions]

## File structure
[e.g. app/(tabs)/index.tsx  — dashboard]
[e.g. app/[id].tsx          — detail]
[e.g. components/Card.tsx   — shared UI]
[e.g. store/[name].ts       — Zustand]
[e.g. lib/supabase.ts       — client]

## Rules
- [auth method]
- [validation library]
- [error shape]
- [mobile rules if applicable]

## Known errors for this stack
[paste only the relevant rows from DEBUG.md Step 3]
```

---

## Quick reference — how to use this system

### Starting a new project (5 minutes)
1. Copy CLAUDE.md → project root (Claude Code auto-loads it)
2. Copy DEBUG.md  → project root (open only when bug hits)
3. Open PLANNING.md → detect platform → fill SPEC.md → save
4. Copy SPEC.md  → project root
5. Start coding

### Starting each feature
Paste this prompt (under 200 tokens):
```
Build module [N] from SPEC.md: [module name]
Files: [list]
Success: [2–3 criteria]
```

### When a bug hits
1. Check pre-debug checklist — can you solve it without AI?
2. Classify: RUNTIME / BUILD / TYPE / LOGIC / API / AUTH
3. Check known errors in DEBUG.md Step 3 — free fix?
4. Fill Step 2 template — 30 lines max, not the whole file
5. If fix fails: send new error only, never repaste

---

## Token cost across a full project

| System | Habit tracker (5 mod + 4 bugs) | Expensify (8 mod + 5 bugs) |
|--------|-------------------------------|---------------------------|
| No system | 30,500 tokens | 48,700 tokens |
| Karpathy only | 27,824 tokens (−9%) | 42,284 tokens (−13%) |
| This system (v4) | 12,214 tokens (−60%) | 19,134 tokens (−61%) |

Measured from actual file sizes. Method: avg(chars÷4, words×1.3). ±10–15%.

---

## What changed across versions

| Version | What was added | Guide size |
|---------|---------------|-----------|
| v1 | Platform detection, web + mobile templates | 3,572 tokens |
| v2 | AI agent templates (4 types), agent principles | 6,423 tokens |
| v3 | Error diagnosis engine (Section 4), debug templates | 9,488 tokens |
| v4 (this) | Split into 4 layered files, Karpathy principles, load-on-demand | ~2,400 tokens active |

v4 is not a larger guide — it is the same content restructured so you never
load more than you need. PLANNING.md stays on the shelf during coding.
Only CLAUDE.md + SPEC.md + the relevant DEBUG.md section are ever active.

---

> "The guide was never the problem. Loading the whole guide every session was."
>
> "Karpathy fixes how AI behaves. SPEC.md fixes how much context it wastes.
>  DEBUG.md fixes how long bugs take. All three together — that's the system."
