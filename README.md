<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
    <img src="assets/hero-light.png" alt="Chunks: learn English from the sentences you actually say" width="100%">
  </picture>
</p>

<p align="center">
  <b>A desktop app for Turkish speakers learning English.</b><br>
  You write or speak your own sentences. Chunks corrects them, collects the natural phrases (“chunks”)<br>
  into a notebook, and brings each phrase back for review before you forget it.
</p>

<p align="center">
  <a href="https://github.com/Ugurdemir34/chunks-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Ugurdemir34/chunks-releases?label=latest&color=2563eb&style=flat-square"></a>
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-desktop-14161c?style=flat-square">
</p>

<br>

## Download

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Windows</h3>
      <a href="https://github.com/Ugurdemir34/chunks-releases/releases/latest"><b>Download <code>Chunks-Setup-x.y.z.exe</code> →</b></a>
      <br><br>
      64-bit (x64) installer. New versions download in the background and install when you restart the app.
      <br><br>
      <sub>On first launch Windows SmartScreen may warn about an unrecognised app: <b>More info → Run anyway</b>.</sub>
    </td>
    <td width="50%" valign="top">
      <h3>macOS</h3>
      <a href="https://github.com/Ugurdemir34/chunks-releases/releases/latest"><b>Download <code>Chunks-x.y.z-arm64.dmg</code> →</b></a> &nbsp;Apple Silicon<br>
      <a href="https://github.com/Ugurdemir34/chunks-releases/releases/latest"><b>Download <code>Chunks-x.y.z-x64.dmg</code> →</b></a> &nbsp;Intel
      <br><br>
      The app tells you when a new version is available.
      <br><br>
      <sub>The build is not notarised. On first launch: <b>System Settings → Privacy &amp; Security → Open Anyway</b>.</sub>
    </td>
  </tr>
</table>

> [!NOTE]
> The interface is in **Turkish**. Corrections and suggestions come from an LLM through **your own free Groq API key**, and the app walks you through getting one on first launch.

<br>

## What it does

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="assets/icon-practice.svg" width="48" alt=""><br>
      <b>Conversation, not drills</b><br>
      <sub>Practice happens in topics, like a chat. Each sentence comes back with hand-drawn-style corrections. Chunks then replies to what you said and asks a follow-up question.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/icon-voice.svg" width="48" alt=""><br>
      <b>Voice chat</b><br>
      <sub>Talk instead of type. Your speech is transcribed with Whisper. Replies are read aloud by a neural voice that runs on your computer, with 9 voices to choose from.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/icon-notebook.svg" width="48" alt=""><br>
      <b>A notebook that fills itself</b><br>
      <sub>Phrases from your corrections are added automatically, with their Turkish meaning. Select any text in a reply to see what it means and save it.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <img src="assets/icon-review.svg" width="48" alt=""><br>
      <b>Four-step review</b><br>
      <sub>Each phrase goes through <i>Hear → Recall → Say → Build</i>, ending with sentences about your own life. Known phrases come back less and less often, up to 60 days apart.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/icon-mistakes.svg" width="48" alt=""><br>
      <b>Recurring mistakes</b><br>
      <sub>Every correction is labelled by mistake type. When the same kind of mistake keeps coming back, Chunks offers a short drill built from your own examples.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="assets/icon-lost.svg" width="48" alt=""><br>
      <b>Help when you’re lost</b><br>
      <sub>One tap rewrites a reply in very simple English, with the Turkish under each line. You can listen to any line, or to any text you select.</sub>
    </td>
  </tr>
</table>

<br>

## A look inside

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/practice-dark.png">
    <img src="assets/practice-light.png" alt="Practice: a conversation where the learner's sentence is corrected in place" width="100%">
  </picture>
  <br><sub><b>Practice.</b> Your sentence is corrected in place: the wrong words are struck through and the fix is written above.</sub>
</p>

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/home-dark.png">
        <img src="assets/home-light.png" alt="Home screen" width="100%">
      </picture>
      <sub><b>Home.</b> What’s due today, your streak, a recurring mistake, and your “sky”: each phrase is a star, each topic a constellation.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/review-dark.png">
        <img src="assets/review-light.png" alt="Review screen" width="100%">
      </picture>
      <sub><b>Review.</b> The “Hear” step. You listen to the phrase in a few short sentences before producing it yourself.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/notebook-dark.png">
        <img src="assets/notebook-light.png" alt="Notebook screen" width="100%">
      </picture>
      <sub><b>Notebook.</b> Phrases grouped by topic, with when each is due and how well it has settled.</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>Screenshots use sample data. Light and dark themes follow your GitHub theme.</sub></p>

<br>

## Under the hood

```mermaid
flowchart LR
    UI["React UI<br/>(renderer)"] <-->|IPC| Main["Electron<br/>main process"]
    Main --> LLM["LLM layer"]
    LLM -->|"chat · JSON mode"| Groq[("Groq API<br/>chat models + Whisper")]
    Main --> TTS["Kokoro-82M<br/>on-device TTS (ONNX)"]
    Main --> Store[("Local JSON store")]
```

- **LLM layer on Groq.** The app calls Groq's OpenAI-compatible REST API from the main process.
  - **Model choice:** the model is picked at runtime from a preference list, matched against the account's available models.
  - **Rate limits:** when a limit is hit, the request falls back to another free model. Quality-sensitive tasks skip the fallback and retry later.
  - **Validation:** every response is requested as JSON and checked by deterministic sanitisers before anything is saved.
  - **Two calls per message:** they run in parallel, one to correct the sentence and one to hold the conversation.
- **Speech.** Speech-to-text uses Whisper through Groq. Text-to-speech runs on your computer with [Kokoro-82M](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX) via `kokoro-js`. The model is downloaded once (about 90 MB), and after that reading aloud costs no API quota.
- **Spaced repetition.** A level ladder schedules reviews at 1 → 2 → 4 → 7 → 15 → 30 → 60 days. A separate half-life memory model (recall = 2<sup>−t/h</sup>) estimates how many phrases you are still learning. It is used to slow down new phrases when you are already carrying a lot.
- **Your data stays local.** Everything is stored in one JSON file on your computer, with atomic writes and a backup. The API key is encrypted with the operating system’s built-in protection where available, and it never reaches the UI. Only your practice content is sent to Groq: the sentences you write and your voice recordings.

**Stack:** Electron · React 19 · TypeScript · Vite · Tailwind CSS v4 · Vitest

<br>

## About this repository

This repository holds **releases only**: installers, update metadata and this page. The source code is kept in a private repository. If you’d like to see it, for example as part of a job application, I’m happy to walk you through it on request.

<br>

<p align="center"><sub>Made by <a href="https://github.com/Ugurdemir34">Ugurdemir34</a></sub></p>
