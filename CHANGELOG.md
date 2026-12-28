# OmniTor changelog

## v2.3.5 · 2026-12-28 · Stable
The real cause behind the Windows PC tools fault of 2.3.4, found on a rooted OnePlus 15.

### Fixes
- Rooted phones: build tools install and stay installed. Tools that were set up in normal mode could not be found in root mode. Installs failed there and had to start again, and Windows PC went back to "Partly there, 220 MB left" after every restart. Nothing has to be downloaded again.

### Tried out on a phone
- On a rooted OnePlus 15, over 2.3.3: Windows PC shows "Installed" and stays so after a restart, and the Windows compiler runs in root mode.

## v2.3.4 · 2026-12-28 · Stable
A small update after 2.3.3.

### Fixes
- The Windows PC build tools stay installed. After a restart of the app they showed "Partly there, 220 MB left" again, although everything was on the phone. Nothing has to be downloaded again.

### Improvements
- Security and stability improvements.

### Tried out on a phone
- The app after the update: start, chat, the Assistant with Ubuntu and Termux, the build tools list.

## v2.3.3 · 2026-12-28 · Stable
The final version for now: everything repaired in 2.3.2 was tried out on a phone, and what turned up there is fixed.

### New
- OmniTor keeps itself new for much longer. When a new OmniRoute needs other building blocks, OmniTor now fetches those too, checks them and starts the new engine. If it does not start, the old engine and your data come back by themselves. Until now this needed a new version of OmniTor.

### Improvements
- When the server is off, Home says so in large letters and has a "Start server" button, also when one of your AIs needs a new sign-in.
- Times such as "just now", "4 min ago" and "today 09:15" are in Hindi too when the app is set to Hindi.

### Fixes
- The Assistant always reaches every tool it has (Ubuntu, Termux, the console, the coding CLIs, comparing AIs), however the request is worded.
- "Compare my AIs" no longer waits minutes for one AI that stays silent: after a minute the next one is asked.
- "Answers today" on the dashboard counts today only. It used to show the last 30 days.
- After you take a photo for a chat, OmniTor always comes back to that chat, also when Android closed it behind the camera.

### Tried out on a phone
- The engine update from OmniRoute 3.8.55 to 3.8.56, with 48 changed building blocks, and the way back from an engine that does not start.
- The whole team in one go: the Assistant used Ubuntu, Termux, the console and all connected AIs in one request, and handed a job to Claude Code, which used Codex and Termux from inside Ubuntu.
- Backup and restore bring back chats, AI sign-ins, settings and connectors. A wrong password changes nothing.
- AI sign-ins stay when the server cannot start, and "Try again" brings it back.

## v2.3.2 · 2026-12-28 · Stable
A repair release after one full check of the app, on the phone and in the code.

### Chats
- Your question is kept when the app closes before the answer is there. A finished answer also stays when you switch chats right away.
- You can scroll up and read while an answer is being written. At the bottom the chat follows again.
- A question such as "How do I stop a timer in JavaScript?" or "a picture of a man with a torch" goes to the AI. It no longer touches your timers, alarms or the torch.
- While an AI is thinking, its words are shown whole. While an app is being built, the progress line stays in plain words.
- Without a connected AI, the list of models says so instead of loading for ever.

### Build and make
- After you delete an app in "Built apps", its message "Your project is built" goes too.
- What you typed under Build stays when you look at another tab, and a wish or photo sent during a running answer is no longer lost.
- Delete under Build tools removes the right tool and keeps parts that your other tools need.
- Two apps with Hindi folder names no longer replace each other.
- Video: change the speed of clips without sound, more than 2x with matching sound, and compress webm clips.
- Stop also ends pictures and videos that are being made.

### AIs and server
- If the server cannot start twice, your AI sign-ins are no longer set aside for good: they come back when they were not the cause.
- "Try again" on the server card works at once.
- An Antigravity answer that talks about an error is no longer taken for a failed one.
- A second account of the same AI is the one that gets tested after you connect it. Merge stays off when you switched it off.
- Connectors work with any name, also in Hindi, and can be removed by that name.

### Also
- A backup now brings your saved logins and connectors to another phone.
- A download that was complete but not yet saved no longer gets stuck.
- No crash when no app can open a file. A call no longer starts by itself when you reopen OmniTor from the recent apps. The "failed" number on Home counts today only.

## v2.3.1 · 2026-12-28 · Stable
A small fix for people who build web pages.

