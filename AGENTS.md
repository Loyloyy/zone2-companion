# Zone2 Companion — Agent Instructions

Cross-tool agent guide. Any AI coding assistant (Codex, Cursor, Gemini, Claude Code, etc.)
working in this repo should read this first. It describes how to work *on* the codebase.

> Note: the product itself bridges Telegram to Claude Code via the Claude Agent SDK, so its
> *runtime* depends on Claude Code. These instructions cover editing and maintaining the code,
> which any agent can do.

## What this project is

A voice-controlled Telegram bot that bridges the user's phone to Claude Code running on the local machine. The bot handles Groq Whisper STT, spawns Claude Code via the Agent SDK in the target project directory, and returns responses as Groq Orpheus voice notes (with edge-tts as automatic fallback).

Built for hands-free use during Zone 2 runs. When TTS is active, Claude Code replies in 1–3 sentences with no markdown.

## Project structure

```
zone2-companion/
├── src/
│   ├── audio/transcribe.ts        # Groq Whisper STT via fetch
│   ├── bot/
│   │   ├── bot.ts                 # Grammy bot setup, command registration
│   │   ├── handlers/              # command, message, voice, photo handlers
│   │   └── middleware/            # auth (allowlist), stale-message filter
│   ├── claude/
│   │   ├── agent.ts               # Agent SDK integration, system prompt, TTS injection
│   │   ├── mcp-tools.ts           # In-process MCP server factory
│   │   ├── session-manager.ts     # Working directory and session state
│   │   └── request-queue.ts       # Per-chat serialization, cancel support
│   ├── tts/
│   │   ├── tts.ts                 # Groq Orpheus + edge-tts fallback
│   │   ├── tts-settings.ts        # Per-session TTS state (enabled, voice, provider)
│   │   └── voice-reply.ts         # Strips markdown, sends voice note
│   └── config.ts                  # Zod-validated env schema
├── scripts/botctl.sh              # Service control (nohup-based, prod and dev modes)
└── .env                           # Secrets — never commit
```

Settings persist to `~/.zone2bot/` (TTS prefs, session history, user preferences).

## How to run

**Dev (auto-reloads on change):**
```bash
npm run dev
```

**Prod (requires build first):**
```bash
npm run build
./scripts/botctl.sh prod start
./scripts/botctl.sh prod stop
./scripts/botctl.sh prod log
```

## Key configuration (`.env`)

| Variable | Required | Notes |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Yes | From @BotFather |
| `ALLOWED_USER_IDS` | Yes | Comma-separated Telegram user IDs |
| `WORKSPACE_DIR` | Yes | Set to target project before each run |
| `GROQ_API_KEY` | Yes | Used for both Whisper STT and Orpheus TTS |
| `TELEGRAPH_ENABLED` | Must be `false` | True causes long responses to become links TTS reads as URLs |
| `TTS_PROVIDER` | `groq` | `groq` primary, `edge` fallback — switchable per-session via `/voiceprovider` |
| `DANGEROUS_MODE` | `false` | Leave false; use `acceptEdits` permission mode |

## Hard rules

- **Never commit `.env`** — it contains the bot token and Groq API key. `.gitignore` covers it but always verify before any `git add`.
- **Never set `ANTHROPIC_API_KEY`** — if present in the environment, the Claude Code CLI silently uses it instead of the Pro OAuth token, resulting in per-token billing.
- **Never set `TELEGRAPH_ENABLED=true`** — breaks TTS by converting long responses to Telegraph links.

## TTS system prompt injection

`src/claude/agent.ts` appends `TTS_VOICE_PROMPT` to the system prompt when `isTTSEnabled(sessionKey)` returns true. This enforces brevity (1–3 sentences, no markdown, bottom-line-first) for audio output. The prompt is per-session — desk sessions with TTS off are unaffected.

## edge-tts fallback

`src/tts/tts.ts` catches Groq TTS errors and retries via a Python subprocess (`python3 -m edge_tts`) when `isRateLimitError` is true. Requires `pip install edge-tts` and Python 3 in PATH. Voice is hardcoded to `en-US-AriaNeural`.
