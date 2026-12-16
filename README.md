# Hermes Angel Agents

A "commander + 9 specialist angels" persona template set for [Hermes Agent](https://hermes-agent.nousresearch.com) — one chief orchestrator (Michael) plus nine specialist angels to handle your daily tasks with AI: writing code, doing research, managing systems, tracking finances. Every task gets its own angel.

This template set contains **no sensitive data** (API keys, personal paths, and hardware specs are all externalized). Download, configure minimally, and start using it.

---

## What's Included?

| Angel | Role | Responsibilities |
|-------|------|------------------|
| **Michael** | Chief Orchestrator | Understands your intent, delegates tasks to the right angel, integrates results |
| **Uriel** | Coder | Writes scripts and code, runs automation |
| **Gabriel** | Researcher | Technical research, tool evaluation, information gathering |
| **Raphael** | Teacher | Knowledge-base RAG Q&A, document interpretation |
| **Raguel** | SysOps | Docker, Python environments, local model services |
| **Raziel** | Auditor | Audits other angels' output for correctness and safety |
| **Sachiel** | Finance | Side-business management, investment tracking, financial reports |
| **Saraqael** | Log & Memory | System logs, cross-session memory management |
| **Jeremiel** | Project Review | Progress tracking, performance analysis |
| **Azrael** | Data Cleanup | Disk cleanup, archive management |

---

## How to Install?

### Step 1: Download This Repository

Click **Code → Download ZIP** on the GitHub page, or clone with Git:

```bash
git clone https://github.com/chris-c86/hermes-angel-agents.git
```

### Step 2: Copy Files Into Your Hermes Directory

This template set includes a **Chinese edition** (`angel_agents_tc/`) and an **English edition** (`angel_agents_en/`). Pick the language you prefer.

#### Windows Users

1. Open File Explorer and navigate to your Hermes directory:
   ```
   C:\Users\<your-username>\AppData\Local\hermes\
   ```
   > 💡 Tip: Paste `%LOCALAPPDATA%\hermes` into the File Explorer address bar to go there directly.

2. **Copy** (not move) everything inside `angel_agents_tc\` (or `angel_agents_en\`) into this `hermes\` directory.

3. The resulting structure should look like:
   ```
   C:\Users\<your-username>\AppData\Local\hermes\
   ├── SOUL.md                    ← Michael (Chief Orchestrator)
   ├── README.md                  ← Usage guide
   └── profiles\
       ├── uriel\SOUL.md
       ├── gabriel\SOUL.md
       ├── raphael\SOUL.md
       ├── raguel\SOUL.md
       ├── raziel\SOUL.md
       ├── sachiel\SOUL.md
       ├── saraqael\SOUL.md
       ├── jeremiel\SOUL.md
       └── azrael\SOUL.md
   ```

#### macOS / Linux Users

1. Open Terminal.

2. Copy everything from `angel_agents_tc/` (or `angel_agents_en/`) into your Hermes directory (usually `~/.hermes/`):
   ```bash
   cp -r angel_agents_en/* ~/.hermes/
   ```

3. The resulting structure should look like:
   ```
   ~/.hermes/
   ├── SOUL.md
   ├── README.md
   └── profiles/
       ├── uriel/SOUL.md
       ├── gabriel/SOUL.md
       └── ...
   ```

### Step 3: Create ENV_CONFIG.md (Important!)

All persona files reference a file called `ENV_CONFIG.md`, which records your local environment configuration. **This file is not included in the repository**, because everyone's machine is different.

Create an `ENV_CONFIG.md` in the root of your Hermes directory (the same level as SOUL.md). Roughly include:

```markdown
# Environment Configuration (ENV_CONFIG.md)

## Hardware
- CPU: [e.g. Intel i7-12700K]
- RAM: [e.g. 32GB]
- GPU: [e.g. NVIDIA RTX 3080 / or "no discrete GPU"]
- OS: [e.g. Windows 11 / macOS Sonoma / Ubuntu 22.04]

## Software
- Ollama: [installed / not installed, version]
- Docker: [installed / not installed, version]
- Python: [installed / not installed, version]
- Git: [installed / not installed]

## Path Rules
- Project directory: [e.g. D:\Projects or ~/projects]
- Log directory: [e.g. D:\Logs]
- Backup directory: [e.g. E:\Backups]

## Prohibited Items
- [e.g. do not install CUDA / Miniconda / anything writing to the C: drive]
```

> ⚠️ **Note**: This file is read by the AI, so the more precisely you write it, the better the angels can fit your environment.

### Step 4: Fill In Your User Profile (Optional but Recommended)

Open `SOUL.md` (Michael) in the root directory and fill in the "User Profile" section:

```markdown
## User Profile
- Technical background: [complete beginner / experienced developer]
- Positioning: ["have AI write the code for me", not learning to code myself]
- Tool preferences: [GUI > CLI; free tools > paid tools]
- Language preferences: [e.g. English, keep technical terms as-is]
```

### Step 5: Restart Hermes

After completing the steps above, restart Hermes Agent. All angels will load the new personas automatically, and you're ready to go!

---

## A Note on Sensitive Data

This template set has all sensitive data removed:
- ❌ No API keys, passwords, or tokens
- ❌ No personal paths or hardware specs
- ❌ No personal assets or side-business lists

However, **when you configure it yourself** (e.g. filling in `ENV_CONFIG.md`), please note:
- ✅ Paths and hardware specs are fine to write (these are technical configs, not secrets)
- ❌ API keys, passwords, and tokens should **never** be written into any Markdown file
- ✅ If you need API keys, use environment variables or `.env` files (add them to `.gitignore`)

---

## FAQ

### Q: I have zero coding experience — can I still use this?

**Yes!** This template set is designed exactly for users who want "AI to do things for me". You only need to:
1. Follow the installation steps above
2. Tell Michael (the chief orchestrator) what you want to do
3. Michael delegates the task to the right angel (e.g. Uriel writes the code)

You don't need to know how to code — you only need to know how to ask.

### Q: How do I customize an angel's behavior?

Edit the corresponding `SOUL.md` file directly. For example, to change how Uriel (the coder angel) behaves, edit `profiles/uriel/SOUL.md`.

### Q: Can I use only some of the angels?

Yes. If you only want the coder angel (Uriel):
1. Keep the root `SOUL.md` (Michael is required — he is the orchestrator)
2. Keep `profiles/uriel/SOUL.md`
3. Delete the folders of the angels you don't need

### Q: Is ENV_CONFIG.md required?

**Strongly recommended.** All persona files reference this file to confirm your environment. Without it, the angels won't know your paths, hardware, or software versions, and may suggest things that don't fit your setup.

---

## License

This project is released under the **MIT License** — you are free to use, modify, and distribute it, including commercially, as long as the original copyright notice is retained.

See the [LICENSE](LICENSE) file for details.

---

## Acknowledgements

- Angel names and Latin mottos draw on traditional angelology (Judeo-Christian) and the Kabbalah Tree of Life
- This template set is designed for [Hermes Agent](https://hermes-agent.nousresearch.com)