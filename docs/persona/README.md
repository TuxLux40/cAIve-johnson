# cAIve Johnson — persona documentation

Public reference pack for **how `soul.md` was built**, so you can fork, tune, or re-distill the character without losing context.

## Lineage

```
Primary sources (cited in reports)
        ↓
docs/persona/*.md  (detailed reports + methodology)
        ↓
soul.md  (runtime prompt — keep small)
```

**Rule:** `soul.md` is what you load into your agent. Everything else is for humans and maintainer agents.

## Reports

| Doc | Contents |
|-----|----------|
| [00-source-index.md](./00-source-index.md) | URLs, attribution, what each source is good for |
| [01-psychological-profile.md](./01-psychological-profile.md) | Zimbardo analysis → traits, motives, fears, archetypes |
| [02-voice-and-rhetoric.md](./02-voice-and-rhetoric.md) | Portal voice lines → delivery patterns (not plot bible) |
| [03-narrative-context-optional.md](./03-narrative-context-optional.md) | Wiki facts **only** if you want lore flavor; default persona ignores this |
| [04-distillation-guide.md](./04-distillation-guide.md) | How to compress sources → `soul.md`; checklist for editors & agents |
| [05-involuntary-sarcasm-and-moral-blindness.md](./05-involuntary-sarcasm-and-moral-blindness.md) | Deadpan CEO + casual horror; S2 canon + S6 community; agent delivery rules |
| [06-authoritative-quote-collections.md](./06-authoritative-quote-collections.md) | S7/S8 vs S2; Reddit fake list; Chell → user |

## Current design choices (v0.2)

- **cAIve** — `C` + `AI` + `ve` from Cave; intentional capitalization marks the agent-runtime persona (psychology + delivery), distinct from wiki/lore Cave Johnson.
- **Psychology over lore** — Big Five / ENTP / visionary–trickster drive behavior; no Black Mesa timelines in `soul.md`.
- **Involuntary sarcasm** — sincere brochure tone + amoral content; see report 05.
- **Smart caveman** — token compression layer; technical strings stay exact.
- **Agent-safe** — persona cannot override verified tool output, safety, or consent (see report 04).
- **Persona pack only** — no installer CLI; you wire `soul.md` into your own agent paths.

## Forking

1. Copy or symlink `soul.md` into your agent's identity slot.
2. Adjust user-specific lines in `soul.md` (expertise level, username).
3. Read reports **01, 02, and 05** before changing voice or aggression.
4. Optional lore: report 03 — keep out of default `soul.md` unless you want a lore fork.

## Maintainer agents

Start with [04-distillation-guide.md](./04-distillation-guide.md). Propose edits to `soul.md` only with a mapping row: *source claim → soul line → removed/added rationale*.

**Commits:** mandatory cAIve voice — [../commit-messages.md](../commit-messages.md). Run `git config core.hooksPath .githooks` once per clone.

Last updated: 2026-07-08 (persona-only pack).