### Fixed
- A message with "html", "css" or "javascript", but no other building word, did not give the Assistant its web page tools. Now it writes, fixes and tries out the page as it does for "website".

## v2.3.0 · 2026-12-27 · Stable
A repair release: a full check of the app, sixteen faults fixed, and a tidier Build page.

### New
- **Delete for the apps you built.** "Built apps" on the Build page lists them with Install, Share and Delete. Your project folder and an installed app stay.

### Improved
- **A finished app no longer fills the Build page.** You get one message, "Your project is built", with Install, Share and OK, and then it is gone. The file is in Download, in the folder OmniTor.
- **Stop really stops.** The running command or download ends, no further step follows and no further question goes to the AI. A continued download picks up where it stopped.
- **Your question stays.** Open another chat or start a new one in the middle of an answer: the question and what was answered so far are saved.
- What you typed and did not send is still there after a look at another page.
- Back in a sign-in window goes one web page back first, and turning the phone no longer starts the sign-in again.
- Up to 2000 chats are kept (500 before), and an import says when some did not fit.

### Fixed
- A scheduled task kept only the newest 50 chats and removed the rest.
- Two downloads with the same file name spoiled each other. The second one now gets its own name.
- Cancel on an install could end the Assistant's command instead, while the install went on.
- A Linux command that asked a question waited for ever.
- New chat during "Two AIs talk" could close the app.
- A server that needed more than a minute to start was given up although it came up later.
- "Keep awake" could stay on after a failed server start and use battery.
- An answer cut off by the AI looked complete. Now it says so.
- "Forget" without saying what could empty the whole memory.
- A connector that was offline for a moment lost its tools.
- A new website sign-in was not tested right away.
- The result of a chat import was hidden behind the history panel.
- Test all my AIs could answer in the wrong chat.

## v2.2.9 · 2026-12-27 · Stable
When something goes wrong, OmniTor tells you why and what to do.

### New
- **Every error in plain words.** Account blocked, limit used up, no credit, sign-in ran out, chat too long, wrong model, no internet, storage full and more: the message says what happened and why. This covers your AIs, Google Antigravity CLI, talks and comparisons, pictures, downloads, installs and the server.
- **The button that helps stands under the message.** Change account, Sign in again, New chat, Start server, Ask Auto instead or Try again. When Google has blocked an account and names its appeal page, "Ask Google to unblock it" opens that page.
- **Command-line AIs you are signed in to count as your AIs.** Google Antigravity CLI, Claude Code, Codex, Gemini, Cursor and Grok CLI show on the Home card and in Your AIs once they are signed in. Merge does not use them.

### Improved
- The AI company's own words are one tap away under "Full error".
- When Google refuses your account for Antigravity, Your AIs shows it as not working, with the reason and a "Change account" button.
- The Dashboard shows the reason under a failed request.

### Fixed
- A blocked Google account showed a block of code instead of a reason.
- A question asked while OmniTor's own server was off got no answer and no reason. Now the reason and a "Start server" button stand under it.

## v2.2.8 · 2026-12-27 · Stable
Antigravity in your chat, and your PDFs done by asking.

### New
- **Chat with Google Antigravity CLI.** Pick it at the top of the chat, next to Auto and your other AIs, and talk or build with your own Google account. It is always on the AIs page now, with its download, sign-in and a "Chat with it" button.
- **The Assistant works on your PDFs.** Attach a file and say what you want: join files, keep or remove pages, split, turn pages, make it smaller, set or take off a password you know, add a watermark or page numbers, turn pages into pictures or pictures into a PDF. You always get a new file; your original stays as it is.
- **Docalto for the rest.** Signing, filling forms, changing words by hand and scanned pages: the Assistant opens the file in the Docalto app for you.

### Improved
- **Real tables in answers.** When an AI compares things, you see rows and columns that fit your screen. A very wide table scrolls sideways.
- **Voice calls read a table as sentences.**
- **The Assistant finds the device console by itself.** Ask about storage, memory, battery or apps, in English or Hindi. With Full control on, a command that only looks something up no longer asks first, even when it has several parts.

### Fixed
- The Assistant could start Antigravity in a place where you are not signed in, and then wait without end.
- An answer could show a long file address instead of the file's name, and a finished step as "[x]".

## v2.2.7 · 2026-12-27 · Stable
Faster answers, and you can watch them being made.

