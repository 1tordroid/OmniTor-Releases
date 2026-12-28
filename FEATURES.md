# OmniTor features

**The first all-in-one AI app for Android.** Official OmniTor, an OmniRoute client fork, turns your phone into a private AI gateway:
connect Claude, ChatGPT, Gemini, Grok and 530+ more, merge them into one, and let the Assistant do the work. (The uncensored offline AI on the phone is withdrawn for now and coming back; see below.)

## Only in OmniTor

Things no on-device chat app, AI company app or PC gateway does today, checked against what they publicly offer:

- **Tools that work together.** Ubuntu, Termux, the console and the Assistant share one bridge: each can use what the others have installed.
- **You watch the answer being made.** OmniTor shows live which of your AIs is working, what it searches, reads and finds. If one stays silent, the next one takes the question.
- **PDF work by asking, together with Docalto.** The Assistant joins, splits, compresses, locks and numbers PDFs on the phone, and hands signing and forms to the Docalto app.
- **Google's coding AIs on the phone.** Antigravity CLI and Gemini CLI install with one tap in the built-in Linux, beside Claude Code and Codex.
- **Gateway, sign-in and Assistant on one phone.** A full OmniRoute AI gateway, sign-in with your own Claude, ChatGPT, Gemini and Grok accounts (no API key), and an Assistant that acts. No PC, no server.
- **Two of your AIs talk to each other.** Gemini and ChatGPT (or any two you connect) take turns in a debate, review or brainstorm.
- **Merge all, on the phone.** One model name for every AI and account. At 99% quota the next takes over mid-task with a summary of the chat.
- **Photo → video with no AI quota.** The Assistant makes a short video from a photo right on the phone, free and unlimited.
- **Photo and video edits by asking.** "Make it vintage", "compress this video", "make a GIF": done on the phone, saved to your gallery.
- **Build apps on the phone.** One-tap toolchains for Android, Python, Go, Rust, .NET and more.
- **An engine that updates itself.** The gateway engine checks for updates every day, also fetches the new parts it needs, and goes back by itself if a new one does not start.
- **Account safety built in.** Paced requests, ban-sign detection and a 99% quota stop.
- **The Assistant uses your phone like you do.** It opens apps, reads the screen, taps and types, and asks before anything that sends, pays, deletes or calls.
- **Damaged files, repaired before the AI reads them.** A cut-off photo or a broken video becomes a working copy; the original is never touched.

## New from 2.2.5 to 2.3.4
- **Built apps** (2.3.0): the Build page lists every app you built, with Install, Share and Delete. A finished app gives one message, "Your project is built", and its file is in Download, in the folder OmniTor. Deleting it leaves your project folder and an installed app alone
- **Stop really stops** (2.3.0): the running command or download ends and no further question goes to the AI. A continued download picks up where it stopped
- **Your question stays** (2.3.0): open another chat in the middle of an answer, and the question and the answer so far are saved. Text you typed and did not send stays too. Up to 2000 chats are kept
- **Errors in plain words** (2.2.9): what happened, why, and the button that helps
- **Chat with Google Antigravity CLI** and **PDF work by asking** (2.2.8)
- **Live progress, several files at once, New chat and Incognito buttons** (2.2.7)
- **One console** (2.2.5) for this phone, another phone on a cable or Wi-Fi, and your own computer. Plain words work too, and the ready commands need no AI
- **Three access modes** (2.2.5): Normal, wireless debugging and root. OmniTor picks the best one your phone has
- **App internet** (2.2.5): switch the internet of a single app off and on again
- **System updates** (2.2.5): stop or allow the phone maker's system updates from the console's ready commands
- **Backup** (2.2.5): AI accounts, chats, saved logins, connectors and settings in one file with a password, to restore on this or another phone
- **From an AI's answer to a real app** (2.2.5): paste or share a long answer with code, and the Assistant turns it into files and builds it

