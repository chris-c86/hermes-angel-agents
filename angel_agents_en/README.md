# Angel Agents — English Edition (Download & Deploy Ready)

A "Chief Orchestrator + 9 specialist angels" multi-agent persona set (SOUL.md files), fully sanitized for public release and translated to English. Ready to drop into a Hermes home directory.

## Structure (drop-in ready)
| Path | Agent | Role |
|---|---|---|
| SOUL.md | Michael | Chief orchestrator: understand intent → delegate → integrate → deliver |
| profiles/uriel/SOUL.md | Uriel | Code generation, scripts |
| profiles/gabriel/SOUL.md | Gabriel | Technical research, tool evaluation |
| profiles/raphael/SOUL.md | Raphael | Knowledge-base RAG Q&A |
| profiles/raguel/SOUL.md | Raguel | Systems, Docker, environment maintenance |
| profiles/raziel/SOUL.md | Raziel | Auditing other agents' output |
| profiles/sachiel/SOUL.md | Sachiel | Finance, side business, investment management |
| profiles/saraqael/SOUL.md | Saraqael | Logs, memory management |
| profiles/jeremiel/SOUL.md | Jeremiel | Project review, performance analysis |
| profiles/azrael/SOUL.md | Azrael | Data cleanup, archiving |

## Usage
1. **Unzip** into your Hermes home directory (e.g. `C:\Users\<you>\AppData\Local\hermes\` on Windows or `~/.hermes/` on Linux/macOS) — the directory layout already matches the profile structure.
2. **Create ENV_CONFIG.md** in the home root: record your local paths, hardware specs, software versions, and prohibited items. All persona files reference it for environment configuration.
3. **Fill in the "User Profile" section** of the root SOUL.md (Michael): technical background, tool preferences, language preferences.
4. **Restart Hermes** — all agents load the new personas automatically.
5. Secrets (API keys, tokens) belong in environment variables or .env (gitignored) — **never in persona files**.

## Sanitization Notes (checked before publishing)
- ❌ Personal background (education, skill level, habits) → replaced with "customize as needed" template
- ❌ Absolute local paths (`E:\...` etc.) → replaced with "follow ENV_CONFIG.md"
- ❌ Hardware specifics (GPU model, CUDA/ROCm limits) → replaced with "respect ENV_CONFIG.md"
- ❌ Local service ports & internal system names → replaced with generic terms
- ❌ Personal asset lists (accounts, side projects, account statuses) → replaced with example frameworks
- ❌ Concrete project lists → replaced with "maintained by the user"
- ❌ API keys / tokens: regex-verified — none present in the originals; the English edition adds a "Sensitive Data Red Lines" section to every persona as durable protection

## Design Principles
- Keep the angelic names, mottos, and tone — that's the identity value of the artifact.
- All environment-specific content is externalized to ENV_CONFIG.md; persona files hold behavior rules only.
- Every agent has a "Sensitive Data Red Lines" section so users hold the secrets line themselves.