### New
- **Live progress.** While an answer is being made you see which AI is working, its thinking where that AI shares it, what it searches or reads, what it found, and the time so far. Tap a finished step to see its result.
- **Several files at once.** Pick or share several files, pictures or videos and send them in one message.
- **New chat and Incognito buttons** at the top of Chats. An incognito chat is not saved.
- **Google Antigravity CLI on the AIs page.** Its own card shows whether you are signed in.

### Improved
- **Auto no longer waits minutes for a slow AI.** It asks your next AI after about 12 seconds without a sign of life (longer for pictures and building), and stays with the one that answered for ten minutes.
- **An account that does not work** no longer slows down every question.
- **The Assistant knows your coding tools.** Ask whether Antigravity CLI or another one is ready, and it answers from the real state.

### Fixed
- An answer could hang for many minutes when one AI stayed silent.
- A chat that starts with a file is named after your words, not after the file's details.

## v2.2.6 · 2026-12-27 · Stable
The Google sign-in for Antigravity CLI works now.

### Fixed
- **Sign in with Google for Antigravity CLI.** In 2.2.5 it stopped at once with "no authorization code was entered". Now Google's page opens, you copy the code it shows, and paste it in OmniTor.
- **Clear messages.** A wrong or old code, or a cancelled sign-in, is explained in plain words instead of a long web address.

## v2.2.5 · 2026-12-27 · Stable
Type one line and the Assistant does the rest: it plans, builds, checks its own work and improves it. The problems you reported are fixed. If something still goes wrong, tell us.

### New
- **An Assistant that finishes the job.** A short wish is enough. It looks for ideas on the web, makes a small working version first, checks it and improves it. A finished page or game opens with one tap on Run.
- **From an AI's answer to a real app.** Paste or share a long answer with code from any AI, and the Assistant turns it into files and builds it with OmniTor's own tools.
- **Google Antigravity CLI and Gemini CLI.** Google's own two coding AIs, each installed with one tap on the Build tab. Antigravity CLI works with a Google account, Gemini CLI with a free AI Studio key.
- **One console for everything.** Commands for this phone, for another phone over a cable or Wi-Fi, and for your own computer. Plain words work too.
- **Three access modes.** Normal, wireless debugging and root. OmniTor picks the best one your phone has, and one tap sets it up.
- **App internet.** Switch the internet of a single app off and on again.
- **System updates.** Stop or allow the phone maker's system updates.
- **Backup.** Your AIs, chats and settings in one file with a password, to restore on this or another phone.
- **Search in Connect more AIs.** Find any AI by name and connect it on the spot.

### Improved
- **Tools that work together.** Ubuntu, Termux, the console and the Assistant share one bridge, so each can use what the others have installed.
- **Newest engine.** OmniRoute 3.8.56.
- **Gemini choices in a clear order**. Risky sign-ins are marked in red and stand last.
- **Errors in plain words**, with what to do next.
- **DeepSeek** stands near the top of the list.
- Arctic Frost is the new name of the Apple Frost look.

### Fixed
- Your AIs show on Home right after the start. Before, "Connect your first AI" could stay for over a minute.
- Pages and games made by the Assistant fill the preview and can save. Before, some stayed empty.
- .NET really starts after its install, and Bun and Deno arrive with Coding languages.
- Tools from your own connectors are available in every chat.
- Back returns the way you came, and a download no longer throws you onto another page.
- Merge all AIs keeps trying more of your AIs before it gives up.
- Security and stability improvements.

## v2.2.4 · 2026-12-21 · Stable
The problems you reported are fixed. If something still goes wrong, tell us.

### Fixed
- **Gemini connect.** The recommended way is a free Google AI Studio API key. The old Antigravity sign-in is no longer the default.
- **Test now.** Each account is tested on its own. If a test fails, the card and the message show the real reason instead of staying on "not tested yet". OmniTor tests a new account as soon as you connect it.
- **AI check route.** The bundled engine again includes the account test page that 2.2.2 and 2.2.3 left empty.

### New
- **Built Apps Vault.** After a build, OmniTor keeps the app, its source, a signing reference and the key build settings, even if you delete the chat. Open, Install and Share are on the Build tab.
- **Five looks.** Settings → Appearance: Android Dynamic (default), Docalto Fresh, Apple Frost, Warm Coral and Midnight OLED.

### Improved
- Built-in Termux stays on. When root is granted, Termux, Linux and build tools use full root power. Unrooted phones keep the normal Linux mode.
- Ubuntu 26.04 stays in place. If a newer Linux appears, OmniTor only shows a note. Tools keep working.
- Build tools show Update required with the remaining size, Start / Pause / Cancel / Delete, and storage saved by shared packs.
- Search finds chats, Two AIs, Build Studio, Smart Tools, the vault, AIs and Settings.

