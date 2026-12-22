# CLAUDE.md

Guidance for an agent editing this repository.

## What this repository is

An [Agent Skill](https://agentskills.io) package: markdown only, nothing here executes. It guides an
author through the sowa.sh skill standard: writing a new skill, adapting an existing one, and submitting
it to the catalog. The commands in `references/` run in the author's skill folder, never here. The
author submits through the form at `https://sowa.sh/console`; the agent only drafts the answers.

The skill follows the sowa.sh standard (`https://sowa.sh/docs/standards`), not the Timerise Skills
standard. It was designed here with no earlier implementation; `references/provenance.md` lists every
decision under *Added* until a real use confirms it, and its intro states the entry count.

## Structure

- `SKILL.md`: the entry point, loaded whole, kept between 2,000 and 4,000 tokens (characters / 4).
- `references/`: `nowy-skill.md`, `dostosowanie.md`, `dziedziny.md`, `zrodla-i-jezyk.md`,
  `zgloszenie.md`, `provenance.md`; one topic each.
- `evals/prompts.md`: three Polish prompts with the expected answer below the frontmatter.
- `README.md`, `CHANGELOG.md`, `LICENSE`.

## Editing conventions

- **The skill's text is Polish; section headings the catalog reads stay English**: `When to use`,
  `When NOT to use`, `Hard rules`, `Sources`, and in `README.md` `What's inside`, `Requirements`,
  `Not this` and the heading containing `non-negotiables`. This file is English.
- **Catalog facts are checked in the catalog's code before they change**: headings in
  `lib/skills/layout.ts`, form fields in `lib/submissions/validate.ts`, form messages in `lib/i18n/pl.ts`, categories in
  `lib/skills/categories.ts`, test messages in `lib/skills/validate.ts`, mirrored files in
  `scripts/sync-skills.mjs`, the `init` template in `packages/cli/src/messages.mjs`.
- **The standard's summary carries its date.** `dziedziny.md` and the audit table in `dostosowanie.md`
  restate the standard; when the standard changes, update them and the dates in `Sources`.
- **Hard rules and non-negotiables move together**: the same six, in the same order, in `SKILL.md` and
  `README.md`.
- **Keep the tables in sync** with `references/`: the quick start and reference directory in `SKILL.md`
  and the file table in `README.md`.
- **The description stays under 1536 characters.**
- **A prompt with recorded results is never reworded**; add a new one.
- **No claim of use the ledger does not back.** The skill is never described as proven in use.
- Commits follow Conventional Commits, in English, with no AI attribution.