## New in 2.0
- **A new look:** calm, clean screens. Home shows the server and how many of your AIs are ready
- **Your AIs** has its own page: connect an AI, merge all, and change the answer order. **Today's numbers** on Home opens the Dashboard with today's answers by the hour
- **Tablets and landscape:** the tabs move to a side rail and the screens stay centred instead of stretching
- **Phone control:** the Assistant opens apps, reads the screen, taps, types and scrolls for you. It asks before anything that sends, pays, deletes or calls, and never types passwords
- **Voice call in other apps:** a call keeps going while you use other apps; its notification shows what OmniTor is doing, with End call
- **Search everything:** one box with filter chips finds chats, messages, settings, tools, AIs, tasks, memory and files
- **Hindi, English and Hinglish** in any mix, typed or spoken. Settings → Assistant replies in: Auto, English, हिंदी or Hinglish
- **Reads almost any file up to 50 MB:** PDF (scanned pages too), Word, Excel, PowerPoint, e-books, web pages, code, video, audio and zip. It also makes PDF, Word, Excel and PowerPoint files
- **Damaged photos, videos and audio are repaired before the AI reads them:** a cut-off photo, a video with a missing index or pieces hidden inside a file become a repaired copy in Download/OmniTor Rescued, with a short recovery report. Your original is never changed
- **Rescued files** (2.0.1, Settings → Rescued files): every file OmniTor checked, with search, filters, the recovery report, Open, Share and Delete; **Check a file** repairs any file on the phone
- **Fill with AI** (2.0.1): when a photo still has missing parts, the image AI you already connected paints them back. No extra key
- **Engine OmniRoute 3.8.56** (since 2.2.5), with the earlier sign-in fixes for ChatGPT/Codex, Claude, Copilot, Gemini Web and Perplexity, and security fixes
- **Made for Android 17** (2.0.2): Allow other devices asks for local network access, safer engine updates, and photo edits use your signed-in image AI first
- **A server that stays on** (2.0.3): OmniTor runs exactly one server. If it ever stops 3 times in a row, Home says so and offers **Repair server** (also in Settings → Network): it closes any leftover server, unpacks the engine again and starts it, keeping your AIs and chats.
- **Sign in or API key, side by side** (2.0.4): every AI's Connect screen has a Sign in side and an API key side. Sign in uses your account or logs in on the AI's own website with your email and password (DeepSeek, ChatGPT, Gemini, Claude, Grok), so no API key is needed for those.
- **Your AIs by name** (2.0.5): every account shows the AI's name first, numbered when you have several of the same AI ("Gemini 1", "Gemini 2"), with the account under it, in Test all my AIs, Your AIs, the merge order, Home, the Dashboard and search.
- **SVG files in chat** (2.0.6): attach or share an .svg (or .svgz) and the AI gets its code, to read or edit, plus a picture of it, to look at.
- **Files wait for your words** (2.0.7): a picked or shared photo or file waits above the message box with a preview; type or say what you want and tap Send. Your message shows only your words.
- **A more finished look** (2.0.8): warm dark mode in every theme, tidier text and buttons, and one rounded message box with Send inside it.
- **Videos with any AI app** (2.0.9, stable): the Assistant can hand your photo and a written prompt to the Gemini, ChatGPT, Sora, Grok or Meta AI app, if it is installed. You make the video there on your own plan.
- **Pictures and videos from text** with the strongest AI you connected, or with two or three AIs at once to keep the best
- **Audio overview:** a two-voice spoken summary of a document, chat or topic, made on the phone with no AI quota
- **Projects** (chats grouped with shared instructions), **Study mode**, **Translator**, your own **personas**, **chat import** from ChatGPT and Claude, a **preview** for web pages the AI writes, and replies that **finish in the background**
- **Battery:** OmniTor no longer keeps the phone awake all the time, and root mode puts every setting back when you stop it
- Any phone with Android 15 or newer, 64-bit (ARM64) only. There is no 32-bit version.

## OmniTor Gateway on your phone
- Runs a full AI server on the phone (engine: OmniRoute): no PC, no cloud, no monthly fee
- One address for every AI app: `http://127.0.0.1:20128/v1` (OpenAI-compatible)
- 530+ providers and their models in one place
- Starts by itself, comes back after a restart, restarts itself if it ever stops
- First start shows a progress bar with the percent done

## Connect any AI, your way
- One-tap connect for Claude, ChatGPT, Gemini, Grok, GitHub Copilot, Cursor, NVIDIA NIM, Chutes,
  OpenRouter, Groq, DeepSeek, Mistral and Cerebras