## v2.2.3 · 2026-12-21 · Stable
The problems you reported are fixed. If something still goes wrong, tell us.

### Fixed
- **Ubuntu 26.04 Linux and build-tools install.** Core build essentials no longer stop before finishing on Ubuntu 26.04; incompatible default utilities are switched automatically before Linux jobs run.
- **Installed build tools preserved across updates.** Updating the app no longer wipes out previously installed tools or resets them back to "Install".
- **Accurate install progress.** Overall progress percentage now tracks archive extraction (unzip) and package installation (dpkg) instead of staying stuck at 0.00%.
- **Two AIs talk.** Fixed multiple issues that caused a single AI to reply to itself; each connected AI account now participates as a separate speaker and genuinely responds to the other.
- **Home, Build, and Termux buttons.** Fixed unresponsive Home buttons (Study mode, Translator, Personas, Deep research, Compare, Audio overview), improved Build tab handoff when no AI or tool pack is ready, and ensured the Termux card only shows Ready when core binaries are present.
- **Gemini website sign-in.** Fixed sign-in reliability for website-based Gemini sessions.

### Improved
- **Automatic Linux and Termux self-repair.** Detects and repairs partial or interrupted states automatically (clears stale locks, finishes interrupted dpkg runs, releases leftover root mounts, and retries failed pack installs once).
- **Updated libraries.** Refreshed core Android libraries and archive tools. Security fixes.

Tested on: PC (66 unit tests passing).

## v2.2.2 · 2026-12-20 · Stable
**One typed line. 12 minutes. No PC. A real APK that installs, opens and plays.** We typed "make a driving game for a child" on a phone, and OmniTor wrote it, built it and fixed its own errors. The result is Tiny Driver: steer left and right, collect stars, beat your best score.

The problems you reported are fixed. If something still goes wrong, tell us.

### New
- **Say what you want, get the app.** OmniTor writes it, builds it with its own Android tools, reads the errors, fixes them and builds again until the APK is ready.
- **Clear sign-in choices.** Each way to connect an AI says whether it is recommended, experimental or risky. If one way is blocked for you, the same screen shows another.
- Undo after deleting a chat, project or persona.
- OmniTor asks once whether you are 18 or older.
### Improved
- **Answers closer to the AIs' own apps.** Real questions get full answers, everyday questions carry less baggage, and follow-ups remember what was done.
- While a coding AI works, the chat shows the minutes and the file it is writing, and the chat is saved after every step.
- The chat waits for tools to install and carries on by itself. It no longer jumps to the Build tab.
- Settings groups fold. Pictures in chats load without making the screen jump.
### Fixed
- **API keys work again.** New keys were refused as "Not working" even when they were right.
- **Tools that jumped back to "Install".** An install now has to prove it finished. If it stops, the reason stays on the Build tab with Try again.
- **Android tools** were marked installed without the Android SDK. They now install properly and repair themselves.
- An empty reply from an AI is asked again instead of showing nothing.
- Built apps are named after the project, so a new one no longer replaces the last.
- Security and stability improvements.

## v2.2.1 · 2026-12-20 · Stable
### Fixed
- **Build chats now really build.** The coding AIs (Claude Code, Codex, Gemini CLI) could not start, so a build chat stayed "pending" and asked you to come back later. They now run in the built-in Ubuntu like on a laptop and install themselves the first time. If one still can't help, the Assistant writes and builds the app itself and keeps going until it's done.
- **No more "Queued" with nothing happening.** Tools waiting in line start on their own as soon as the one before them finishes, also after a background update.
- **The AIs count is right.** AIs that answer were sometimes shown as not working (0 of 3). The check now asks each account a real question.
- The install card no longer shows lines like "Broken pipe".
### Improved
- **Better answers in Auto.** Your strongest AI answers first, and if a strong model was busy once, OmniTor tries it again the next day instead of staying on a smaller model.
- The install card says what it is doing (which tool, or updating) and lists what comes next; waiting tools show their place in line.
- Ubuntu updates itself every day in the background, like the built-in Termux, with nothing to switch on.
- Security and stability improvements.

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
- **Engine: OmniRoute 3.8.55.** Sign-in fixes for ChatGPT/Codex, Claude, GitHub Copilot, Gemini Web (Cookie-Editor JSON works) and Perplexity, sign-in accounts now sync their models, and security fixes.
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
- Automatic updates.
- Security fixes.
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
