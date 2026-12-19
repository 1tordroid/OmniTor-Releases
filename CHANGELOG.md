# OmniTor changelog

## v2.2.0 · 2026-12-20 · Stable
### New
- **Termux built into OmniTor.** OmniTor sets up Termux's tools inside the app by itself (about 35 MB): no Termux app to install, nothing to copy or allow. It keeps itself up to date in the background.
- **Builds, coding AIs and media edits run where they fit best.** Node.js, Python, Kotlin and Java, FFmpeg and ImageMagick, the Android SDK, and the Claude Code, Codex and Gemini CLIs run in the built-in Termux; MinGW, Rust targets and .NET run in the built-in Linux. Each tool row shows which one it uses.
- **Ubuntu 26.04.** The built-in Linux moves to Ubuntu 26.04 with your next tool install. Your projects and logins stay.
- **Everything for building on one screen.** The Build tab now holds the build box, every tool with Install and Update, live progress with Pause and Cancel, and making pictures, videos and documents.
- **See what changed.** The update screen lists what is new in the version you are about to install.
- **Export or delete your data.** Settings has Export my chats and Delete all my data. The privacy notice now has a contact address.
### Improved
- Installs keep running when you leave the app, show a notification with progress, and continue after a restart.
- An install that is waiting says so after two minutes instead of sitting at 0%.
- Files you add to a chat are read more reliably.
- Grey placeholder rows while your AIs and models load.
- Buttons and options wrap instead of being cut off.
### Fixed
- Build tool installs that could stop at 0% or when you switched apps.
- Many fixes across tool installs, updates and scheduled tasks.
- Security and stability improvements.

## v2.1.1 · 2026-12-19 · Stable
- **Fixed: Build tools would not install.** In 2.1.0, tapping Install started the download, then every tool went back to "Install". The Linux system is back on Ubuntu 24.04, where installs work; phones that got 2.1.0 are set up again automatically on the next install. Your projects stay.
- **New: Termux support.** If you install Termux (F-Droid or GitHub) and allow OmniTor to run commands in it, builds and coding tools run there with its faster native tools. Build tools shows what is missing and the one-time setup line.
- When an account is switched off without an error message, it now says so in plain words.
- Clearer persona buttons for screen readers, and a visible Remove button for your own personas.
- Security and stability improvements.

## v2.1.0 · 2026-12-19 · Stable
- **A new look.** A fresh light design in coral, with a clean dark mode. Four tabs (Home, Chats, Build, AIs), one "Ask, or find anything" bar with voice and call buttons, rounded buttons and cards, and frosted glass behind the bottom bars. Settings is one tap away on every tab.
- **Your AIs at a glance.** Each account shows its order number, whether it works and when it was last checked, its usage ("This session", "Weekly limit"), the model it uses, and which account is answering now. When an account fails, the exact error code and message show with a Sign in again button.
- **Pick the model.** Choose Auto or a specific model in chat, and the model each account uses. OmniTor remembers your choice.
- **More AIs.** Microsoft Copilot, Kimi, Amazon Q, Kiro, Qoder, Cline, Kilo Code, GitLab Duo, Meta Muse, RenderHour, Perplexity and Poe, each with sign-in and/or API key.
- **AIs talk.** Pick 2 to 4 AIs or models for a debate or brainstorm in its own new chat.
- **Build tab.** Write what you want, pick Android app, website, Windows, Linux or a command-line tool, and a new build chat starts. When a coding tool such as Claude Code or Codex is installed, it does the build. Installs can be paused, resumed or cancelled, and the Linux system is now Ubuntu 26.04.
- **Better results.** OmniTor now prefers the strongest model of each AI, gives builds more steps, sends each request only the tools it needs, and uses your image AI for creative photo edits. New quick photo filters work offline once Media tools are installed.
- **Honest video.** A photo goes to the Gemini, Grok, Sora, Meta AI or ChatGPT app to become a video, or OmniTor says plainly that no compatible AI is connected. No fake zoom videos.
- **Smaller app.** About 144 MB instead of 174 MB. 64-bit (ARM64) phones with Android 15 or newer.
- Hindi for all new text, more natural voices, privacy and terms inside the app, and many fixes.
- Security and stability improvements.

