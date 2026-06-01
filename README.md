# zone2-companion

A voice-controlled Claude Code assistant that runs on my laptop and is accessible from anywhere via Telegram. Built for hands-free productivity during Zone 2 cardio runs.

## Why I built this

- do 90 minutes of Zone 2 runs occasionally. Due to Singapore's heat and humidity, the pace is awfully slow and I wanted to maximise my time by working on projects while running slowly.
- The standard Claude mobile app doesn't connect to my local codebase or running processes. Claude Code's remote control is browser-only with no voice layer
- I wanted to speak a question into my phone and hear the answer back Claude Code. 
- The architecture is deliberately simple: no public IP, no port forwarding, no tunnel. The bot dials outbound to Telegram's servers and everything else stays local

## Architecture

```
Phone (Telegram)
    │  voice note (ogg/opus)
    ▼
Telegram servers ──outbound polling──▶ Laptop @ home
                                            │
                                            ├─ Grammy bot (TypeScript)
                                            ├─ Groq Whisper API  (STT, free tier)
                                            ├─ Claude Agent SDK
                                            │    └─ Claude Code CLI (Pro OAuth)
                                            │         └─ cwd = active project
                                            │              └─ bash / file / edit / MCP
                                            └─ Groq Orpheus TTS
                                                 └─ edge-tts fallback on quota hit
```

The laptop only makes outbound connections (Telegram, Groq, Anthropic). No inbound ports, no tunnel, no public IP required.

## Features

- **Voice in / voice out** — send a voice message, get a spoken reply via Telegram voice note
- **Full Claude Code capabilities** — bash commands, file read/write/edit, git, MCP tools, all running in the target project directory on the local machine
- **Completely free TTS path** — Groq Orpheus as primary (100 req/day free tier), with automatic fallback to edge-tts (Microsoft Edge voices, unlimited, no API key) when the daily quota is hit
- **Per-session TTS engine switching** — toggle between Groq and edge-tts mid-session via `/voiceprovider`
- **TTS-aware system prompt** — when voice mode is active, Claude automatically replies in 1–3 sentences with no markdown, leading with the bottom line
- **Service mode** — runs as a background process via `scripts/botctl.sh`, survives terminal close
- **Per-project context** — point `WORKSPACE_DIR` at any project before a run; Claude Code loads that project's `CLAUDE.md` and MCP config automatically

## Setup

### Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) (v2.1+), authenticated with a Pro or Max subscription
- Node.js 18+
- Python 3 with `pip install edge-tts`
- ffmpeg — `sudo apt install ffmpeg` on Ubuntu/WSL
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- A Groq API key from [console.groq.com](https://console.groq.com) (free, no card required)

### Installation

```bash
git clone https://github.com/Loyloyy/zone2-companion.git
cd zone2-companion
npm install
pip install edge-tts
```

### Configuration

```bash
cp .env.example .env
```

Minimum required fields in `.env`:

```ini
TELEGRAM_BOT_TOKEN=<from @BotFather>
ALLOWED_USER_IDS=<your Telegram user ID — message @userinfobot to get it>
WORKSPACE_DIR=/path/to/your/project   # change this before each run
GROQ_API_KEY=<from console.groq.com>
TELEGRAPH_ENABLED=false               # must be false — keeps responses as text for TTS
TTS_PROVIDER=groq
TTS_RESPONSE_FORMAT=opus
```

**Do not set `ANTHROPIC_API_KEY`.** If present, Claude Code CLI uses it instead of the Pro OAuth token and you get billed per token.

### First-time: accept Groq Orpheus terms

The Orpheus TTS model requires a one-time terms acceptance before it will respond:

```
https://console.groq.com/playground?model=canopylabs%2Forpheus-v1-english
```

### Prevent laptop sleep during runs

**Windows (run in PowerShell, not WSL):**
```powershell
powercfg /change standby-timeout-ac 0   # disable sleep while plugged in
powercfg /change standby-timeout-ac 30  # restore after your run
```

**Linux:** `systemd-inhibit --what=sleep ./scripts/botctl.sh prod start`

## Usage

### Before each run

Set `WORKSPACE_DIR` in `.env` to the project you want to work on, then start the service:

```bash
./scripts/botctl.sh prod start
./scripts/botctl.sh prod status
./scripts/botctl.sh prod log
```

### In Telegram

1. Send `/project /path/to/your/project` to set the working directory
2. Send `/tts` → turn on → pick a voice
3. Send voice messages — Claude Code runs on the laptop, replies arrive as voice notes

### Bot commands

| Command | What it does |
|---|---|
| `/start` | Welcome message and quick-start |
| `/project <path>` | Set working directory for Claude Code |
| `/tts` | Toggle voice replies on/off, pick voice |
| `/voiceprovider groq` | Use Groq Orpheus (primary, higher quality) |
| `/voiceprovider edge` | Use edge-tts (unlimited fallback) |
| `/status` | Session info, model, uptime |
| `/clear` | Reset conversation |
| `/cancel` | Stop a running Claude task |

### Service management

```bash
./scripts/botctl.sh prod start
./scripts/botctl.sh prod stop
./scripts/botctl.sh prod restart
./scripts/botctl.sh prod status
./scripts/botctl.sh prod log      # tail last 50 lines
```

## Project Structure

```
zone2-companion/
├── src/
│   ├── audio/            # Groq Whisper STT via native fetch (no Python dependency)
│   ├── bot/
│   │   ├── handlers/     # command, message, voice, photo handlers
│   │   └── middleware/   # auth, stale-message filter
│   ├── claude/           # Agent SDK integration, session management, MCP tools
│   ├── providers/        # Claude provider routing, user preferences
│   ├── telegram/         # Message sending, markdown rendering
│   ├── tts/              # Groq Orpheus + edge-tts fallback, per-session settings
│   └── utils/            # Download, sanitize, file-type, session-key helpers
├── scripts/
│   └── botctl.sh         # Service control (start/stop/restart/log)
├── AGENTS.md             # Agent instructions (source of truth, cross-tool)
├── CLAUDE.md             # Claude Code bridge (imports AGENTS.md)
├── GEMINI.md             # Gemini bridge (imports AGENTS.md)
├── .cursor/rules/        # Cursor rule (points to AGENTS.md)
├── .env.example
├── package.json
└── tsconfig.json
```

Runtime settings (TTS preferences, session history) are persisted to `~/.zone2bot/`.

## Tech Stack

- **[Grammy](https://grammy.dev)** — Telegram bot framework (TypeScript)
- **[Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/sdk)** — spawns Claude Code CLI as a subprocess with full tool access
- **[Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)** — bash, file I/O, edit, git, MCP tools
- **[Groq Whisper](https://console.groq.com/docs/speech-to-text)** — speech-to-text, free tier (2K req/day, 8h audio/day)
- **[Groq Orpheus](https://console.groq.com/docs/text-to-speech)** — text-to-speech primary, free tier (100 req/day)
- **[edge-tts](https://github.com/rany2/edge-tts)** — unlimited TTS fallback via Microsoft Edge online voices, no API key
- **ffmpeg** — WAV to OGG/Opus conversion for Telegram voice notes

## AI agent compatibility

Developer instructions follow the [`AGENTS.md`](https://agents.md/) open standard, so the
codebase can be edited from any AI coding tool (Codex, Cursor, Copilot, Windsurf read it
natively; Claude Code via `CLAUDE.md`, Gemini via `GEMINI.md`, both importing `AGENTS.md`).
`AGENTS.md` is the single source of truth, so the rules never drift across tools.

Note: the *product's runtime* bridges Telegram to Claude Code via the Claude Agent SDK, so
running the bot depends on Claude Code. The cross-tool support covers *working on the code*,
not swapping out that runtime.
