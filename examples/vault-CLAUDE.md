# Obsidian vault – rules for AI agents (Claude Code, Hermes)

This folder is my personal "second brain" in Obsidian. Every AI agent working in it follows these rules.

## Structure

```
00 - Start.md                  ← main hub (links to all other hubs)
01 - Škola/                    ← school
   ZAP - Programovanie/        ← C programming course
      Koncepty/                ← 1 note = 1 concept (recursion, functions, ...)
      PS1 - Karel/             ← one folder per problem set
      Cvičenia/                ← lab exercises
   Matematika/                 ← math topics
02 - Projekty/                 ← my own projects
   GitHub/                     ← 1 note per GitHub repo
03 - Denné poznámky/           ← daily notes, YYYY-MM-DD.md
04 - Zdroje/                   ← resources
05 - Šablóny/                  ← templates
```

**Where things go:**
- new C concept → `01 - Škola/ZAP - Programovanie/Koncepty/<Concept>.md`, linked from the course hub
- new problem set task → its own folder `PS<N> - <Name>/`
- own project / GitHub repo → `02 - Projekty/GitHub/<repo>.md` using the project template
- never put notes in the vault root

Note names must be unique in the whole vault (wikilinks are resolved by file name).

## Writing rules

- Every note starts with YAML frontmatter: `tags`, `updated: YYYY-MM-DD`.
- **Always** link new notes to their hub with `[[wikilinks]]`, so the graph stays connected.
- Write in Slovak, simply, the way a first-year student would explain it.
  Exception: GitHub content (README, commits) is in English.
- **NEVER write or edit code for my school assignments.** I write them myself.
  The agent only reviews my logic and gives hints.
- Record a solution only after I say it's finished and I want to save it.
- Use the templates in `05 - Šablóny/`.

## GitHub

- School solutions never go to public GitHub (originality checks).
- No tokens, passwords, `.env` files or binaries in commits.
- Before every commit, show me `git status` / `git diff --staged` and explain what goes out.
- After working on a repo, update its note in `02 - Projekty/GitHub/` (changelog section).
