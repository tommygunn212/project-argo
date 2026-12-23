# ARGO · Local voice assistant

Talk to your computer, ask about system health, or control your music. ARGO runs a dashboard on your machine so you can see what the microphone picked up, which tool handled the request and how the assistant responded.

[Getting started](GETTING_STARTED.md) · [Installation](INSTALL.md) · [Feature guide](docs/ARGO_FEATURE_GUIDE.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Changelog](CHANGELOG.md)

## Choose a voice path

| | Classic | Smooth Voice |
| --- | --- | --- |
| Best for | Local commands and inspecting each stage | Back-and-forth conversation |
| Audio path | Voice detection → transcription → intent routing → speech | Browser microphone → LiveKit → OpenAI Realtime → audio |
| Configuration | Choose a transcription engine, language model and voice | Configure [LiveKit and Realtime](docs/LIVEKIT_REALTIME_VOICE.md) |
| Entry point | [Classic pipeline](core/pipeline.py) | [Realtime agent](livekit_realtime_agent.py) |

**Where audio goes depends on your configuration.** Classic supports local engines and cloud providers. Smooth Voice uses an external model. Check your selected providers before using the microphone.

## First conversation

1. Follow the [setup guide](GETTING_STARTED.md) and start ARGO with `python main.py`.
2. Open the [dashboard](http://localhost:8000/v2) or the [classic debugger](http://localhost:8000).
3. Ask **“How much memory is my computer using?”** Watch for the transcript and the system health result. ARGO can answer system questions directly from local tools.
4. If speech or playback fails, check the audio device configuration below and the [diagnostics guide](docs/SELF_REPAIR.md).

## What you control

- **Multi-engine STT** — OpenAI Cloud (`gpt-4o-mini-transcribe`), Azure, Faster Whisper, OpenAI Whisper — switchable at runtime.
- **Multi-engine TTS** — OpenAI TTS (`gpt-4o-mini-tts`, 13 voices), Edge TTS, Azure Neural — switchable at runtime.
- **Avatar selection** — [Compare the available display options](docs/AVATAR_SELECTION.md).
- **Speaker identity groundwork** — Speechmatics speaker-ID readiness is exposed in status for future "who is who" voice detection.
- **Phone/iPad ready status** — `/api/mobile-access` reports the same-network URL for testing ARGO from another device.
- **14 gate tuning sliders** — adjust VAD, barge-in, confidence, tokens, and verbosity in real time.
- **Deterministic system facts** — system health/specs never call the LLM.
- **Natural language flexibility** — supports colloquial phrasing for core commands.
- **Self-diagnostics** — ARGO can check its own health and propose fixes.
- **Approval-gated repair loop** — plain-language repair requests trigger diagnostics; ARGO proposes one bounded runtime repair, rechecks after approval, and can hand a scoped code repair to local Codex/Astra only after a second visible approval.
- **Repair review** — Astra prepares an isolated checkout; System shows its diff and independently captured test output before you apply the reviewed patch. See [Self Repair](docs/SELF_REPAIR.md).
- **Security aware** — binds are configurable; local dev can serve the dashboard to the LAN for phone/iPad testing.
- **Memory backend choice** — SQLite by default, optional PostgreSQL backend for durable long-term memory experiments.

[Documentation index](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Version](VERSION) · [Disclaimer](ARGO_DISCLAIMER.md)

## Architecture Overview

```
Smooth voice: Browser mic → LiveKit WebRTC → OpenAI Realtime → LiveKit audio
Classic path: Audio → VAD → STT → LLM router → TTS
                         ↘︎ Memory backend (SQLite/PostgreSQL/Mem0)
                         ↘︎ WebSocket (live status + logs) → UI (v1 + v2)
```

- Audio frames are continuously monitored by **VAD**.
- Smooth voice mode lets one realtime session own listening, speaking, and interruption.
- Detected speech is transcribed by **STT** (OpenAI Cloud, Faster Whisper, or Azure).
- Conversational prompts use the configured **LLM router** (OpenAI, Ollama, or Gemini) with an explicit primary provider and optional fallback chain.
- Durable explicit memories are stored through `core.memory_store` using SQLite by default or PostgreSQL when configured.
- Responses are synthesized by **TTS** (OpenAI, Edge, or Azure Neural).
- The UI receives **live logs + status** over WebSocket.

---

## Install & Run

### Requirements
- **Python:** 3.10+ (3.11 recommended)
- **Ollama** running locally (LLM)
- **Piper** installed or callable via `python -m piper`
- **OpenRGB** (optional, for lighting control)

### Setup
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Start Required Services
```powershell
ollama serve
```
Ensure the model is available:
```powershell
ollama pull qwen:latest
```

### Optional PostgreSQL Memory Backend
SQLite remains the default. To try PostgreSQL for durable memory:

```powershell
$env:ARGO_MEMORY_BACKEND="postgres"
$env:ARGO_POSTGRES_DSN="postgresql://argo:argo@localhost:5432/argo"
python scripts/migrate_memory_to_postgres.py --dsn $env:ARGO_POSTGRES_DSN
```

PostgreSQL is currently used for explicit memory records and the new conversation-turn storage table. If Postgres is not configured, ARGO stays on `data/memory.db`.

### Run ARGO
```powershell
.\scripts\start_livekit_realtime.ps1
python main.py
```

### Open the UI Debugger
- http://localhost:8000
- http://localhost:8000/v2

### Test From Phone Or iPad

Start ARGO, open `http://localhost:8000/api/mobile-access`, then use the reported `http_url` from a device on the same network. The browser must allow microphone access for **Start Smooth Voice**.

### Phone Vision

From a phone on the same Wi-Fi, open `/v2`, choose **Tools → Phone Vision**, select or capture an image, enter a question, and press **Analyze Image**. Images are sent only when the visible action is pressed; ARGO does not continuously stream camera frames. See [next upgrades](docs/ARGO_NEXT_UPGRADES.md) for the deliberately deferred live-frame mode.

### Provider routing

`config.json` controls `llm.providers`, `llm.primary`, `llm.fallbacks`, and `llm.mode`. Provider API credentials stay in environment variables. The backend router is implemented; the `/v2` settings controls and a manual compare mode are planned work.

---

## Music Indexing (Local-First)

ARGO supports a local JSON music index for fast, deterministic playback.

- Index path: data/music_index.json
- Build it with: scripts/rebuild_music_index.py
- Enable local mode with: MUSIC_SOURCE=local

Jellyfin ingest is optional and no longer required for music commands.

---

## Audio Device Configuration

Set device indices in config.json:

```json
{
    "audio": {
        "input_device_index": 35,
        "output_device_index": 34
    }
}
```

---

## Lighting Control (OpenRGB)

Lighting commands target OpenRGB devices when these are set:

- OPENRGB_EXE=path\to\OpenRGB.exe
- OPENRGB_DEVICES=0,1

OpenRGB server must be running.

---

## System Health & Hardware (Deterministic)

These queries are **deterministic** and **never call the LLM**:
- CPU, memory, GPU, OS, motherboard identity
- Disk health and free space (including per-drive queries)

Examples:
- “How full is my D drive?”
- “Which drive has the most free space?”
- “What drive is the fullest?”

---
## Deterministic vs LLM Intent Routing (v1.6.1+)

ARGO distinguishes between **canonical commands** and **LLM-routed queries**:

### Canonical Commands (Always Deterministic)
- System health / hardware queries (CPU, memory, GPU, disk)
- Music playback commands
- Lighting control (OpenRGB)
- Stop / pause / resume commands

These commands **bypass STT confidence gates** entirely. Even if Whisper reports low confidence, canonical commands execute immediately without LLM fallback.

### LLM-Routed Queries
- General knowledge questions
- Conversational requests
- Ambiguous or unstructured input

If a query contains an **unresolved noun phrase** (e.g., "tell me about it" with no prior context), ARGO responds with a clarification prompt instead of LLM speculation.

### Confidence Gating Behavior
- Canonical/deterministic commands: **No confidence gate** — always execute
- LLM queries: Subject to STT confidence thresholds
- Unresolved references: Clarification prompt, no LLM call

---
## Release history

See the [changelog](CHANGELOG.md) for milestones and the [previous README](https://github.com/tommygunn212/project-argo/blob/3f3b193b2302a515c02abc2121e7700346fb009c/README.md) for earlier setup notes.

## Issues & Fixes

### 1) Piper not found
**Symptom:** Logs show `Piper not in PATH` or no TTS output.  
**Fix:** Install Piper and ensure it’s callable (`python -m piper` works). The UI will surface this in the Solutions panel.

### 2) No audio output
**Symptom:** TTS logs appear but nothing plays.  
**Fix:** Verify your output device index and that the device is not muted. Check device list in logs and set output index accordingly.

### 3) Over‑sensitive VAD
**Symptom:** Frequent false triggers or constant interruptions.  
**Fix:** Increase VAD threshold in `main.py` to reduce sensitivity.

### 4) Whisper hallucinations / empty transcriptions
**Symptom:** STT returns empty or nonsense for quiet audio.  
**Fix:** Speak closer to the microphone or raise input gain. Ensure audio normalization is enabled in `main.py`.

---

## Testing

Run the test suite with:
```powershell
.\.venv\Scripts\python.exe -m pytest tests -q --tb=line
node --test tests\test_avatar_motion.cjs
```

Treat the command output as the current test baseline. Historical release notes may
contain older counts, but they are not evidence of the present suite state.

---

## Quick Start Validation
A new user should be able to:
1) Clone repo
2) Install deps
3) Run `python main.py`
4) Open http://localhost:8000 and see live system state

If your setup does not match that flow, check the Issues section and logs in the UI.