## v2.0.9 · 2026-12-11 · Stable
- **Videos with any AI app you have.** Ask for a video ("make my friend dance") and the Assistant can send your photo and a ready-written prompt straight to Gemini, ChatGPT, Sora, Grok or Meta AI, whichever is on your phone. You tap Create there, and it uses your own plan in that app. The prompt is also copied, in case an app leaves its box empty.
- Tested on OP12 (Android 17): asked in chat for a dancing video of a photo; ChatGPT opened with the photo and a ready prompt.

## v2.0.8 · 2026-12-10
- **A more finished look.** Dark mode is now a warm charcoal instead of a cold grey-black, in every theme. Text and button labels are tidier, and the chosen option in Settings choices stands out clearly.
- **A nicer chat box.** The message box is one rounded card with + on the left and a smaller Send / Speak button inside it. AI replies have more space between lines, so they are easier to read.
- **Videos from your photos.** ChatGPT and Gemini sign-ins can only chat and make pictures outside their own apps. To turn a photo into a moving video (dancing, walking, talking), sign in with Grok: Dashboard → Connect → Grok. OmniTor now says this clearly when no video AI is connected, instead of only making a simple zoom.
- Tested on OP12 (Android 17): installs over 2.0.7 with the server on; the warm dark look, the one-card message box and a chat reply all work. Video with a Grok sign-in has not been tested yet.

## v2.0.7 · 2026-12-10
- **A picked photo or file waits for you.** Before, choosing a photo or file sent it at once with a ready-made question. Now it waits above the message box with a small preview: type or say what you want, then tap Send. Tap X to take it away. Sharing a file to OmniTor from another app works the same way. (In a voice call, a photo you take is still asked about right away.)
- **Cleaner messages.** Your message shows only what you wrote, with the photo above it; the file's folder and details are no longer printed in the chat.
- Tested on OP12 (Android 17): installs over 2.0.6 with the server on; a picked photo waited above the message box with Remove and Send, nothing was sent until Send, the message showed only the typed words under the photo, and the AI answered about the photo correctly.

## v2.0.6 · 2026-12-09
- **SVG files work in chat.** Before, an attached .svg was sent to the AI as if it were a photo, and ChatGPT, Gemini and most other AIs cannot read SVG as a picture, so they refused it or misread it. Now OmniTor sends the SVG's code (so the AI can read, explain or edit the drawing) plus a PNG picture of it (so the AI can see what it looks like). Compressed .svgz files work too.
- SVG files no longer go through the damaged-photo repair check, which is made for photos, not drawings.
- Clearer wording in a few places.
- Tested on OP12 (Android 17): installs over 2.0.5 with the server on; an attached .svg (a red circle and a blue square) shows as a picture in the chat, the AI described it correctly, and it quoted the exact colours from the SVG's code.

## v2.0.5 · 2026-12-09
- **Your AIs are listed by name.** Before, an account showed only the email it signed in with, so two Gemini accounts and a ChatGPT account all looked like "you@gmail.com". Now each one shows the AI's name first, numbered when you have several accounts of the same AI ("Gemini 1", "Gemini 2", "ChatGPT"), with the account under it.
- The same names are used everywhere: **Test all my AIs** and **Which AIs are connected?** in chat, Your AIs, the merge order, Home ("Gemini 1 answers now"), the Dashboard details and search.
- Website sign-ins (for example DeepSeek or Gemini logged in on their own site) now show their AI's name too, instead of an internal id.
- Tested on OP12 (Android 17): installs over 2.0.4 with the server on; "Test all my AIs" answers "Gemini · (your account): working" and "ChatGPT · (your account): working"; Your AIs and the merge order show ChatGPT and Gemini by name, with the account under each.