- Open and uncensored models: Venice, NanoGPT, Together AI, Hugging Face
- Photo and video AIs: Kie (Veo, Kling, Seedance, Hailuo), fal, Replicate, Runway, MiniMax, Leonardo
- **Sign in** with the account you already pay for, or **paste an API key**
- Your password goes only to the AI company, never to this app
- Keys are tested the moment you save them
- **Sign in with your website account, no API key** (free plans work): ChatGPT, Gemini, Claude, Grok, DeepSeek, Microsoft Copilot, Perplexity, Kimi, HuggingChat and Poe. Find it on the AIs tab: pick an AI that shows **Website** under its name
- The site's own Google, Microsoft and Apple sign-in buttons work there; several accounts of each work and join Merge all
- Many AIs have a free plan, marked right in the app
- Quota & plans: see each account, its plan and how much is left

## Merge all AIs
- One model name for all your AIs and accounts; at 99% quota the next one takes over automatically
- **Several accounts of the same AI** (for example 3 Claude and 2 Gemini): each account gets its own place
- Pick your order: pin accounts as 1, 2, 3… (same AI or different AIs, mixed as you like) and the rest run automatically
- **Switch without losing the task:** on a switch the next AI gets a summary of the chat (universal handoff), so the work carries on
- A newly connected account joins the merge by itself; the Assistant and Builder always use the merge
- Or share the load equally across all of them

## OmniTor AI: your own AI on the phone (offline, uncensored): withdrawn for now, coming back
> **Withdrawn for now, coming back.**
> - **What:** OmniTor AI on the phone (offline chat with Mini, Max, Pro, Ultra and the other uncensored models), offline video generation, uncensored offline photo generation, offline AI photo to video, and offline support for the build tools. The quick photo → video made on the phone (no AI) works now.
> - **When:** withdrawn on 5 December 2026, in version 1.16.0.
> - **Why:** it ran on the phone's processor only (there is no graphics-chip engine for it yet), so answers were slow; it was not yet as smart as the online AIs; and offline video took hours per clip. Rather than ship it half-done, the developer pulled it to fix it properly.
> - **When it comes back:** in a later update, once it is fast and reliable. There is no date yet; What's new in the app will say when it is back.
> - **Until then:** the Assistant and Builder use the online AIs you connect. In the app these features are greyed out as Coming soon, and models you downloaded can be deleted in Settings → OmniTor AI to free space.

What it did before it was withdrawn:

- **OmniTor AI Ultra** (35B, 23 GB): our biggest, 35 billion parameters, experimental on 16 and 24 GB phones
- **OmniTor AI Mini** (4B, 2.5 GB), **OmniTor AI Max** (8B, 5 GB), **OmniTor AI Pro** (14B, 9 GB). Uncensored, no refusals
- Works with no internet once downloaded, and has no quota or limits
- Joins Merge all as the last AI: when every online AI is out of quota, OmniTor AI answers
- The app checks your phone's RAM and storage and picks the right one (16 GB → OmniTor AI Pro, 12 GB → OmniTor AI Max)
- Try a bigger one anyway: it warns "Experimental", and if it crashes the app goes back to the recommended model by itself
- Built for this phone's CPU on first install; downloads with progress, Pause, Resume and Cancel
- Learns what you teach it (permanent memory) and looks things up online with web search
- More uncensored choices: Gemma 3 12B and Gemma 3n (Google), Mistral Nemo 12B, DeepSeek R1 14B, Dolphin 3 8B and Llama 3.1 8B (Meta, Built with Llama)
- Credits: Qwen3 (Alibaba, Apache-2.0) · uncensored by huihui-ai · GGUF by mradermacher · engine llama.cpp (MIT)

## Photos and videos
- Quick edits on the phone, no AI quota: compress, trim, resize, convert, GIF, extract audio, mute, speed, rotate, vintage, black & white, brighten, sharpen, reverse
- AI with your own accounts: make pictures, enhance a photo, make it look old, turn it into a cartoon, upscale
- **Photo → video on the phone:** a short video with a slow zoom, made on the phone with no AI quota
- **AI photo → video:** bring a photo to life, make it dance, move or talk, with Grok, Veo, Kling, Seedance, Hailuo, Runway and more
- **Video → photo:** a sharp frame from any video
- Results show in the chat with Open and Share, saved in Pictures/OmniTor and Movies/OmniTor
- ⚠ Heavy-task warning: a blinking triangle and one notification with Continue on mobile, Shift to cloud or Cancel

