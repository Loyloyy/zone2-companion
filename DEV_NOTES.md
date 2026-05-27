# Dev Notes

Setup gotchas and implementation notes.

## ANTHROPIC_API_KEY must be unset

If `ANTHROPIC_API_KEY` is present in the shell environment, Claude Code CLI silently uses it instead of the Pro/Max OAuth token. Result: API charges accrue while the session appears normal.

Always verify before starting:
```bash
env | grep ANTHROPIC_API_KEY    # must return nothing
```

## TELEGRAPH_ENABLED must be false

Default in upstream is `true`. When enabled, responses over 2500 chars are published to Telegraph (telegra.ph) and the bot sends a link. TTS then reads the URL aloud — useless during a run. Set `TELEGRAPH_ENABLED=false` in `.env`.

## Groq Orpheus requires one-time terms acceptance

The TTS model `canopylabs/orpheus-v1-english` returns HTTP 400 `model_terms_required` until you explicitly accept terms at:
```
https://console.groq.com/playground?model=canopylabs%2Forpheus-v1-english
```
This is not a rate limit (429), so the edge-tts fallback does not trigger. Accept the terms once; never again.

## Groq Orpheus 200-char chunk limit

The Orpheus model accepts at most 200 characters per API call. The TTS layer splits responses into chunks at sentence boundaries. A typical 3-sentence reply = 3–5 API calls. The free tier cap is 100 requests/day (resets midnight UTC = 08:00 SGT). A 60-min run with 20 interactions at 3 chunks each ≈ 60 calls, leaving 40 for desk use. The edge-tts fallback fires automatically on 429.

## powercfg is a Windows command

`powercfg /change standby-timeout-ac 0` must be run in **Windows PowerShell**, not the WSL terminal. WSL does not have Windows power management commands.

## GROQ_TRANSCRIBE_PATH in .env.example is obsolete

The upstream `.env.example` references a `groq_transcribe.py` Python script. This repo's implementation uses native TypeScript `fetch` to call the Groq Whisper API directly — no Python subprocess, no script path needed. Leave `GROQ_TRANSCRIBE_PATH` unset.

## WORKSPACE_DIR sets the cwd per run, not per project

`WORKSPACE_DIR` in `.env` is the root directory for the project browser and the default working directory for Claude Code. Change it to the project you're working on before starting the service each time. Claude Code then has full access to that project's files, `CLAUDE.md`, and MCP config.


## Prod mode requires a build step

`botctl.sh prod start` runs `node dist/index.js`. Always run `npm run build` before starting prod after any source change. Dev mode (`npm run dev`) uses `tsx watch` and transpiles on the fly — no build needed, but has more overhead.

## edge-tts requires Python 3

Install once: `pip install edge-tts`. Verify: `python3 -m edge_tts --version`. The fallback spawns a Python subprocess — if Python 3 is not in PATH the fallback will fail silently and TTS will stop working when Groq quota is hit.

## Voice temp files are cleaned up automatically

Files at `/tmp/z2c_voice_*.ogg` and `/tmp/z2c_transcribe_*.ogg` are deleted after each transcription. The bot log shows "Cleaned up /tmp/..." confirming this. No manual cleanup needed.

## Bot log does not accumulate across restarts

`botctl.sh prod start` truncates `z2c.prod.log` (`: > logfile`) before launching. Log size is bounded to a single session. Tail it live with `./scripts/botctl.sh prod log`.
