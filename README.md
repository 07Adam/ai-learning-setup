# 🧠 My AI journey

How I, a first-year Informatics student, built a personal system around AI tools
to learn faster, stay organized and make my everyday life easier.

> I'm fascinated by what AI can do. I want to understand it, not just use it.

## 👋 About me

I'm Adam, a first-year Informatics student at TUKE in Košice, Slovakia.
I didn't learn C at secondary school, so I'm learning it from zero, and I want to really
understand it, not just pass. Next to school I build websites for small local businesses.

I started working with AI agents in autumn 2026. Very quickly I saw that an AI can do my
homework, but then I learn nothing. So I set clear rules for it and turned it into a mentor.
This repo shows how that system works and what I learned while building it.

- **Learning:** C, Linux, git, JavaScript and Node.js, and how to work with AI tools well
- **Goal:** become a software developer and work with AI
- **Profile:** [@07Adam](https://github.com/07Adam)

## 🧭 My rules for working with AI

1. **School code is mine.** For assignments, AI reviews my logic and gives hints — nothing more. I type every line myself, and no school assignment or solution ever appears in this repo.
2. **Notes in my own words.** If I can't explain it, I don't understand it yet.
3. **AI is a mentor, not a shortcut.** I ask "why?" more often than "write this for me".
4. **Private stays private.** School solutions, passwords and personal notes never go public.

## 🗺️ How everything is connected

```mermaid
flowchart TB
    me(["Me"])

    subgraph laptop["💻 Laptop · Ubuntu Linux"]
        rules["<b>CLAUDE.md</b><br/>rules for<br/>my agents"]
        skills["<b>Skills</b><br/>security · design<br/>quality checks"]
        claude["<b>Claude Code</b><br/>coding mentor<br/>in the terminal"]
        hermes["<b>Hermes Agent</b><br/>notes · deadlines<br/>memory"]
        vault[("<b>Obsidian vault</b><br/>my second brain")]
        app["<b>second-brain-app</b><br/>Node.js server"]
        dav["<b>Vault sync</b><br/>rclone WebDAV"]
    end

    subgraph phone["📱 iPhone"]
        pwa["<b>Home-screen app</b><br/>deadlines · grades<br/>works offline"]
        obsm["<b>Obsidian</b><br/>mobile"]
    end

    subgraph models["☁️ Models (API)"]
        claudem["<b>Claude</b><br/>main model"]
        ds["<b>DeepSeek</b><br/>fallback model"]
    end

    me --> claude
    me --> hermes
    rules -. guides .-> claude
    rules -. guides .-> hermes
    skills -. used by .-> claude
    skills -. used by .-> hermes
    claude --> claudem
    hermes --> claudem
    hermes -.->|"when Claude hits a limit"| ds
    claude <-->|"reads / writes"| vault
    hermes <-->|"reads / writes"| vault
    vault -->|"read-only"| app
    vault <--> dav
    app -->|"Tailscale · private HTTPS"| pwa
    dav <-->|"Tailscale · private HTTPS"| obsm
```

## 🧰 My stack

| Tool | What I use it for |
|---|---|
| **Obsidian** | My "second brain": every topic I learn is saved and explained, so I can come back to it |
| **Claude Code** | Mentor for C, Linux and git; explains, reviews, gives hints |
| **Hermes Agent** | Assistant that organizes notes, tracks deadlines and remembers how I work |
| **Claude (API)** | The main model that thinks behind my assistant |
| **DeepSeek (API)** | Fallback model: when the main model hits a daily limit, my assistant keeps working |
| **CLAUDE.md** | One rules file that tells every agent where things belong and what it must never do |
| **second-brain-app** | My own iPhone app: deadline countdown and grades straight from my notes |
| **Tailscale** | Private network between my laptop and phone; nothing is open to the internet |
| **Skills** | Reusable checklists for my agents: security review, design review, web quality audit |

## 🧩 How I use skills

A skill is a ready-made set of instructions an agent loads for one kind of job.
I use them so the AI checks my work the same careful way every time, and so I learn
what a professional would look at.

- **Security first.** Before a website or a database goes live, a security skill reviews it:
  can someone get into the database, are secrets kept out of the code, are forms and
  HTTP headers safe. I read every finding and ask *why* it is a risk before anything is fixed.
- **Two sessions, two roles.** One AI session builds the page, a second one only guards
  security and never touches the design. They never edit the same file.
- **One design skill at a time.** Mixing several design skills gives a generic "AI template"
  look, so every phase gets exactly one.
- **Audit before fixing.** Every review first lists the problems (file, line, why),
  and changes happen only after I agree. That is where I learn the most.

I use AI for the harder parts I don't know yet or want to learn, not to skip the learning.

## 📈 Journey

| When | What I did | What I learned |
|---|---|---|
| Oct 2026 | Started an Obsidian vault for school and connected Claude Code | A note is only worth something if I write it in my own words — copying is not learning |
| Oct 2026 | Published my first repo, [linux-notes](https://github.com/07Adam/linux-notes) | A README and a .gitignore are part of the work, not optional extras |
| Oct 2026 | Set up Hermes Agent with rules, skills and memory | An agent needs rules and memory, otherwise it repeats the same mistakes every session |
| Nov 2026 | Built second-brain-app: my own iPhone app reading my notes | How a PWA is installed on a phone, and why offline mode needs a service worker |
| Nov 2026 | Synced the vault to my iPhone for free over Tailscale | A private network is safer than opening a port to the internet |
| Nov 2026 | Added a second model (DeepSeek) as an automatic fallback for my assistant | One model is a single point of failure — the fallback keeps my system alive. And an API key belongs in a local `.env` file, never in git |
| Nov 2026 | Started building websites for small local businesses, with a security check before every launch | Security is part of the job, not a bonus: a database or a form is the first thing an attacker tries |
| Dec 2026 | Added a personal cloud agent (Muse) that looks for student IT jobs every week, even when my laptop is off | A laptop agent stops when the laptop does; some jobs need an agent that keeps running |

## 💡 What I've learned so far

- An AI agent is only as good as the rules you give it. A clear `CLAUDE.md` saved me from
  repeating the same instructions every session.
- Writing notes in my own words shows me fast what I don't understand yet.
- Saying "don't write the code, only give me a hint" is harder, but I actually remember the result.

## 🧪 Try my setup

This repo also contains an empty copy of my setup, so you can build your own.

| Path | What it is |
|---|---|
| [`vault-template/`](vault-template/) | Folder structure of my vault (empty, no personal notes) |
| [`vault-template/05 - Šablóny/`](vault-template/05%20-%20%C5%A0abl%C3%B3ny/) | My real note templates (in Slovak) |
| [`examples/vault-CLAUDE.md`](examples/vault-CLAUDE.md) | Rules file for AI agents, translated to English |

1. Install [Obsidian](https://obsidian.md) and open `vault-template/` as a vault.
2. In Settings → Templates, set the template folder to `05 - Šablóny`.
3. Copy `examples/vault-CLAUDE.md` into the vault root as `CLAUDE.md` and change the rules to your own.
4. Point your AI agent at the vault folder.

## 📝 Next

- Add a step-by-step guide to setting up Hermes skills.
- Write down which prompts work best for learning (and which don't).
