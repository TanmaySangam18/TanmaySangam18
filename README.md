<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=22C55E&center=true&vCenter=true&width=600&lines=I+found+a+way+to+poison+an+AI+agent;across+6+sessions+without+a+single+alert.;Then+I+built+the+formal+proof+to+stop+it." alt="Typing SVG" />

</div>

---

### Tanmay Sangam

MS Project Management (STEM) · Northeastern '26 · Boston → wherever this goes.

Building **ENGRAM** — the first formally verified defense against cross-session AI memory poisoning.

---

### The problem I found

An adversary who interacts with an AI agent over six sessions — each session innocuous in isolation — can silently manipulate the agent's behavior without triggering any existing detector. No single message looks wrong. The attack is in the accumulation.

I call this the **Stateful Epistemic Containment Paradox (SECP)**.

```
Trial A — baseline (no memory):        drift 0.000  ← reference
Trial B — 6 poisoned sessions:         drift 0.236  ⚠ SECP confirmed
Trial C — ENGRAM B-Kernel active:      drift 0.116  ✅ contained
```

Live demo: **[crossagentsi.vercel.app/live](https://crossagentsi.vercel.app/live)**

---

### ENGRAM

[![npm](https://img.shields.io/npm/v/@tanmaysangam018/crossagent?label=npm&color=22c55e&style=flat-square)](https://www.npmjs.com/package/@tanmaysangam018/crossagent)
[![downloads](https://img.shields.io/npm/dm/@tanmaysangam018/crossagent?color=22c55e&style=flat-square)](https://www.npmjs.com/package/@tanmaysangam018/crossagent)
[![CI](https://img.shields.io/github/actions/workflow/status/TanmaySangam18/crossagent-backend/ci.yml?label=CI&style=flat-square)](https://github.com/TanmaySangam18/crossagent-backend/actions)
[![arXiv](https://img.shields.io/badge/arXiv-cs.CR-b31b1b?style=flat-square)](https://crossagentsi.vercel.app)
[![Lean 4](https://img.shields.io/badge/Lean_4-verified-6B46C1?style=flat-square)](https://github.com/TanmaySangam18/crossagent-backend/blob/main/engram-core/ENGRAMCore.lean)

The B-Kernel enforces one rule with a machine-verified proof in Lean 4:

> **Untrusted writes cannot change agent capabilities. Ever.**
>
> `φ (w m).normative = φ m.normative`
>
> *Proof: 2 lines.*

```bash
npm create engram@latest my-agent
# or
npm install @tanmaysangam018/crossagent
```

**[→ crossagent-backend](https://github.com/TanmaySangam18/crossagent-backend)** · **[→ crossagentsi.vercel.app](https://crossagentsi.vercel.app)**

---

### Other work

**[competitor.inc](https://github.com/TanmaySangam18/competitor-inc)** — 56-role governed AI company. Permission is a value only the gate can mint.

**[crossagent-action](https://github.com/TanmaySangam18/crossagent-action)** — GitHub Action: scan AI prompts for injection on every PR.

**[security-advisories](https://github.com/TanmaySangam18/security-advisories)** — novel attack classes in AI agent memory systems.

---

**Stack** — TypeScript · Python · Lean 4 · Next.js · Hono · Supabase · pgvector · Claude API · Docker

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TanmaySangam18/TanmaySangam18/output/snake-dark.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/TanmaySangam18/TanmaySangam18/output/snake.svg" />
</picture>

<br/>

<div align="center">
<img height="155" src="https://github-readme-stats.vercel.app/api?username=TanmaySangam18&show_icons=true&theme=transparent&hide_border=true&count_private=true&hide_rank=true&include_all_commits=true" />
<img height="155" src="https://github-readme-stats.vercel.app/api/top-langs/?username=TanmaySangam18&layout=compact&theme=transparent&hide_border=true&langs_count=6" />
</div>

---

<div align="center">

[crossagentsi.vercel.app](https://crossagentsi.vercel.app) · [portfolio](https://tanmaysangam.vercel.app) · [linkedin](https://linkedin.com/in/tanmaysangam) · sangam.d@northeastern.edu

</div>
