<p align="center">
  <img src="screenshots/omnitor-icon-192.webp" width="96" height="96" alt="OmniTor icon">
</p>

<h1 align="center">OmniTor</h1>

<p align="center"><img alt="Downloads" src="https://img.shields.io/github/downloads/1tordroid/OmniTor-Releases/total?label=downloads"> <img alt="Latest" src="https://img.shields.io/github/v/release/1tordroid/OmniTor-Releases?label=version"></p>

<p align="center"><b>The first all-in-one AI app for Android.</b><br>
Connect Claude, ChatGPT, Gemini, Grok and 390+ more, merge them into one, and let the Assistant do the work.<br>
Official OmniTor, an OmniRoute client fork for Android: one OpenAI-compatible address for every app.</p>

<p align="center">
  <a href="https://github.com/1tordroid/OmniTor-Releases/releases/latest"><b>⬇ Download the latest APK</b></a> ·
  <a href="https://omnitor.tordroid.com/">Website</a> ·
  <a href="GUIDE.md">Guide</a> ·
  <a href="FEATURES.md">All features</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="screenshots/omnitor-v2-home.webp" width="200" alt="2.0 Home">
  <img src="screenshots/omnitor-v2-dashboard.webp" width="200" alt="2.0 Dashboard">
  <img src="screenshots/omnitor-v2-build.webp" width="200" alt="2.0 Build">
  <img src="screenshots/omnitor-v2-settings.webp" width="200" alt="2.0 Settings">
  <img src="screenshots/omnitor-v2-chat.webp" width="200" alt="2.0 Chat">
  <img src="screenshots/omnitor-v2-chat-answer.webp" width="200" alt="2.0 answer with bold headings">
  <img src="screenshots/omnitor-v2-two-ais.webp" width="200" alt="2.0 Two AIs talk: Gemini and ChatGPT take turns">
  <img src="screenshots/omnitor-v2-search.webp" width="200" alt="2.0 Search everything">
  <img src="screenshots/omnitor-v2-connect.webp" width="200" alt="2.0 Connect an AI: sign in with the account you already have">
  <img src="screenshots/omnitor-v2-rescued.webp" width="200" alt="2.0 Rescued files: a repaired photo and video">
</p>

## 2.0: a new look (2.0.9 is the stable release)

The screens above are OmniTor 2.0 on a phone (Coral colour, dark mode). 2.0.8 changed the dark colours and the message box, so those look a little different now. Indigo is the default; Blue, Gold, Coral and Teal are in Settings → Look, each in light and dark. Below: the offline features that are withdrawn for now, and the design 2.0.0 follows.

**Withdrawn for now, coming back** (Settings → OmniTor AI → Details): offline uncensored chat with 10 models, offline video, offline photo, offline AI photo to video and offline build tools. Built, then taken out in 1.16.0 because it ran only on the phone's processor and was too slow.

<p align="center">
  <img src="screenshots/omnitor-v2-withdrawn-1.webp" width="200" alt="Phone AI withdrawn for now, with the reason">
  <img src="screenshots/omnitor-v2-withdrawn-2.webp" width="200" alt="What comes back">
  <img src="screenshots/omnitor-v2-withdrawn-3.webp" width="200" alt="The offline models with size and RAM">
</p>

**The design**

<p align="center">
  <img src="screenshots/omnitor-v2-design-home.webp" width="200" alt="2.0 design: Home">
  <img src="screenshots/omnitor-v2-design-assistant.webp" width="200" alt="2.0 design: Chat">
  <img src="screenshots/omnitor-v2-design-dashboard.webp" width="200" alt="2.0 design: Dashboard">
  <img src="screenshots/omnitor-v2-design-build.webp" width="200" alt="2.0 design: Build">
  <img src="screenshots/omnitor-v2-design-settings.webp" width="200" alt="2.0 design: Settings">
  <img src="screenshots/omnitor-v2-design-call-bubble.webp" width="200" alt="2.0 design: call bubble over another app">
  <img src="screenshots/omnitor-v2-design-search.webp" width="200" alt="2.0 design: search everything">
</p>

## Only in OmniTor

Things no on-device chat app, AI company app or PC gateway does today, checked against what they publicly offer:

- **Gateway, sign-in and Assistant on one phone.** A full OmniRoute AI gateway, sign-in with your own Claude, ChatGPT, Gemini and Grok accounts (no API key), and an Assistant that acts. No PC, no server.
- **Two of your AIs talk to each other.** Gemini and ChatGPT (or any two you connect) take turns in a debate, review or brainstorm.
- **Merge all, on the phone.** One model name for every AI and account. At 99% quota the next takes over mid-task with a summary of the chat.
- **Photo → video with no AI quota.** The Assistant makes a short video from a photo right on the phone, free and unlimited.
- **Photo and video edits by asking.** "Make it vintage", "compress this video", "make a GIF": done on the phone, saved to your gallery.
- **Build apps on the phone.** One-tap toolchains for Android, Python, Go, Rust, .NET and more.
- **An engine that updates itself.** The gateway engine checks for updates every day and goes back by itself if a new one does not start.
- **Account safety built in.** Paced requests, ban-sign detection and a 99% quota stop.
- **The Assistant uses your phone like you do.** It opens apps, reads the screen, taps and types, and asks before anything that sends, pays, deletes or calls.
- **Damaged files, repaired before the AI reads them.** A cut-off photo or a broken video becomes a working copy; the original is never touched.

## What it does

- **One AI gateway on your phone.** A full OmniRoute server runs on the phone at `http://127.0.0.1:20128/v1`. Any app that speaks the OpenAI API can use it. No PC, no cloud, no monthly fee.
- **Connect any AI your way.** Sign in with the account you already pay for, or paste an API key. Your password goes only to the AI company. Keys stay on the phone.
- **Sign in with your website account, no API key.** Free plans work. ChatGPT, Gemini, Claude, Grok, DeepSeek, Microsoft Copilot, Perplexity, Kimi, HuggingChat and Poe: on the Dashboard, tap **Connect**, then **Or sign in with your website account**. The site's own Google, Microsoft and Apple buttons work there. Several accounts of each join Merge all.
- **Merge all AIs and accounts.** One model name, `omnitor`, for all of them. Several accounts of the same AI work too (for example 3 Claude and 2 Gemini), each with its own place. Pin them as 1, 2, 3 in any order; at 99% quota the next one takes over mid-task and gets a summary of the chat, so the work carries on.
- **An Assistant that does things.** It always uses Merge all, so a long job keeps going when one account runs out. Talk (in-app voice typing with a live bar, no Google popup) or type in English, Hindi or Hinglish, in any mix. It starts the server, merges and tests your AIs, signs into sites with your saved logins, downloads files and videos, reads your GitHub repos, installs plugins and runs real coding jobs. MCP connectors are supported. It remembers lasting facts about you, checks news, prices and versions on the web before answering, and keeps a checklist for multi-step jobs.
- **Voice call.** Tap the phone icon in the Assistant and talk. It answers out loud, then listens again; tap while it speaks to cut in. Leave the app and a small bubble floats over other apps and shows what OmniTor is doing.
- **Phone control.** The Assistant opens apps, reads the screen, taps, types and scrolls for you. It asks before anything that sends, pays, deletes or calls, and never types passwords.
- **Search everything.** One box with filter chips finds chats, messages, settings, tools, AIs, tasks, memory and files.
- **Reads almost any file up to 50 MB** (PDF, Word, Excel, PowerPoint, e-books, code, video, audio, zip) and makes PDF, Word, Excel and PowerPoint files. A damaged photo, video or audio file is repaired first: the working copy goes to Download/OmniTor Rescued, missing parts of a photo can be filled by your own image AI, and Settings → Rescued files lists every repair with its report.
- **Pictures and videos from text** with your strongest AI, or with two or three AIs at once to keep the best. **Audio overview** makes a two-voice spoken summary on the phone, with no AI quota.
- **Projects, Study mode, Translator, your own personas, chat import** from ChatGPT and Claude, a preview for web pages the AI writes, and replies that finish in the background.
- **Research and compare.** Deep research writes a report with sources from many web pages, and web answers cite sources [1] [2]. **Compare all my AIs** shows each AI's answer side by side, and **Two AIs talk** lets two of your AIs (for example Gemini and ChatGPT) take turns in a debate, review or brainstorm.
- **Scheduled tasks.** For example "every day at 08:00 give me the news". The result arrives as a notification and a new chat.
- **Your phone's assistant.** Long-press the power button to talk to OmniTor (Settings → Phone assistant). Quick-settings tile, app-icon shortcuts, Share to OmniTor and Ask OmniTor on selected text.
- **Phone actions.** Alarms and timers (OmniTor rings itself if the phone has no clock app), flashlight, music, battery, calendar, SMS, email and calls by contact name, maps, navigation, apps and the Wi-Fi, Bluetooth and volume panels. Calls, SMS and email open for you to confirm; nothing is sent by itself.
- **Home-screen widgets:** Ask, Talk, Photo, Video and File, plus a 1×1 Talk button.
- **Safe accounts.** Paced requests, ban-sign detection and a 99% quota stop help keep your AI accounts in good standing.
- **OmniTor AI, your own AI on the phone: withdrawn for now, coming back.** Offline chat, offline photo and video generation, offline AI photo to video and offline build-tool support were withdrawn on 5 December 2026 (1.16.0) because they ran on the phone's processor only and were too slow. They come back in a later update once they are fast and reliable. [What it did and why it was withdrawn](#meet-omnitor-ai-your-own-uncensored-ai-inside-your-phone).
- **Photos and videos.** Quick edits on the phone, photo → video on the phone with no AI quota, a sharp photo from any video, or use your AI accounts to enhance, restyle and turn a photo into a video.
- **Build on the phone.** One-tap toolchains for Android, iOS, Windows, Linux, macOS and media editing, plus **Coding languages**: Python, Kotlin, Java, C/C++, Go, Rust, Zig, .NET, Bun, Deno, PHP, Ruby and Lua, all newest versions.
- **Dashboard tab.** Today's answers by the hour and your AIs in merge order. Details show today's requests, success %, tokens and cost, every account's live quota (5-hour and weekly, % left, reset time) and the latest requests. The full dashboard for providers, keys, usage and combos is one tap away.

