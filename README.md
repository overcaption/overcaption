# Overcaption

**The free offline subtitle studio for macOS and Windows.**

Overcaption transcribes video on your machine with on-device speech recognition, gives you a real editor to fix text and timing on a waveform, translates locally into more than 50 languages, and exports SRT, VTT and plain text or burns styled subtitles straight into the video. No account, no uploads, no watermark. It works with the network cable unplugged.

<p>
  <a href="https://api.overcaption.com/download?platform=mac&src=github"><b>Download for macOS</b></a> (Apple Silicon) ·
  <a href="https://api.overcaption.com/download?platform=win&src=github"><b>Download for Windows</b></a> (10/11) ·
  <a href="https://overcaption.com/?src=github">Website</a> ·
  <a href="https://overcaption.com/help">User guide</a>
</p>
<br/>
<p align="left">
  <img src="hero-editor.png" alt="The Overcaption editor: waveform timeline, subtitle list and styled video preview" width="720">
</p>

## About this repository

Overcaption is **not open source**, and this repo contains no code. It exists for three things:

- **[Releases](../../releases)**: every version, with signed installers and release notes. Watch the repo to get notified of updates.
- **[Issues](../../issues)**: the official bug tracker and feature request queue. If something breaks, this is the fastest way to reach the developer.
- A place to say clearly what the app is and is not.

Since you cannot read the code, the honest version of the privacy claim is: your videos are never uploaded, and you can verify it. Once the models you use are downloaded, block the app in your firewall and transcription, editing, local translation and export keep working. The network is used for update checks, one-time downloads, usage statistics if you opt in, crash reports you choose to send, activating a license, and two optional Pro features that say so: cloud transcription, which sends the audio, and cloud translation, which sends the subtitle text. Details on the [privacy page](https://overcaption.com/privacy).

## What it does

- On-device speech recognition with word-level timestamps and hallucination filtering
- A modern subtitle editor: waveform retiming, keyboard shortcuts, find and replace, quality checks (reading speed, line length, overlaps)
- Local translation into 50+ languages with a choice of downloadable models
- Styled subtitles, burned into the video up to 1080p exactly as in the preview
- Correct rendering for Arabic, Hebrew, Indic and Thai scripts, and CJK line breaking
- Imports and exports SRT and VTT, plus plain-text export
- A command, `overcaption`, for scripts and AI agents
- Free, no account, no watermark, no uploads

## Command line and AI agents

```
overcaption transcribe talk.mp4 --to fr,de
overcaption translate talk.en.srt --to es
overcaption burn talk.mp4 talk.es.srt
```

It runs on your computer, without opening a window, and prints JSON with `--json`. It works with any agent that can run commands, such as Claude Code, Codex, GitHub Copilot, Antigravity or Grok Build (formerly Cursor). One file per command is free. See [the command](https://overcaption.com/help/command-line) and [the guide for agents](https://overcaption.com/help/ai-agents).

## Free and Pro

Everything listed above is free, with no time limit. Pro is an optional subscription with a 14-day trial. It adds:

- Word-by-word captions, titles and lower thirds, brand kits
- Batch: many files in one run, in the app or in one command
- Watch folders: new recordings are transcribed, translated and captioned as they arrive
- Cutting the video, vertical and square crops, 4K export
- Speaker detection and glossaries
- Cloud transcription and cloud translation

Details on the [pricing page](https://overcaption.com/pricing?src=github).

## Install

Use the download links above, or Homebrew on a Mac:

```
brew install --cask overcaption/tap/overcaption
```

## Requirements

| Platform | Requirement |
|---|---|
| macOS | Apple Silicon (M1 or later) |
| Windows | Windows 10 or 11, 64-bit |

## Reporting bugs

Open an [issue](../../issues/new/choose). Include your OS, the app version (shown in Settings), and what you were doing. If the app produced wrong output on a specific file, saying what kind of audio it was (music, accents, multiple speakers) helps a lot.

## Built with

Overcaption stands on excellent open source work, including [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [llama.cpp](https://github.com/ggml-org/llama.cpp), the [Bergamot translator](https://github.com/browsermt/bergamot-translator) and the Firefox Translations models, [FFmpeg](https://ffmpeg.org), [Silero VAD](https://github.com/snakers4/silero-vad), and [Apache OpenNLP](https://opennlp.apache.org). Thanks to all of them.