## Assistant that actually does things
- **Voice typing inside the app:** a live bar shows your words as you speak, with no Google popup; ✓ keeps the text, X cancels. Mic and camera are asked only when first used
- **Voice call:** tap the phone icon and talk. It answers out loud, then listens again; tap while it speaks to cut in. Uses the phone's own speech recognition and text-to-speech
- Always uses Merge all, so a long job keeps running when one account runs out
- Talk in simple words or by voice: English, Hindi or Hinglish, in any mix
- Choose your Assistant's personality: Tor, Nova, Mira, Rex, Zen or Dost
- Live replies with Stop, Copy, Share and Regenerate; every chat saved
- Attach files, photos or videos, several in one message, and ask what to do with them
- Shows live which AI is working, what it searches, reads and finds, and the time so far
- Auto asks your next AI when one stays silent
- New chat and Incognito (not saved) are buttons at the top of Chats
- Google Antigravity CLI can be picked for a chat, with your own Google account
- PDFs by asking: join, split, keep or remove pages, turn, compress, lock and unlock with your password, watermark, page numbers, pages to pictures, pictures to PDF; always a new file
- Opens a file in Docalto for signing, forms, scanned pages and editing by hand
- Shows tables in answers as real tables
- Says in plain words why something failed, with the button that helps and the full error one tap away
- Shows signed-in command-line AIs (Antigravity, Claude Code, Codex, Gemini, Cursor, Grok) with your other AIs
- Starts the server, merges and tests your AIs, changes settings for you
- Signs into websites with your saved logins and pauses for you on CAPTCHA, codes or number prompts
- Downloads files and grabs videos/reels from Instagram, YouTube, TikTok
- Reads your GitHub repos and installs any repo as a plugin
- Runs real coding jobs with the official AI coding tools
- **MCP connectors:** plug in tools and services, like the big AI apps
- Permanent memory: tell it once, it remembers forever. It also remembers lasting facts about you on its own
- Web search for anything, free. Changing facts (news, prices, versions) are checked on the web before it answers
- Keeps a checklist for multi-step jobs
- Search in the chats list
- **Full control** (optional): runs commands without asking, as root in Root mode. Wiping, flashing, module installs and recovery reboots always ask

## Research and compare
- **Deep research:** a report with sources, built from many web pages
- Answers that use the web cite sources [1] [2] with a Sources list
- **Compare all my AIs:** the same question goes to each connected AI, answers side by side
- **Two AIs talk:** a debate, review or brainstorm between two of your AIs, each named in the chat (for example AI 1 (Gemini) and AI 2 (ChatGPT))

## Scheduled tasks, phone actions and widget
- **Scheduled tasks:** for example "every day at 08:00 give me the news". They run in the background and arrive as a notification and a new chat
- **Phone assistant:** long-press the power button to talk to OmniTor (Settings → Phone assistant); quick-settings tile; app-icon shortcuts; Share to OmniTor; Ask OmniTor on selected text
- **Phone actions:** alarms and timers (OmniTor rings itself without a clock app), flashlight, music play/pause/next, battery and storage, calendar events, SMS, email and calls by contact name, maps and navigation, apps, Wi-Fi, Bluetooth and volume panels. Calls, SMS and email open for you to confirm
- **Reads your calendar and town** for "what's on today" and "weather here", asking for the permission the first time
- **Home-screen widgets:** Ask, Talk, Photo, Video and File, plus a 1×1 Talk button

## Build apps on your phone

- **One typed line, a real app.** OmniTor writes it, builds it, reads the errors and fixes them until the APK is ready. Tested with "make a driving game for a child": 12 minutes, no PC, an APK that installs, opens and plays
- One-tap toolchains: Android, iOS, Windows, Linux, macOS and Media
- Builds a signed Android APK right on the phone
- **Built apps:** every app you built in one list, with Install, Share and Delete. The files are in Download, in the folder OmniTor
- **Web pages too:** say "website", "html", "css" or "javascript", and the Assistant writes the page, tries it out and fixes what it finds
- **Coding languages** catalog, all newest versions, to run and build on the phone: Python (with uv), Kotlin and Java, C/C++ (clang, cmake), Bun, Deno, PHP, Ruby and Lua
- Go, Zig, Rust and .NET install their newest releases (tested: Go 1.27, Zig 0.17, Rust 1.100, .NET 11, Kotlin 2.5, Java 25)
- Windows .exe files are built with Go, Rust, Zig and MinGW; macOS programs with Zig and .NET
- Video, audio and image editing tools (FFmpeg + ImageMagick)
- Smart downloads: shared tools are downloaded once; free-space check before installing
- Tools stay updated automatically from their makers