See every feature in [FEATURES.md](FEATURES.md).

## Meet OmniTor AI: your own uncensored AI, inside your phone

> **Withdrawn for now, coming back.**
> - **What:** OmniTor AI on the phone (offline chat with Mini, Max, Pro, Ultra and the other uncensored models), offline video generation, uncensored offline photo generation, offline AI photo to video, and offline support for the build tools. The quick photo → video made on the phone (no AI) works now.
> - **When:** withdrawn on 5 December 2026, in version 1.16.0.
> - **Why:** it ran on the phone's processor only (there is no graphics-chip engine for it yet), so answers were slow; it was not yet as smart as the online AIs; and offline video took hours per clip. Rather than ship it half-done, the developer pulled it to fix it properly.
> - **When it comes back:** in a later update, once it is fast and reliable. There is no date yet; What's new in the app will say when it is back.
> - **Until then:** the Assistant and Builder use the online AIs you connect. In the app these features are greyed out as Coming soon, and models you downloaded can be deleted in Settings → OmniTor AI to free space.

**What OmniTor AI did before it was withdrawn (versions 1.14.0 to 1.15.1):**
- Offline, uncensored chat with no internet, account, quota or monthly bill: OmniTor AI Mini (4B, 2.5 GB), Max (8B, 5 GB), Pro (14B, 9 GB) and Ultra (35B).
- More uncensored models: Gemma 3 12B and Gemma 3n (Google), Mistral Nemo 12B, DeepSeek R1 14B, Dolphin 3 8B and Llama 3.1 8B (Meta).
- Sat last in Merge all and answered when every online AI was out of quota. The Assistant worked offline out of the box.
- Picked the right model for the phone's RAM, marked bigger ones Experimental and went back to the recommended one by itself if one crashed.
- The engine shipped inside the app, tuned for the phone's AI instructions (about 5x faster in 1.15.1): Max loaded in about 2 seconds and answered at about 10 words a second.
- Every app on the phone could use it at `http://127.0.0.1:20128/v1`; model downloads had Pause, Resume and Cancel.
- Uncensored offline photo generation and offline video were being built when it was withdrawn.


> **OmniTor AI: our own home-made AI on the phone. The most powerful AI LLM made for mobile yet.**

<p align="center"><img src="screenshots/omnitor-v2-withdrawn-3.webp" width="260" alt="Settings in 2.0.0: the offline OmniTor AI models with size and RAM"></p>

**When it is back, this is how it works.** Every other AI app rents you someone else's brain. **OmniTor AI runs on the phone in your hand.** No internet, no account, no quota, no monthly bill, and nobody reading your chats.

- **Uncensored.** OmniTor AI answers what you ask. It doesn't lecture and doesn't refuse.
- **Offline.** Airplane mode, no signal, data off: it still answers.
- **Never runs out.** It sits last in **Merge all**. When Claude, ChatGPT and Gemini all hit their limits, OmniTor AI keeps going.
- **Made for your phone.** The engine is compiled on your own phone for your exact CPU the first time you install it.
- **Four sizes, picked for you.** OmniTor checks your RAM and storage and recommends the right one.

| Model | Size | Best for |
|---|---|---|
| **OmniTor AI Ultra** (35B) | 23.1 GB | Our biggest: 35 billion parameters. 16 and 24 GB RAM phones, experimental. |
| **OmniTor AI Pro** (14B) | 9.0 GB | 16 GB RAM phones. Strong all-rounder. |
| **OmniTor AI Max** (8B) | 5.0 GB | 12 GB RAM phones. Best balance. |
| **OmniTor AI Mini** (4B) | 2.5 GB | Fast replies, smaller phones. |

Want a bigger model than your phone is rated for? Go ahead. OmniTor marks it **Experimental**, and if it crashes the app switches back to the recommended model by itself.

