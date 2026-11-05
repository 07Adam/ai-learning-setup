# 🧠 My AI journey

How I, a first-year Informatics student, built a personal system around AI tools
to learn faster, stay organized and make my everyday life easier.

> I'm fascinated by what AI can do. I want to understand it, not just use it.

## 👋 About me

- First-year Informatics student at TUKE (Košice, Slovakia)
- Learning: C, Linux, git and Node.js — plus how to work with AI tools without letting them do the thinking for me
- Goal: become a software developer and work with AI
- GitHub: [@07Adam](https://github.com/07Adam)

## 🧭 My rules for working with AI

1. **School code is mine.** For assignments, AI reviews my logic and gives hints — nothing more. I type every line myself, and no school assignment or solution ever appears in this repo.
2. **Notes in my own words.** If I can't explain it, I don't understand it yet.
3. **AI is a mentor, not a shortcut.** I ask "why?" more often than "write this for me".
4. **Private stays private.** School solutions, passwords and personal notes never go public.

## 🗺️ How everything is connected

```mermaid
flowchart TB
    me(["👤 Me"])

    subgraph laptop["💻 Laptop · Ubuntu Linux"]
        rules["📜 CLAUDE.md<br/>rules for both agents"]
        claude["🤖 Claude Code<br/>coding mentor in the terminal"]
        hermes["🪽 Hermes Agent<br/>notes · deadlines · skills · memory"]
        vault[("🧠 Obsidian vault<br/>school · concepts · projects")]
        app["⚙️ second-brain-app<br/>Node.js server · systemd"]
        dav["🔄 Vault sync<br/>rclone WebDAV · systemd"]
    end

    subgraph phone["📱 iPhone"]
        pwa["Home-screen app (PWA)<br/>deadlines · grades · works offline"]
        obsm["Obsidian mobile"]
    end

    subgraph models["🧠 Models (API)"]
        claudem["Claude<br/>main model"]
        ds["DeepSeek<br/>fallback model"]
    end

    me --> claude
    me --> hermes
    rules -. guides .-> claude
    rules -. guides .-> hermes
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

## 📈 Journey

| When | What I did | What I learned |
|---|---|---|
| Oct 2026 | Started an Obsidian vault for school and connected Claude Code | A note is only worth something if I write it in my own words — copying is not learning |
| Oct 2026 | Published my first repo, [linux-notes](https://github.com/07Adam/linux-notes) | A README and a .gitignore are part of the work, not optional extras |
| Oct 2026 | Set up Hermes Agent with rules, skills and memory | An agent needs rules and memory, otherwise it repeats the same mistakes every session |
| Nov 2026 | Built second-brain-app: my own iPhone app reading my notes | How a PWA is installed on a phone, and why offline mode needs a service worker |
| Nov 2026 | Synced the vault to my iPhone for free over Tailscale | A private network is safer than opening a port to the internet |
| Nov 2026 | Added a second model (DeepSeek) as an automatic fallback for my assistant | One model is a single point of failure — the fallback keeps my system alive. And an API key belongs in a local `.env` file, never in git |
