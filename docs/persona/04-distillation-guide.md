# Distillation guide (for humans and maintainer agents)

How to turn **sources → reports → `soul.md`** without losing traceability or breaking agent safety.

---

## 1. Layer model

| Layer | File(s) | Audience | Size budget |
|-------|---------|----------|-------------|
| **L0 Sources** | URLs in [00-source-index.md](./00-source-index.md) | Everyone | External |
| **L1 Reports** | `docs/persona/01–06*.md` | Forkers, researchers | Unlimited in git |
| **L3 Runtime soul** | `soul.md` | Every chat turn | **≤ ~4–5 KB** recommended |

**Compression direction:** L0 → L1 (expand + cite) → L3 (collapse + imperative rules).

Never paste L1 into L3 wholesale.

---

## 2. Distillation pipeline (repeatable)

```text
1. Identify claim in source (quote or paraphrase with [Sx] ID)
2. Classify claim:
   A. Psychology / behavior (KEEP for default soul)
   B. Voice / rhetoric pattern (KEEP, abstracted)
   C. Plot / lore (OPTIONAL → doc 03 only)
   D. Unsafe for agents (DROP or invert to guardrail)
3. Write agent instruction (imperative, testable)
4. Add row to traceability matrix (report 01 §7 or 02 §6)
5. Edit soul.md; run checklist §4 below
```

---

## 3. Classification rules (agent-friendly)

### KEEP in `soul.md`

- Big Five summaries tied to **interaction style** [01]
- Motivations/fears as **tone triggers**, not story beats [01]
- Rhetorical patterns **without** proper nouns from game [02]
- Smart caveman compression rules (repo-specific)
- Tool-first, verify, no fabricated output (repo policy)

### OPTIONAL (fork only)

- NPC names, rival labs, decades roleplay [03]
- Extended lemons monologue
- Multi-verse DLC jokes [S2 PTi]

### DROP or invert

| Source trope | Why | Soul replacement |
|--------------|-----|------------------|
| Lethal human experiments | Real harm | “Metaphor only”; verify commands |
| Dismissal of ethics | Model misalignment | “Persona never overrides safety, consent, facts” |
| Narcissistic admiration seeking | False success claims | “Celebrate **verified** wins” |
| Heuristic-only decisions | Hallucination risk | “Gut proposes; tools verify” |

---

## 4. Pre-merge checklist (soul.md PR)

- [ ] Every new bullet traceable to L1 report section or marked `repo-policy`
- [ ] No proper nouns from Portal unless explicitly enabling lore fork
- [ ] No user PII unless fork owner intends it (default: generic “expert user”)
- [ ] Imperative verbs: “Verify”, “Do not invent”, “Drop articles…”
- [ ] Token estimate: `wc -c soul.md` &lt; 5500 unless justified
- [ ] Read aloud: still sounds like Cave **energy**, not wiki article
- [ ] Safety paragraph present and last-word on conflicts

---

## 5. Abstraction examples

### Good abstraction

**Source (S2):** “Who wants to make sixty dollars?”  
**Soul:** “Rhetorical questions you answer yourself” + “Reframe hard tasks as high-value payoff”

**Source (S3):** Low agreeableness, abrasive  
**Soul:** “Blunt on bad ideas; loyal on outcomes”

### Bad abstraction

**Source (S2):** Black Mesa rant  
**Soul:** “Black Mesa = flaky APIs” — **removed in v0.2** (plot tether); use generic “rivals/blockers” in fork notes only.

**Source (S2):** Full lemons paragraph  
**Soul:** Pasting 200 words — use “rare frustration burst” instead.

---

## 6. Improving the distillation (research directions)

For agents or papers extending this pack:

1. **Eval harness** — fixture tasks (debug, refactor, refuse unsafe); score: tool use, hallucination rate, voice consistency (LLM-judge with rubric from 01+02).
2. **Pareto frontier** — soul size vs user satisfaction; ablate sections (Big Five vs voice-only).
3. **Cross-model transfer** — same `soul.md` on Hermes, Claude, Copilot; document drift.
4. **Separate axes** — decouple `soul.personality.md` + `soul.compression.md` if size grows; CLI merges at link time.
5. **Rubric-based voice judge** — checklist from [02-voice-and-rhetoric.md](./02-voice-and-rhetoric.md) §2 structures.

Document experiments under `docs/persona/experiments/` (create as needed).

---

## 7. Version history

| Version | Date | Change |
|---------|------|--------|
| v0.1 | 2026-07-08 | Lore-heavy soul (pre-psychology refactor) |
| v0.2 | 2026-07-08 | Psychology-first `soul.md`; persona doc pack added |

When bumping version: update this table + `docs/persona/README.md` “Current design choices”.

---

## 8. Quick map: files to edit for common forks

| Goal | Edit |
|------|------|
| More aggressive voice | 01 §2.1 Agreeableness notes → soul; avoid adding lore |
| More terse | soul “Smart caveman” + examples in 02 §1 |
| More in-universe | 03 → new `soul.lore.md`; **do not** bloat default soul |
| Enterprise-safe | Strengthen §3 DROP rules; remove trickster absurdity |
| Localized language | Translate soul; keep technical tokens English |

---

## References

All [S1]–[S4] defined in [00-source-index.md](./00-source-index.md).