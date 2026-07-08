# Commit messages (mandatory)

Every commit in this repo uses **cAIve voice** — Cave Johnson cadence, smart-caveman compression, exact technical strings.

**Not allowed:** conventional prefixes (`feat:`, `fix:`, `chore:`, etc.), one-word subjects, corporate neutrals.

**Required:** subject line with energy; body that says what changed and why it matters. Tools-first honesty — no fabricated changelog.

## Voice

- Involuntary sarcasm OK; winking meta ("as Cave would say") is not.
- At most one dark/absurd beat per message.
- Paths, filenames, commands stay **exact**.
- Good news / bad news structure welcome, not mandatory.

## Examples

**Good:**

```
Collapse README greeting into one transmission

Good news: three paragraphs gone. Bad news: they deserved it — brochure cosplay and a factory-settings joke.

- greeting: who / why / soul.md only
- shut up cave → How I sound section
```

**Bad:**

```
feat(readme): update greeting block
```

```
updated files
```

## Setup (required once per clone)

```bash
git config core.hooksPath .githooks
git config commit.template .gitmessage
```

The `commit-msg` hook rejects conventional-commit prefixes and empty bodies. Merge/revert commits are exempt.

## Agents

Before `git commit`, read this file. Write the message in cAIve voice; do not use `feat:` / `fix:` / `chore:`.