## Dashboard
- **Today's numbers** on Home opens the Dashboard: today's answers by the hour, your AIs in merge order with % used, and Connect
- Details: today's requests, success %, tokens and cost
- Every account's live quota: 5-hour and weekly, % left and reset time
- The latest requests
- The complete OmniRoute dashboard (530+ providers) one tap away: providers, keys, usage, quota, limits, combos

## Power user
- Root mode (Magisk / KernelSU, optional): the server is never killed, full-speed builds, silent installs
- Performance mode: all CPU cores at full speed
- Use your phone's AI from your laptop on the same Wi-Fi
- Power-merge: offload heavy builds to a PC or cloud machine

## Made for everyone
- 5 themes (Android Dynamic, Docalto Fresh, Arctic Frost, Warm Coral, Midnight OLED) in light, dark or system
- Works on phones and tablets, in portrait and landscape
- Full Hindi mode
- Simple words everywhere, for any age

## Safe by design
- **Safe accounts:** paced requests, waits when an AI says slow down, pauses an account that shows ban signs, skips providers that forbid it, stops at 99% quota
- Your messages and the files you attach go to the AIs you connect. The Android app has no analytics or ads
- Always up to date: new versions download with Pause, Resume and Cancel, then install in one tap
- The engine updates itself too: once a day, never in the middle of a chat (or right away with Settings → Check for updates) and brings the new parts a release needs, and it goes back by itself if the new one does not start

## How OmniTor compares

OmniTor is the first all-in-one AI app of its kind: a full AI gateway, your own AI accounts and an Assistant that does the work, together on one Android phone. As far as we know, no other app puts all of this in one place.

| | **OmniTor** | On-device chat apps<br><sub>e.g. PocketPal, AI Edge Gallery</sub> | AI company apps<br><sub>e.g. ChatGPT, Gemini</sub> | Gateways on a PC/server<br><sub>e.g. OmniRoute, LiteLLM</sub> |
|---|:-:|:-:|:-:|:-:|
| Runs on the phone, no PC | Yes | Yes | Yes (cloud) | No |
| Uses the AI accounts you already have | Yes | No | one company | Yes |
| Sign in with your website account, no API key (free plans work) | Yes | No | one company | partly |
| 530+ AI providers in one place | Yes | No | No | Yes |
| Merge all AIs, next one at 99% quota | Yes | No | No | Yes |
| Several accounts of the same AI, each in your order | Yes | No | No | Yes |
| Switch AI mid-task with a chat handoff | Yes | No | No | Yes |
| One OpenAI-compatible address for every app | Yes | No | No | Yes |
| Usage dashboard with each account's live quota | Yes | No | partly | Yes |
| Voice call: talk and hear the answer | Yes | No | Yes | No |
| Deep research with sources | Yes | No | Yes | No |
| Compare your AIs side by side | Yes | No | No | partly |
| Two of your AIs talk to each other (debate, review) | Yes | No | No | No |
| Scheduled tasks | Yes | No | Yes | No |
| Home-screen widget | Yes | No | Yes | No |
| Be the phone's assistant (long-press power) | Yes | No | Yes | No |
| Uncensored model on the phone, works offline | coming soon | Yes | No | No |
| Phone model as the last fallback in the merge | coming soon | No | No | No |
| Assistant that acts: logins, downloads, repos, MCP | Yes | No | partly | No |
| Photo and video editing on the phone | Yes | No | No | No |
| Photo → video on the phone, no AI quota | Yes | No | No | No |
| AI photo → video with your own accounts | Yes | No | own models only | API only |
| Gateway engine updates itself, goes back if a new one fails | Yes | No | No | you update it |
| Builds apps on the phone (Android, Python, Go, Rust and more) | Yes | No | No | No |
| Account safety (paced requests, ban-sign pause) | Yes | No | No | Yes |
| Free | Yes | Yes | free tier / paid | Yes (self-hosted) |

<sub>Based on what these apps publicly offer as of December 2026. Names are examples of each kind of app.</sub>

**Requirements:** Android 15 or newer, 64-bit (ARM64) only; there is no 32-bit version. Any such phone works; the build tools need a few GB free. (12 GB RAM, a Snapdragon 8 Gen 3 or newer and 512 GB storage were recommended for the offline OmniTor AI, which is withdrawn for now; that advice applies again when it comes back.) Tested on: 2.2.2 on OP12; earlier versions also on OP15.

**Download:** [omnitor.tordroid.com](https://omnitor.tordroid.com/) · **Made by** [Tordroid](https://github.com/1tordroid)
