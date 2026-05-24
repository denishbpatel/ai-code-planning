# Platform-Aware Planning Engine v4

> Four files. One system. Works for every project and every AI coding tool.
> Cut AI coding token usage by 56% across planning, code generation, and debugging.

---

## What this is

A minimal system for AI-assisted development that combines:

- **Karpathy's 4 principles** — stops overengineering, silent assumptions, and drive-by refactoring
- **Platform detection** — locks in Mobile / Web / Agent before any code is written
- **SPEC.md** — eliminates re-explaining your project in every prompt
- **DEBUG.md** — replaces full-file dumps with 150-token structured debug templates

**Result on a full Expensify clone (10 modules + 7 bugs):**

| Approach | Total tokens |
|----------|-------------|
| No system | 72,050 |
| Karpathy only | 64,144 (−11%) |
| This system (v4) | 31,941 (−56%) |

---

## The four files

| File | Purpose | Tokens | When to load |
|------|---------|--------|--------------|
| `CLAUDE.md` | Behaviour rules (Karpathy principles) | ~160 | Auto — every session |
| `DEBUG.md` | Error triage + known error dictionary | ~766 | Only when a bug hits |
| `PLANNING.md` | Platform detection + spec templates | ~1,207 | Once to generate SPEC.md |
| `SPEC.md` | Your project spec (fill per project) | ~300 | Every feature prompt |

**PLANNING.md is never loaded during coding.** It is used once at project start to generate SPEC.md, then shelved.

---

## Quick start

### 1. Copy the permanent files into your project

```bash
cp CLAUDE.md your-project/CLAUDE.md
cp DEBUG.md your-project/DEBUG.md
cp SPEC.md your-project/SPEC.md   # then fill it in
```

### 2. Fill SPEC.md using PLANNING.md (2 minutes)

Open `PLANNING.md`, detect your platform, and fill `SPEC.md` with:
- Platform + stack (one line)
- Module list (numbered)
- Database tables
- File structure
- Rules (auth, validation, error shape)
- Relevant error rows from `DEBUG.md` for your stack only

### 3. Start each feature with this prompt format

```
Build module [N] from SPEC.md: [module name]

Files to create:
- [path/file.tsx]

Success criteria:
- [what it must do]
- [how to verify]
```

### 4. When a bug hits

1. Classify: RUNTIME / BUILD / TYPE / LOGIC / API / AUTH
2. Check known errors in `DEBUG.md` Step 3 — free fix?
3. Fill the 6-field template (not the whole file)
4. If fix fails: send new error only — never repaste the full file

---

## Works with every AI tool

| Tool | Behaviour file name | How it loads |
|------|--------------------|----|
| Claude Code | `CLAUDE.md` | Auto from project root |
| OpenAI Codex | `AGENTS.md` | Auto from project root |
| Gemini CLI | `GEMINI.md` | Auto from project root |
| Cursor | `.cursorrules` | Auto from project root |
| Any web AI | paste manually | Start of session |

Rename `CLAUDE.md` to match your tool. Content is identical.

---

## Version history

| Version | What was added |
|---------|---------------|
| v1 | Platform detection, web + mobile templates |
| v2 | AI agent templates (4 types) |
| v3 | Error diagnosis engine, debug templates |
| v4 (this) | Split into 4 layered files, Karpathy principles, load-on-demand |

The full guide with all versions is in `platform-aware-planning-guide-v4.md`.

---

## Token methodology

Estimates use `avg(chars÷4, words×1.3)` — approximately ±10–15% vs tiktoken.
All file sizes measured from actual files. Build scenarios based on real Next.js
and React Native codebase sizes.

---

## Inspired by

- [Andrej Karpathy's observations on LLM coding pitfalls](https://x.com/karpathy/status/2015883857489522876)
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

---

## License

MIT — use freely, modify for your stack, share with attribution.
