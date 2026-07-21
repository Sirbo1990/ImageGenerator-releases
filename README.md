# Aperture

**AI image generation, upscaling & music — as a native Mac app.**

Aperture is a fast, local desktop studio for Google's and OpenAI's latest generative models. No subscription, no middleman: you bring your own API keys and pay the providers directly — Aperture is free.

<p>
  <a href="https://github.com/Sirbo1990/ImageGenerator-releases/releases/latest"><b>⬇️ Download the latest version (macOS, Apple Silicon)</b></a>
</p>

![Aperture — generation view with justified results gallery](screenshots/generation.jpg)

---

## 💡 Why Aperture?

Web-based AI tools trap your results in the browser: you generate, then click, download, rename, and sort — image by image. Aperture removes that wall. **Every image lands on your Mac the moment it's generated**, in the folder you choose, with clean filenames — instantly ready for Photoshop, Lightroom, Affinity and all the good old tools your real workflow lives in. Generate in batches, keep working locally.

## ✨ What it does

- 🎨 **Image generation** — Google **Nano Banana 2**, OpenAI **GPT Image 2** and **FLUX 2**, with batch generation, aspect-ratio, quality and quantity controls
- 🎬 **Cinema Studio** — craft cinematic images without prompt engineering: pick a lens (anamorphic, 85mm portrait, fisheye…), aperture (f/1.4 heavy bokeh to f/11 deep focus) and camera look from curated menus, and Aperture composes the prompt for you
- 🪄 **Prompt Builder** — a chat assistant (powered by Gemini) that interviews you and crafts optimized prompts for 6 model families: Midjourney, GPT Image 2, Nano Banana, Kling, Seedance and Lyria — with image attachments as references and full prompt version history
- 🔍 **AI upscaling** — enlarge results with a before/after comparison slider
- 🎵 **Music generation** — create tracks with Google **Lyria 3**
- 🖼️ **Beautiful gallery** — results in a continuous justified layout with natural aspect ratios, hover actions and one-click reuse
- 📁 **Session history** — every generation is saved locally and organized into sessions
- 🔄 **Auto-updates** — the app checks for new versions and updates itself in one click

![Prompt Builder — chat-based prompt crafting with model tabs and version history](screenshots/prompt-builder.png)

<table>
  <tr>
    <td align="center"><b>Cinema Studio</b><br>cinematic looks without prompting</td>
    <td align="center"><b>Generation settings</b><br>quantity, ratio, thinking, up to 4k</td>
    <td align="center"><b>Output</b><br>straight into your project folder</td>
  </tr>
  <tr>
    <td><img src="screenshots/cinema-studio.png" alt="Cinema Studio panel"></td>
    <td><img src="screenshots/settings.png" alt="Generation settings panel"></td>
    <td><img src="screenshots/output.png" alt="Output folder panel"></td>
  </tr>
</table>

## 🔑 Bring your own keys

Aperture ships with **no keys, no accounts, no telemetry**. On first launch you add just **two keys**:

- **Google AI Studio** key ([get one free](https://aistudio.google.com/apikey)) — for Nano Banana 2, Lyria 3 and the Prompt Builder
- **Fal.ai** key ([fal.ai](https://fal.ai)) — for GPT Image 2, FLUX 2 and upscaling

Keys are stored in the **macOS Keychain** on your machine and are only ever sent to Google/Fal directly. Your images and music are written to folders you choose — nothing leaves your Mac otherwise.

## 📦 Install

1. Download the `.dmg` from the [latest release](https://github.com/Sirbo1990/ImageGenerator-releases/releases/latest)
2. Open it and drag **Aperture** into **Applications**
3. **First launch:** right-click the app → **Open** → **Open**
   (the app is not notarized with Apple, so macOS shows a warning once — if macOS says the app "is damaged", run this once in Terminal instead: `xattr -cr /Applications/Aperture.app`)
4. Add your API keys under **Settings** and start generating

**Requirements:** Mac with Apple Silicon (M1 or newer), macOS 13+

## ⬆️ Updating

Aperture updates itself automatically.
**Exception:** if you are on **v0.3.2 or older**, the auto-updater will show a signature error one time (the update key was rotated) — simply download the latest `.dmg` from this page and reinstall once. After that, auto-updates work again.

---

*Source code lives in a private repository; this repo hosts the release builds and the update feed.*
