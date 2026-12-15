# ai-learning-setup

How I use AI tools to learn programming, without letting them do the learning for me.

I'm a first-year Informatics student at TUKE (Košice, Slovakia). Next to C, Linux and git,
I'm learning how to work with AI agents properly. This repo documents my setup:
a "second brain" in Obsidian connected to two AI agents, **Claude Code** and **Hermes Agent**.

## 🧭 My rules for learning with AI

1. **I write my school code myself.** For assignments the AI can only review my logic and
   give hints. It never writes or edits the solution, not even one line.
2. **I explain things in my own words.** Every note in my vault is written so that I could
   explain it at an exam or a job interview.
3. **AI is a mentor, not a shortcut.** I ask "why does this work?" more often than
   "write this for me".
4. **Nothing private goes public.** School solutions, tokens and personal notes stay off GitHub.

## 🧠 The setup

👉 **Full story, diagram and timeline: [JOURNEY.md](JOURNEY.md)**

- **Obsidian** – all my notes as plain Markdown files, linked with `[[wikilinks]]`.
- **Claude Code** – helps me understand C, Linux and git. Rules for it live in a `CLAUDE.md` file.
- **Hermes Agent** – an open-source AI agent that keeps my notes organized, tracks deadlines
  and remembers how I like to work (skills + memory).
- **`CLAUDE.md` inside the vault** – one file that tells every agent where things belong and
  what it must never do. See [`examples/vault-CLAUDE.md`](examples/vault-CLAUDE.md).
- **Skills** – ready-made checklists my agents load for one job, e.g. a security review before
  a website or database goes live. See [How I use skills](JOURNEY.md#-how-i-use-skills).

## 📁 What's in this repo

| Path | What it is |
|---|---|
| [`vault-template/`](vault-template/) | Folder structure of my vault (empty, no personal notes) |
| [`vault-template/05 - Šablóny/`](vault-template/05%20-%20%C5%A0abl%C3%B3ny/) | My real note templates (in Slovak) |
| [`examples/vault-CLAUDE.md`](examples/vault-CLAUDE.md) | Rules file for AI agents, translated to English |

## 🚀 How to use it

1. Install [Obsidian](https://obsidian.md) and open `vault-template/` as a vault.
2. In Settings → Templates, set the template folder to `05 - Šablóny`.
3. Copy `examples/vault-CLAUDE.md` into the vault root as `CLAUDE.md` and change the rules to your own.
4. Point your AI agent at the vault folder.

## 💡 What I've learned so far

- An AI agent is only as good as the rules you give it. A clear `CLAUDE.md` saved me from
  repeating the same instructions every session.
- Writing notes in my own words shows me fast what I don't understand yet.
- Saying "don't write the code, only give me a hint" is harder, but I actually remember the result.

## 📝 Next

- Add a step-by-step guide to setting up Hermes skills (the overview is in [JOURNEY.md](JOURNEY.md)).
- Write down which prompts work best for learning (and which don't).