OmniTor AI Max loads in about 2 seconds and writes about 6 tokens (4–5 words) a second, fully offline. Every app on the phone can use it at `http://127.0.0.1:20128/v1`, the same address as your online AIs.

Downloads show progress with **Pause, Resume and Cancel**, and pick up where they stopped. Built on Qwen3 (Alibaba, Apache-2.0), uncensored by huihui-ai, GGUF by mradermacher, engine llama.cpp (MIT).

## How OmniTor compares

OmniTor is the first all-in-one AI app of its kind: a full AI gateway, your own AI accounts, an uncensored phone model and an Assistant that does the work, together on one Android phone. As far as we know, no other app puts all of this in one place.

| | **OmniTor** | On-device chat apps<br><sub>e.g. PocketPal, AI Edge Gallery</sub> | AI company apps<br><sub>e.g. ChatGPT, Gemini</sub> | Gateways on a PC/server<br><sub>e.g. OmniRoute, LiteLLM</sub> |
|---|:-:|:-:|:-:|:-:|
| Runs on the phone, no PC | ✅ | ✅ | ✅ (cloud) | — |
| Uses the AI accounts you already have | ✅ | — | one company | ✅ |
| Sign in with your website account, no API key (free plans work) | ✅ | — | one company | partly |
| 390+ AI providers in one place | ✅ | — | — | ✅ |
| Merge all AIs, next one at 99% quota | ✅ | — | — | ✅ |
| Several accounts of the same AI, each in your order | ✅ | — | — | ✅ |
| Switch AI mid-task with a chat handoff | ✅ | — | — | ✅ |
| One OpenAI-compatible address for every app | ✅ | — | — | ✅ |
| Usage dashboard with each account's live quota | ✅ | — | partly | ✅ |
| Voice call: talk and hear the answer | ✅ | — | ✅ | — |
| Deep research with sources | ✅ | — | ✅ | — |
| Compare your AIs side by side | ✅ | — | — | partly |
| Two of your AIs talk to each other (debate, review) | ✅ | — | — | — |
| Scheduled tasks | ✅ | — | ✅ | — |
| Home-screen widget | ✅ | — | ✅ | — |
| Be the phone's assistant (long-press power) | ✅ | — | ✅ | — |
| Uncensored model on the phone, works offline | coming soon | ✅ | — | — |
| Phone model as the last fallback in the merge | coming soon | — | — | — |
| Assistant that acts: logins, downloads, repos, MCP | ✅ | — | partly | — |
| Photo and video editing on the phone | ✅ | — | — | — |
| Photo → video on the phone, no AI quota | ✅ | — | — | — |
| AI photo → video with your own accounts | ✅ | — | own models only | API only |
| Gateway engine updates itself, goes back if a new one fails | ✅ | — | — | you update it |
| Builds apps on the phone (Android, Python, Go, Rust and more) | ✅ | — | — | — |
| Account safety (paced requests, ban-sign pause) | ✅ | — | — | ✅ |
| Free | ✅ | ✅ | free tier / paid | ✅ (self-hosted) |

<sub>Based on what these apps publicly offer as of December 2026. Names are examples of each kind of app.</sub>



## Install

1. Download `OmniTor-<version>.apk` from the [latest release](https://github.com/1tordroid/OmniTor-Releases/releases/latest) or from [omnitor.tordroid.com](https://omnitor.tordroid.com/).
2. Open it and allow installs from your browser or file manager if Android asks.
3. Open OmniTor. The first start unpacks the server (about a minute), then it runs by itself.
4. Tap **Connect**, pick an AI and sign in or paste a key.

Works on phones and tablets, in portrait and landscape.

Coming from v1.12.7 or v1.12.8? Uninstall the old app once first. Every newer version updates over the top.

**Needs:** Android 15 or newer, 64-bit. Any such phone works; the build tools need a few GB free. (12 GB RAM, a Snapdragon 8 Gen 3 or newer and 512 GB storage were recommended for the offline OmniTor AI, which is withdrawn for now; that advice applies again when it comes back.) Tested on OP12 and OP15.

New to it? Read the [Guide](GUIDE.md).

## Updates

OmniTor checks for new versions by itself and installs them in one tap. **Settings → Check for updates** also updates the engine when the new release needs no new parts, and goes back by itself if the new one does not start. If the phone stays offline for a long time, the app asks you to connect once to keep going.

## Support

Open an [issue](https://github.com/1tordroid/OmniTor-Releases/issues) with what happened. From the app, use **Settings → Help → Server log → Share** and attach the log.

## Credits

Made by [Tordroid](https://github.com/1tordroid) · Website: [omnitor.tordroid.com](https://omnitor.tordroid.com/)
Gateway engine: [OmniRoute](https://github.com/cheaper-inference/omniroute) (MIT).

© 1tordroid (Tordroid Universal Labs). Free to use.
