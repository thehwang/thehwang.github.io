---
title: "Scripta got a CLI: local meeting audio for Agents, still zero cloud"
date: 2026-03-20T10:00:00-06:00
draft: false
author: Author
description: "From dual-channel macOS app to scripta-cli — file ASR with whisper.cpp, overlap cleanup, Ollama summaries, session history, and a thin Agent Skill. Nothing leaves your Mac."
categories: [Scripta]
tags: [scripta, macos, whisper, agents, local-ai, cli]
canonicalURL: "https://github.com/thehwang/Scripta"
ShowToc: true
---

*Follow-up to [Building a 100% local meeting transcription app for macOS](https://dev.to/thehwang/building-a-100-local-meeting-transcription-app-for-macos-with-whispercpp-and-screencapturekit) and [scheduled recordings in v3.4.7](https://dev.to/thehwang/scripta-347-schedule-local-meeting-recordings-without-sending-anything-to-the-cloud). The app still records live. What’s new is what happens **after** the call — and who can drive it.*

## The awkward gap

Scripta already did the hard part on the Mac:

- Dual-channel capture (mic + system audio)
- Live transcript in the UI
- Local Ollama summaries
- Named history under `~/Documents/ScriptaScripts/`

Then I’d open Cursor or Claude Code and… paste a path by hand. Or worse: re-explain that **nothing should leave the machine**, while hoping the Agent didn’t “helpfully” upload the recording somewhere.

Agents are great at chaining tools. They are terrible at guessing a GUI. What was missing wasn’t another cloud ASR API — it was a **boring, scriptable, on-device CLI**.

So we built one.

## What shipped

```
AI Agent  →  Scripta Skill (thin)  →  scripta-cli  →  whisper.cpp + Ollama
                                              ↓
                         ~/Documents/ScriptaScripts/  (same as the app)
```

| Command | What it does |
|---------|----------------|
| `scripta doctor` | Is the Whisper model there? Is Ollama up? |
| `scripta transcribe <audio>` | File → local whisper.cpp → markdown + JSON |
| `scripta summarize <transcript>` | Transcript → local Ollama → summary |
| `scripta process <audio>` | Transcribe + summarize + meeting report in one shot |
| `scripta session list` | List App history from `ScriptaScripts` |
| `scripta session export <id>` | Hand an Agent the paths (or a text copy) for one meeting |

Live dual-channel recording stays in **Scripta.app**. The CLI does **not** grab the mic or ScreenCaptureKit. That keeps TCC out of Agent workflows and keeps the privacy story honest: you point at a file you already have.

## Why whisper.cpp for files (and not SFSpeech)

In the app, **Remote** still uses Apple’s on-device `SFSpeechRecognizer` for low-latency live captions. That’s fine for “words appearing while someone talks.”

For a one-hour `.m4a` handed to an Agent, SFSpeech is the wrong tool:

- Speech Recognition permission in a headless CLI is a UX nightmare
- Long sessions restart recognition tasks and **drop content** (we measured this — GUI Remote draft vs offline Whisper on the same file was ~1.8k vs ~10k words)
- You can’t pin model, language, or reproducible JSON the way Agents need

So CLI file ASR is **whisper.cpp only**. Same family as the mic path in the app, same model download under Application Support, same “audio never leaves the Mac” claim.

## The hour-long meeting problem: overlap soup

First offline pass used short chunks (the live engine’s 5s habit). On a ~58‑minute meeting export, that meant **1,108 segments** of sticky tape — every boundary restating the previous sentence.

We changed the file path to **30s chunks / 2s overlap**, then added a real **overlap deduper** (prefix strip, near-duplicate merge, internal echo collapse — without lowercasing your transcript into mush).

Same audio, after cleanup: **~813 segments**, adjacent “sounds like a repeat” rate roughly **halved**. Still not perfect ASR. Suddenly **readable**.

That’s the difference between “Agent can summarize this” and “Agent drowns in duplicated noise.”

## Sessions: the App history Agents can finally see

Every finished recording already lands in:

`~/Documents/ScriptaScripts/<yyyy-MM-dd_HH-mm-ss>/`

with `transcript.md`, `session.json`, and often `audio-system.m4a` / `audio-mic.m4a`.

New commands:

```bash
scripta session list --limit 20
scripta session export 2026-12-08_13-07-44
scripta session export 2026-12-08_13-07-44 --output /tmp/out
```

`list` is “what meetings do I have?”  
`export` without `--output` is “give me the paths.”  
With `--output`, it copies text artifacts (default: **no** multi‑dozen‑MB audio unless you pass `--include-audio`). Read-only. No delete. No silent overwrite.

Agents stop spelunking your Documents folder. They ask Scripta.

## Thin Skill, fat computer

The Agent Skill under `skills/scripta-meeting-assistant/` is intentionally boring: validate arguments, call the local CLI, refuse to ship audio to random tools. Models and binaries stay on the machine (install helpers pull `scripta-cli` + `ggml-base.bin` into Application Support — not into the Skill ZIP).

That split matters:

- **Skill** = instructions + guardrails  
- **CLI** = engines  
- **App** = live capture + UI  

If someone asks “does Scripta upload meetings?” the answer stays: **the transcription and summary path we ship does not.** Your Agent session is still your Agent session — we don’t pretend otherwise.

## Try it

Build the CLI (product name is `scripta-cli` so it doesn’t collide with `Scripta` on case-insensitive APFS):

```bash
swift build --product scripta-cli
./scripts/scripta doctor --format json
./scripts/scripta process ~/Meetings/weekly.m4a --output ~/Meetings/out --overwrite
./scripts/scripta session list --limit 5
```

**App** (live record + schedule): [github.com/thehwang/Scripta](https://github.com/thehwang/Scripta)

```bash
curl -fsSL https://raw.githubusercontent.com/thehwang/Scripta/main/scripts/install.sh | bash
```

## What’s next (and what isn’t)

Next up for Agents: packaging/polish of the Skill, maybe “enhance this session with offline Whisper” from App history.  

Not next: ripping live Remote off SFSpeech just to mirror the CLI. Live latency and offline completeness are different jobs. We’ll keep them that way until a real dual-Whisper product decision earns the heat and memory cost.

---

*Scripta is MIT-licensed. The new CLI processes files you give it, on your Mac, with whisper.cpp and optional local Ollama — because the meeting still shouldn’t have to leave the building.*