## v2.0.4 · 2026-12-09
- **Connect screen: Sign in and API key side by side.** Every AI's Connect screen now has two sides: **Sign in** and **API key**. Sign in uses your account, or logs in on the AI's own website with your email and password. Before, DeepSeek's Connect screen showed only the API key, and its website login was hidden lower on the Dashboard.
- DeepSeek now opens on **Sign in** (log in on chat.deepseek.com with your email and password; no API key needed). ChatGPT, Gemini, Claude and Grok keep their account sign-in and also offer **Or log in on the website (email and password)**.
- AIs that only work with an API key (for example NVIDIA, Groq, Cerebras, OpenRouter, Chutes, Mistral) show the API key side only: their services have no account login that the engine can use.
- Tested on OP12 (Android 17): installs over 2.0.3 with the server on; DeepSeek's Connect screen shows Sign in and API key side by side; Sign in opens DeepSeek's own login page (email or phone and password, Google, Apple) inside OmniTor; the API key side still works.

## v2.0.3 · 2026-12-08
- **Fixed: "Server stopped unexpectedly" again and again.** On some phones, mostly when OmniTor has no root access, OmniTor could start its server twice. The first one kept running, the second could not get the port and stopped, and OmniTor kept restarting it, so Home said "Server stopped unexpectedly", the Dashboard waited for the server and no AI showed as connected. Now OmniTor runs exactly one server, closes any leftover one before it starts, and a server stop always really ends it.
- **New: a fail-safe for the server.** If the server stops 3 times in a row, OmniTor stops trying, says so on Home and in its notification, and offers **Repair server**. If another app on the phone is using OmniTor's server port, OmniTor says that too, instead of moving your data aside.
- **New: Repair server** (Home, the server pill's menu and Settings → Network). It closes any leftover server, unpacks the engine again from the app and starts it. Your AIs, sign-ins and chats stay. It fixes a stuck server in the app, without waiting for an update.
- Tested on OP12 (Android 17): installs over 2.0.2; four start requests at once during setup give exactly one server that stays up; after the app is killed the server comes back alone; Repair server and Restart server each end with one running server.

## v2.0.2 · 2026-12-08
- **Fully stable release.** 2.0.2 is the stable OmniTor 2.0: everything from 2.0.0 and 2.0.1 plus the fixes below.
- **Made for Android 17.** OmniTor now targets Android 17 (API 37) and follows its new rules.
- **Allow other devices** (Settings → Network) now asks Android for local network access ("Nearby devices"). Android 17 blocks Wi-Fi devices from an app's server without it. If you say no, the switch stays off and tells you where to allow it.
- **Safer engine updates.** A broken engine download is thrown away and nothing changes.
- **Fixed: Fill with AI used the free image pool** even with ChatGPT or Gemini signed in, and failed there. Photo edits (Fill with AI, enhance, old style, cartoon) now go to your signed-in image AI first; the free pools are only the last try.
- **Fixed: the Fill with AI button** did not show on a damaged photo that still had missing parts.
- **Fixed: a cut-off photo's note** now says how much of the picture is missing (for example "the bottom 43%"). Before, it counted only the thin grey band and not the rest of the lost rows below it, so it said "1%" or "9%". Fill with AI now also repaints those rows.
- Tested on OP12 (Android 17): installs over 2.0.1, the engine starts, the Fill with AI button shows, and Fill with AI now asks your signed-in ChatGPT first and Gemini next. On that day ChatGPT's sign-in had no image access and Google had no free capacity, so no filled photo came back yet.

## v2.0.1 · 2026-12-08
- **Rescued files (Settings → Rescued files).** Every damaged photo, video and audio file OmniTor checked, newest first, with search, filters (photos, videos, audio; repaired, no damage, not saved), the full recovery report, and Open, Share and Delete. **Check a file** picks any file on the phone and repairs it. Repaired copies go to Download/OmniTor Rescued; your original is never changed.
- **Damaged files repaired two ways.** The app's own code repairs what it can (cut-off photos, a video with a missing index, pieces hidden inside a file, damaged bits). When a photo still has missing parts, OmniTor finds them and the image AI you already connected paints them back (**Fill with AI**). No extra key is needed. The result is saved as "(filled)" next to the rescued files.
- **The Assistant does it for you:** "check this file for damage" and "fill the missing parts" work in chat, and a damage note offers the fill by itself.
- **Engine: OmniRoute 3.8.55.** Sign-in fixes for ChatGPT/Codex, Claude, GitHub Copilot, Gemini Web (Cookie-Editor JSON works) and Perplexity, sign-in accounts now sync their models, and security fixes in the built-in web server (Next.js 16.4.6).
- Messages that sent you to Home to connect an AI now point to **Dashboard → Connect**.
- Fixed: a damage note could show "%%" and say "the bottom 0%" for a slightly cut-off photo.
- Tested on OP12 (Android 17): the new engine starts in about 20 seconds; Rescued files repaired a cut-off photo and a video with a missing index; Two AIs talk, Search everything and Connect work.
- Built with the newest tools: Android SDK 37.2, Kotlin 2.5, Android Gradle Plugin 9.5.3, Compose (December 2026), and newer Lifecycle, Custom Tabs sign-in and archive libraries.

## v2.0.0 · 2026-12-08
- **A new look for the whole app.** Calm, clean screens in Indigo by default (Blue, Gold, Coral and Teal in Settings → Look), light and dark. Home shows how much of your AI limit is used and who takes over next. The Dashboard shows today's answers by the hour and your AIs in merge order. Build, Chat and Settings follow the same design, with the Withdrawn card in Settings.
- **Tablets and landscape:** the tabs move to a side rail and the screens stay centred instead of stretching.
- **Voice call bubble** over other apps, showing what OmniTor is doing.
- **Phone control:** the Assistant opens apps, reads the screen, taps, types and scrolls. It asks before anything that sends, pays, deletes or calls, and never types passwords.
- **Search everything** with filter chips: chats, messages, settings, tools, AIs, tasks, memory and files.
- **Hindi, English and Hinglish** in any mix, typed or spoken.
- **Reads almost any file up to 50 MB** (PDF, Office, e-books, web pages, code, video, audio, zip, and what survives in a damaged file) and **makes PDF, Word, Excel and PowerPoint files**.
- **Damaged photos, videos and audio are repaired before the AI reads them.** OmniTor checks each attached file; a cut-off photo, a video with a missing index or pieces hidden inside a file become a repaired copy in Download/OmniTor Rescued, with a short recovery report. Your original is never changed. The video repairs that rebuild containers use Build's media tools when they are installed.
- **Pictures and videos from text** with the strongest connected AI, or with two or three AIs at once to keep the best.
- **Audio overview:** a two-voice spoken summary made on the phone, no AI quota.
- **Projects, Study mode, Translator, personas, chat import (ChatGPT, Claude), HTML preview, replies that finish in the background.**
- **Battery and root:** no more keeping the phone awake all the time; root changes are put back on stop.
- **Easier requirements:** any phone with Android 15 or newer. OmniTor AI Ultra (35B) is listed with the withdrawn offline models.
- **Cleaner screens:** thin outlined icons, plain row icons, pill-shaped choices (light/dark, reply language, power mode), softer buttons, Build tools as one list, and no strip behind the chat header. The Withdrawn card in Settings now lists every offline feature that is coming back, and every offline model with its size and the memory it needs.

Tested on OP12: all five tabs in portrait and landscape, the new design in light and dark, Audio overview, and pictures from text with several AIs. Not tested on a phone yet: voice call and the floating bubble, phone control, Hindi speech, text to video, a damaged file, and a real tablet.

## v1.17.6 · 2026-12-07
- **Photo → video on the phone, no AI quota.** Ask the Assistant to "turn this photo into a video" and it makes a short video with a slow zoom, right on the phone. If you have a video AI connected, it can still use that for real motion (dance, talk, move).
- **On-phone photo and video edits work again.** Black and white, vintage, compress, trim, GIF and the rest stopped with "exit 2" on phones where one setup file was missing. Fixed, and the same fix applies to commands the Assistant runs in the Linux environment.
- **No more fake "Done".** If an AI answers "Done." to an edit without doing anything, the Assistant sends it back to do the edit for real.
- A free video AI that only takes text is no longer picked for animating a photo.

## v1.17.5 · 2026-12-06
- **The OmniRoute engine now updates itself.** Once a day, while the server runs and no chat is in progress, OmniTor checks for a newer engine and swaps it in. The server pauses for about 10 seconds. If the new engine won't start, OmniTor puts the old one back. An engine that needs new parts still waits for the next OmniTor update. You only see a message when something changed.
- **Fixed: updating the engine closed the app.** Stopping the server for the swap crashed OmniTor and left the server off. This also affected the update button in Settings.

Tested on OP12: an older engine was updated to 3.8.54 by itself, and the server came back. The Maestro tests pass.

## v1.17.4 · 2026-12-06
- **Fixed: Home said "0 working" while your AIs were working.** The count now matches the green dots in the list.
- **Two AIs talk shows real names:** the turns now say "AI 1 (Gemini)" and "AI 2 (ChatGPT)" instead of long model codes.
- **Fixed: in landscape a dark strip of the Chats list showed at the left edge.** It now stays hidden until you open it.
- **Automatic tests:** every build is now checked by a set of Maestro tests: all tabs, a chat reply with time and buttons, the Chats search, typing while turning the phone, two AIs talking, and a voice call. All pass.

Tested on OP12.

## v1.17.3 · 2026-12-05
- **Fixed: the Chats list looked crooked.** The title, buttons, search box and chats now line up on one edge, the search box has a search icon and a clear button, and it no longer touches the first chat.

Tested on OP12.

## v1.17.2 · 2026-12-05
- **Fixed: voice typing and voice call kept beeping, stopping and starting.** Every pause ended listening, and it restarted at once. Each restart played the speech engine's beep (it sounds like a notification) and switched the mic off and on. Voice now listens as one long session, and notification sounds stay quiet only while OmniTor is listening. They come back as soon as you stop.
- **Fixed: voice call sent half sentences.** It now waits for a real pause (about 2 seconds of quiet) before it sends what you said, so short breaks while you think don't cut you off.
- **Hindi and English together:** voice typing and voice call now understand both in one sentence.

Tested on OP12.

## v1.17.1 · 2026-12-05
- **Fixed: signed-in AIs failed or answered very slowly.** OmniTor picked the first model in each AI's list, even one your plan doesn't include (ChatGPT sign-in can't use every model) or one that is switched off. Every request then failed and the account was locked for up to an hour. OmniTor now checks each signed-in AI with a tiny message, keeps the first model that answers and remembers it, and clears those wrong locks by itself.
- **Fixed:** the chat said "Sign-in isn't available for this AI" when the real problem was the model. Errors now say what actually went wrong.
- **Time under every message:** each question and answer shows when it was sent ("9:41 PM", or the date for older days).
- **Formatted answers:** the Assistant's replies now show **bold**, *italic*, headings, bullet lists, `code` and code blocks, and tappable links, instead of the raw ** and # marks.
- **Fixed:** bold text and titles drew as normal text in the whole app. They now show in their real weight.
- **Cancel alarms by voice or text:** "cancel my alarm", "delete the timer" or "अलार्म हटा दो" cancels the alarms and timers OmniTor set, and stops one that is ringing. On phones with a clock app, the clock app opens to turn off its own alarms.
- **Fixed:** the OmniTor download button on tordroid.com pointed at an old version.

Tested on OP12.

## v1.17.0 · 2026-12-05
- **Sign in with your normal website account, no API key.** Free plans work. Works for ChatGPT, Gemini, Claude, Grok, DeepSeek, Microsoft Copilot, Perplexity, Kimi, HuggingChat and Poe: on Home, under **Or sign in with your website account**. The site's own Google, Microsoft and Apple sign-in buttons work there. Your password goes only to that site, never to OmniTor. Several accounts of each work and join Merge all.
- **Voice call:** tap the phone icon in the Assistant and talk. It answers out loud, then listens again. Tap while it speaks to cut in. It uses the phone's own speech recognition and text-to-speech.
- **New Dashboard tab:** today's requests, success %, tokens and cost; every account's live quota (5-hour and weekly, % left, reset time); and the latest requests. The full web dashboard (390+ providers) is one tap away.
- **Deep research:** a report with sources, built from many web pages. Answers that use the web now cite sources [1] [2] with a Sources list.
- **Compare all my AIs:** the same question goes to each connected AI and the answers show side by side. **Two AIs talk:** a debate, review or brainstorm between two of your AIs.
- **Scheduled tasks:** for example "every day at 08:00 give me the news". They run in the background and arrive as a notification and a new chat.
- **Your phone's assistant:** Settings → Phone assistant makes OmniTor the assistant for a long press on the power button. There is also a quick-settings tile, app-icon shortcuts (Talk, Ask, Photo, Incognito), **Share to OmniTor** from any app, and **Ask OmniTor** in the text-selection menu.
- **Phone actions:** alarms and timers (OmniTor rings by itself on phones without a clock app), flashlight, music play/pause/next, battery and storage, calendar events, SMS, email and calls to a contact by name ("call Mom"), maps and navigation, apps, and the Wi-Fi, Bluetooth and volume panels. Alarm, timer, flashlight and battery run instantly on the phone, with no AI needed. Calls, SMS and email open in the phone's own app for you to confirm, so nothing is sent by itself.
- **The Assistant reads your calendar** ("what's on today?") and **your town** ("weather here"). It asks for Contacts, Calendar or Location only the first time it needs them.
- **Home-screen widgets:** Ask, Talk, Photo, Video and File, plus a 1×1 Talk button.
- **Smarter Assistant:** it remembers lasting facts about you on its own, checks changing facts (news, prices, versions) with a web search before answering, and keeps a checklist for multi-step jobs.
- **Video to photo:** a sharp frame from any video. **Search** in the chats list.
- **New Build catalog: Coding languages**, all newest versions, to run and build on the phone: Python (with uv), Kotlin and Java, C/C++ (clang, cmake), Bun, Deno, PHP, Ruby and Lua. Go, Zig, Rust and .NET install their newest releases (tested: Go 1.27, Zig 0.17, Rust 1.100, .NET 11, Kotlin 2.5, Java 25). Windows .exe files are built with Go, Rust, Zig and MinGW; macOS programs with Zig and .NET.
- **The engine updates itself:** Settings → Check for updates also updates the engine (OmniRoute, MIT) when the new release needs no new parts, and goes back by itself if the new one does not start.
- **Fixed:** in-app web pages (sign-in pages) were blank on some sites. They now show fully.
- **Fixed:** the Assistant chat spacing, a gap above the keyboard, and errors that showed nothing. Every error now shows in the chat, and a dropped answer is retried once.
- **Withdrawn for now: OmniTor AI on the phone (offline chat), offline video generation, uncensored offline photo generation, photo to video generation, and offline support for the build tools.** The developer has withdrawn support for these offline features. They will come back soon, after several bug fixes. Until then all of these need an online connection: the Assistant and Builder use the online AIs you connect. They are greyed out as Coming soon, and models you already downloaded can be deleted from Settings to free space.

Tested on OP12.

## v1.16.0 · 2026-12-05
- **Several accounts of the same AI** (for example 3 Claude and 2 Gemini) each get their own place in Merge all. Pin accounts in any order on Home.
- **Switch at 99% without losing the task:** the next account or AI in your order takes over mid-task and gets a summary of the chat, so the work carries on.
- The Assistant and Builder always go through Merge all; a newly connected account joins the merge by itself.
- **In-app voice typing** with a live bar, no Google popup. Microphone and camera are asked only when first used.
- **Withdrawn for now: OmniTor AI on the phone (offline chat), offline video generation, uncensored offline photo generation, photo to video generation, and offline support for the build tools.** The developer has withdrawn support for these offline features. They will come back soon, after several bug fixes. Until then all of these need an online connection: the Assistant and Builder use the online AIs you connect. They are greyed out as Coming soon, and models you already downloaded can be deleted from Settings to free space.

Tested on OP12.

## v1.15.1 · 2026-12-05
**OmniTor AI: our own home-made AI on the phone. The most powerful AI LLM made for mobile yet.**
- **OmniTor AI is much faster.** The engine now ships inside the app, built with the phone's AI math instructions (before, it was built on the phone without them). OmniTor AI Max answers at about 10 words a second and reads your message at about 29 words a second. No more 10-minute engine build.
- **The Assistant works offline out of the box.** With no online AI connected, it answers with OmniTor AI on the phone.
- **No more "thinking" text.** The phone models answer directly instead of showing their `<think>` notes first.
- **The right model for your phone.** 12 and 16 GB phones get OmniTor AI Max (8B). Pro (14B) and Ultra (35B) need 24 GB RAM and are marked "Not recommended" on smaller phones. If a big model can't answer in time, OmniTor goes back to the recommended one and tells you; pick it again to keep it anyway. Root mode keeps the model in RAM.
- Model texts now read "Uncensored. OmniTor custom build based on …".
- **Fixed:** build tools failing with "dpkg lock" when two installs ran at once (they now wait for each other); an engine build failure is shown instead of hidden.
- **Fixed:** the chat jumped while a reply came in and left an empty gap above the keyboard.
- **New:** Copy button on your own messages; chat text can be selected.
- **Fixed:** error messages that never went away. They now close after about 10 seconds, with X, or by a swipe.
- **New:** Settings → Other products: Docalto, Droid Stream, Dialer, Clean Your TV, all apps on GitHub.

Tested on OP12 and OP15.

## v1.15.0 · 2026-12-05
**OmniTor AI: our own home-made AI on the phone. The most powerful AI LLM made for mobile yet.**
- **Fixed: updates never showed.** The update check asked GitHub's API, which allows only 60 checks an hour per internet connection; once used up, the app quietly said "no update". It now reads the normal release page. New **Settings → Updates** with **Check for updates** and **What's new**.
- **Fixed: build tools failed on some stock phones.** Their kernel answers one folder request differently, so no package could unpack (exit 100), with or without root. OmniTor now ships its own small fix library for Ubuntu, so installs work on every phone, rooted or not.
- **Fixed: tools installed in root mode broke normal mode** (wrong file owner and label). They are handed back to the app after every root job.
- **Every build tool is now the newest version:** newest Node.js LTS, newest JDK, Gradle, Android SDK platform and build-tools, Go, Zig, .NET and FFmpeg. Update all tools now keeps them newest. Claude Code, Gemini CLI and Node → exe work again (they needed a newer Node), and Cursor is found.
- A failed install now says why (the real error), not only an exit number.
- **Fixed: Home showed a deleted model's name.** The phone AI connection now takes the name of the model that is really loaded, and a switched or deleted model is stopped.
- **Fixed: the recommended model showed an "Experimental" warning** (RAM was counted in the wrong unit on 16 GB phones).
- Install progress with % now shows in Settings too, not only on the Build tab.

Tested on OP12 and OP15.
- Model downloads ask a plain "Big download" question instead of a warning.

## v1.14.0 · 2026-12-05
**The first all-in-one AI app for Android.**
- **New: OmniTor AI, your own AI on the phone.** OmniTor AI Mini, Max and Pro run offline and uncensored, with no quota, and answer when every online AI is out of quota. The app picks the right one for your phone and builds the engine for its CPU.
- **Fixed: build tools failed with exit 100.** Ubuntu inside the app now has working internet (DNS), installs repair themselves after an interruption, and a failed step is reported instead of being marked installed.
- **New: install several tool sets.** Tap more than one; they wait in a queue. Shared parts install once, and each card shows how much is already installed.
- **Update all tools now** checks first and only downloads tools that really have a new version ("Already up to date").
- **New: more uncensored models to choose from:** Gemma 3 12B and Gemma 3n (Google), Mistral Nemo 12B, DeepSeek R1 14B, Dolphin 3 and Llama 3.1 8B (Meta). Each one shows whether it is in use, installed or not installed, and installed ones can be deleted to free space.
- Buttons in Settings stay in Settings and show their progress there.
- "Allow file access" now shows Allowed ✓ once granted.
- **New: Photos and videos.** Quick edits on the phone (compress, trim, vintage, GIF and more), and AI with your own accounts: enhance, make it old, cartoon, upscale, and photo → video (animate, dance, talk).
- **New: Heavy-task warning** with a blinking ⚠ and Continue on mobile, Shift to cloud or Cancel.
- **New: Downloads with Pause, Resume and Cancel** for OmniTor AI models and app updates; they continue where they stopped.
- **New: Full control** (optional): the Assistant runs commands without asking; wiping, flashing and module installs still ask.
- New: free web search in the Assistant.
- New AIs: Venice, NanoGPT, Together AI, Hugging Face, Kie, fal, Replicate, Runway, MiniMax, Leonardo.
- First start shows a progress bar.
- The gateway is now called OmniTor Gateway (engine: OmniRoute).

## v1.13.0 · 2026-12-04
- **New: Safe accounts** (Settings → Account safety, on by default). OmniTor paces requests to each AI, waits when an AI says "slow down", cools down an AI that keeps failing, pauses an account that shows ban signs, skips providers that don't allow this kind of use, and switches to the next AI at 99% quota so no limit is ever hit.
- Website: [omnitor.tordroid.com](https://omnitor.tordroid.com/)

## v1.12.9 · 2026-12-04
**Everything from 1.12.7 is back, plus a lot more.** Uninstall 1.12.7 / 1.12.8 once before installing; updates install over the top from now on.

- **Sign in to your AIs:** Claude, ChatGPT, Gemini, Grok and GitHub Copilot sign in through a secure browser tab and come back by themselves. API keys for 13 AIs, tested before saving.
- **Merge all AIs, your order:** pin favourites as 1, 2, 3; the rest run automatically. The next AI takes over at 99% quota.
- **Assistant is back with all its tools:** saved logins with CAPTCHA/code pauses, downloads and video grab, GitHub repos and plugins, coding CLIs, permanent memory.
- **New: MCP connectors** for the Assistant.
- **New: Assistant personalities** (Tor, Nova, Mira, Rex, Zen) and saved chats.
- Live replies with Stop, Copy, Share and Regenerate.
- Dashboard opens by itself and starts the server if needed.
- Build tab, Settings (root, performance, network, power-merge, plugins, logins, memory) fully restored.
- Full Hindi mode.
- Clear messages instead of technical errors.
- Automatic updates, and protection against modified copies.
- Server starts by itself when you open the app.

## v1.12.8 · 2026-12-04
- Live streaming replies, Stop, Copy, Share, Regenerate
- Free-space check before installing build tools
- Helpful error messages with Retry
- Dashboard opens in a themed in-app tab

## v1.12.7
- Dashboard moved to a fast in-app browser tab
- 6 build catalogs including Media editing, shared downloads, Cancel
- Attach files, photos and videos; Manage build tools in Settings
