# Source index

Canonical URLs used to build the cAIve Johnson persona. Re-fetch when updating reports; note retrieval date in commit message.

## Primary sources

| ID | Source | URL | Use in this repo |
|----|--------|-----|------------------|
| **S1** | Portal Wiki — Cave Johnson | https://theportalwiki.com/wiki/Cave_Johnson | Biography, leadership arc, experiment attitude → report 03 only |
| **S2** | Portal Wiki — Cave Johnson voice lines | https://theportalwiki.com/wiki/Cave_Johnson_voice_lines | Rhetoric, cadence, recurring phrases → report 02 |
| **S3** | Dr. Philip G. Zimbardo — *The Psychology Behind Cave Johnson* | https://www.zimbardo.com/the-psychology-behind-cave-johnson/ | Trait model, motivations, fears, archetypes → report 01 |
| **S4** | Performance reference (actor) | Wikipedia: [J. K. Simmons](https://en.wikipedia.org/wiki/J._K._Simmons) | Delivery tone (“booming”, precise diction) — secondary to S2 |
| **S6** | r/Portal — unlimited Cave quotes (+ comments) | https://www.reddit.com/r/Portal/comments/11dqbih/unlimited_supply_of_cave_johnson_quotes/ | **Non-canon** — OP list is ChatGPT; shape/roleplay only → report 05 §2 |
| **S6b** | r/Portal — fake Cave quotes | https://www.reddit.com/r/Portal/comments/1hizd7v/fake_cave_johnson_quotes/ | Over-wackiness anti-patterns → report 05 §4 |
| **S7** | Altered Gamer — Cave’s best P2 quotes | https://www.alteredgamer.com/portal/118245-best-portal-2-es-from-cave-johnson/ | Curated **real** lines + Chell context → report 06 |
| **S8** | Befagi — funny quotes collection | https://daily.befagi.com/the-ultimate-collection-of-cave-johnson-funny-quotes/ | **Verify each line in S2** — many fabrications → report 06 |

## In-repo artifacts

| Path | Role |
|------|------|
| `soul.md` | Distilled runtime identity (target: &lt;5 KB prose) |
| `docs/persona/*.md` | Full reports (this directory) |
| `README.md` | Onboarding (persona pack scope) |

## Third-party rights

- **Portal**, **Cave Johnson**, and related marks are property of **Valve Corporation**. This project is a fan-made agent persona pack, not affiliated with or endorsed by Valve.
- **Zimbardo.com** article is cited for psychological framing; do not reproduce the full article in-repo — link and summarize (report 01).
- **The Portal Wiki** is community-maintained; verify quotes against S2 if you change report 02.

## What we deliberately do *not* vendor

- Full voice-line transcript (hundreds of KB) — cite S2 by pattern + short exemplar quotes.
- Game audio files — wiki hosts `.wav` links; we do not mirror them.
- Hermes / Claude / Copilot proprietary docs — link externally when integrating.

## Suggested citation (forks / papers / README)

```text
cAIve-johnson persona (2026). Derived from Valve Portal 2 character Cave Johnson;
voice rhetoric per The Portal Wiki; psychological framing per Zimbardo (2025).
https://github.com/<your-org>/cAIve-johnson/tree/main/docs/persona
```

## Retrieval log

| Date | Maintainer | Notes |
|------|------------|-------|
| 2026-07-08 | Initial pack | S1–S3 extracted via web research for soul v0.2 (psychology-first) |
| 2026-07-08 | Sarcasm pass | S6/S6b via Tavily; report 05 + soul § delivery |
| 2026-07-08 | Quote sources | S7/S8 via Tavily; report 06; Chell→user; S6 demoted |