<p align="center">
  <img src="images/icon.svg" width="88" height="88" alt="">
</p>

<h1 align="center">Librewispr</h1>

<p align="center">
  <strong>Free dictation for Mac.</strong><br>
  Hold <kbd>⌥</kbd> <kbd>Space</kbd> and talk. Your words are transcribed on your Mac and typed into any app.
</p>

<p align="center">
  <a href="https://github.com/librewispr/releases/releases/latest"><img src="https://img.shields.io/github/v/release/librewispr/releases?style=flat-square&color=8b5cf6&label=latest" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-334155?style=flat-square" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/Apple-silicon-334155?style=flat-square" alt="Apple silicon">
</p>

<p align="center">
  <a href="https://github.com/librewispr/releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://librewispr.app">Website</a>
</p>

<p align="center">
  <img src="images/demo.gif" width="560" alt="The recording pill follows a voice saying &quot;the meeting is at two pm&quot;, and the text typed is &quot;The meeting is at 2:00 PM.&quot;">
</p>

## Features

- **Recording:** hold the shortcut while you talk, or press once to start and again to stop.
- **Formatting:** "fifty dollars" becomes $50.00. Also dates, times, lists and emails, in English, Portuguese, French, Spanish and Italian. Filler words are removed.
- **Vocabulary:** add names and jargon, with the mistakes to correct.
- **History:** replay or copy the last 30 days of dictations.
- **AI cleanup:** off by default. Works with ChatGPT, Claude, Gemini, Groq, OpenRouter or a local model.

## Privacy

Your audio never leaves your Mac. No account, no telemetry.

The app goes online to download models and check for updates. If you turn on AI cleanup, the transcribed text, your vocabulary and the name of the app you are dictating into go to the provider you choose.

Librewispr is free but not open source. Releases are signed with an Apple Developer ID and notarized by Apple.

## Models

| Model | Languages | Dictation time | Word errors | Memory |
|---|--:|--:|--:|--:|
| **Parakeet Ultra** (default) | 25 | 55 ms | 5.3% | 3.6 GB |
| **Parakeet Ultra Compact** | 25 | 149 ms | 5.6% | 1.4 GB |
| **Cohere Transcribe 2.0** | 14 | 116 ms | 4.2% | 2.7 GB |
| **Whisper Large V3 Turbo** | 99 | 526 ms | 6.2% | 1.8 GB |
| **Whisper Small** | 99 | 186 ms | 11.5% | 0.8 GB |

Measured on an M4 Max. On a Mac with less than 16 GB of memory, the app recommends the compact model.

## Install

Download the `.dmg` from the [latest release](https://github.com/librewispr/releases/releases/latest) and drag Librewispr to Applications. The first launch asks for macOS permissions and downloads a model. Updates install from Settings.

Found a problem? [Open an issue](https://github.com/librewispr/releases/issues).
