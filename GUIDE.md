# OmniTor guide

A short walk through the app. Everything here also works by asking the Assistant in plain words.

## 1. First start
Open OmniTor. The Home card shows **Setting up…** the first time (about a minute), then **Running**.
The address under it, `http://127.0.0.1:20128/v1`, is what you paste into any AI app. Tap the copy icon.

## 2. Connect an AI
On the **Dashboard**, tap **Connect**, then tap an AI under **Connect more**. (Home shows the same **Connect** button until your first AI is connected.)

- **Sign in** (Claude, ChatGPT, Gemini, Grok, GitHub Copilot): tap **Sign in with … account**. A secure browser tab opens; sign in there and come back. The app picks up the login by itself.
  - GitHub Copilot and Grok show a short code. It is already copied; paste it on the page that opens.
  - If the app doesn't notice you finished, paste the final link or code into **Stuck? Paste the code or link instead**.
- **API key** (every AI in the list): tap **Get a key from …**, copy your key, paste it and tap **Save and test**. A bad key is never saved.

**No API key? Sign in with your website account.** On the Dashboard, tap **Connect**; under **Or sign in with your website account**, tap ChatGPT, Gemini, Claude, Grok, DeepSeek, Microsoft Copilot, Perplexity, Kimi, HuggingChat or Poe. The site opens inside the app; sign in as you normally do. Free plans work, and the site's own Google, Microsoft and Apple buttons work there. Your password goes only to that site, never to OmniTor. You can add several accounts of each, and they join Merge all.

Need an AI that isn't on the list? Tap **See all 530+ providers**.

## 3. Merge all AIs
On the **Dashboard**, turn on the switch next to **Your AIs, in merge order**. Now any app can use the model name **`omnitor`**.

Tap **Change the order and how they share** to set it up:
- **In order (auto switch):** every account has its own row, so 3 Claude and 2 Gemini accounts show as 5 rows. Pin them (📌) and use the arrows to set 1, 2, 3, mixing the same AI and different AIs as you like. Unpinned accounts run after them, automatically.
- **Share equally:** spreads requests across all your AIs.
- When an account reaches 99% of its quota, the next one in your order takes over before it runs out. It gets a summary of the chat so far, so a task carries on without losing anything.
- The Assistant and Builder always use the merge. A new account you connect joins it by itself.

## 4. Use it from other apps
In any app that supports a custom OpenAI endpoint:
- Base URL: `http://127.0.0.1:20128/v1`
- Model: `omnitor` (merged) or a specific model from the dashboard
- API key: anything, unless you set one in the dashboard

To use it from your laptop on the same Wi-Fi, turn on **Settings → Network → Allow other devices** and restart the server.

## 5. Talk to the Assistant
Pick a personality at the top (Tor, Nova, Mira, Rex, Zen or Dost) and type or tap the mic. The mic opens a voice bar inside the chat that shows your words as you speak; tap ✓ to keep them or X to cancel. Try:
- "Merge all my AIs" · "Which AIs are connected?" · "Test all my AIs"
- "Save my login for example.com" then "Log me in to example.com". If a CAPTCHA, a code or a "tap the number" prompt shows up, the app pauses and asks you.
- "Download this video: <link>" · "What is this link?"
- "Install the repo owner/name as a plugin" · "Read HANDOFF.md from my repo"
- "Build my app in Projects/MyApp"
- "Remember that I like short answers"

Each reply can be copied, shared or regenerated. Chats are saved in the ☰ menu, with a search box at the top. The search icon on every tab searches everything: chats, messages, settings, tools, AIs, tasks, memory and files.

**Hindi, English and Hinglish:** write or speak in any mix; the Assistant answers in the same. To fix one language, use **Settings → Assistant replies in**.

**Files:** attach one or several files, almost any kind, each up to 50 MB (PDF, Word, Excel, PowerPoint, e-books, code, video, audio, zip) and ask about it. A damaged photo, video or audio file is checked first: OmniTor makes a repaired copy in **Download/OmniTor Rescued** and tells you what it found. If a photo still has missing parts, say "fill the missing parts" (or tap **Fill with AI** in **Settings → Rescued files**) and the image AI you connected paints them back. **Settings → Rescued files** lists everything that was checked, with its report, and **Check a file** repairs any file on the phone. Ask "make this a Word file" (or PDF, Excel, PowerPoint) to get a document back.

**PDFs:** attach one and say what you need, for example "join these two, remove page 2 and make it smaller". The new file appears in the chat and in Documents/OmniTor. For signing or forms say "open it in Docalto".

**More in the + menu:** Audio overview (a two-voice spoken summary, made on the phone), Study mode and Translator. The ☰ menu has Projects (chats with shared instructions) and chat import from ChatGPT, Claude or text. Add your own personality in the picker at the top.

The Assistant also remembers lasting facts about you on its own, checks changing facts (news, prices, versions) with a web search before answering, and keeps a checklist for jobs with several steps.

**Voice call:** tap the phone icon and just talk. The Assistant answers out loud, then listens again. Tap while it speaks to cut in. It uses your phone's own speech recognition and voice. Leave OmniTor during a call and it keeps going; the notification shows what it is doing, with End call.

## 6. Research, compare and schedule
- **Deep research:** ask "Do deep research on …". You get a report built from many web pages, with sources. Any answer that uses the web shows sources like [1] [2] and a Sources list.
- **Compare all my AIs:** the same question goes to each AI you connected, and the answers show side by side.
- **Two AIs talk:** pick two of your AIs for a debate, a review or a brainstorm.
- **Scheduled tasks:** say for example "Every day at 08:00 give me the news". It runs in the background and arrives as a notification and a new chat.

## 7. Phone assistant, actions and widgets
Ask the Assistant to set an alarm or a timer, turn the flashlight on or off, play or skip music, check the battery, add a calendar event, write an SMS or email, call someone by name ("call Mom"), or open maps, navigation or an app. Alarm, timer, flashlight and battery happen right away. For calls, SMS and email the phone's own app opens with everything filled in, and you confirm there. Nothing is sent by itself. If the phone has no clock app, OmniTor rings the alarm itself.

**Phone control:** turn on **OmniTor keep-alive and phone control** in the phone's Accessibility settings, then ask for example "open YouTube and search for lo-fi music". The Assistant reads the screen, taps, types and scrolls. It asks you before anything that sends, pays, deletes, installs or calls, and it never types passwords.

**Make OmniTor your phone's assistant:** Settings → Phone assistant → Open, then pick OmniTor under Digital assistant app. A long press on the power button then starts talking to OmniTor. You can also add the **OmniTor** tile to quick settings, long-press the app icon for shortcuts, use **Share → OmniTor** in any app, or select text and tap **Ask OmniTor**.

Add the **OmniTor widget** to your home screen (long-press the home screen → Widgets). Its buttons **Ask, Talk, Photo, Video** and **File** go straight into the Assistant. The small **OmniTor Talk** widget is a 1×1 button that starts talking.

## 8. Dashboard
The **Dashboard** tab shows today's answers by the hour and your AIs in merge order with how much each has used. **Details** has today's requests, success %, tokens and cost, every account's live quota (5-hour and weekly, % left and when it resets) and the latest requests. The full web dashboard with all 530+ providers is one tap away.

## 9. Build on the phone
On **Build**, tap **Install** on a target (Android, iOS, Windows, Linux, macOS, Media). Shared tools download only once. Then ask the Assistant to build.

**Coding languages** installs the newest Python (with uv), Kotlin, Java, C/C++ (clang, cmake), Go, Rust, Zig, .NET, Bun, Deno, PHP, Ruby and Lua, so you can run and build code on the phone. Windows .exe files can be built with Go, Rust, Zig and MinGW; macOS programs with Zig and .NET.

## 10. Photos and videos
Attach a photo or video in the Assistant (📎) and say what you want:
- "Compress this video" · "Cut from 10 to 25 seconds" · "Make it vintage" · "Make a GIF" (on the phone, no AI quota)
- "Enhance this photo" · "Make it look like an old photo" · "Turn it into a cartoon" (uses your AI account)
- "Make this photo dance" · "Bring this photo to life" (photo → video; connect Grok, Kie, fal, Replicate, Runway or MiniMax first)
- "Get a sharp photo from this video" (video → photo)
- "Make a picture of …" or "Make a video of …" (uses your strongest connected AI; add "with several AIs" to get two or three versions and keep the best)

Results appear in the chat with **Open** and **Share**, and are saved in Pictures/OmniTor and Movies/OmniTor.

## 11. OmniTor AI: AI on the phone (withdrawn for now, coming back)
**Withdrawn for now, coming back.**
- **What:** OmniTor AI on the phone (offline chat with Mini, Max, Pro, Ultra and the other uncensored models), offline video generation, uncensored offline photo generation, offline AI photo to video, and offline support for the build tools. The quick photo → video made on the phone (no AI) works now.
- **When:** withdrawn on 5 December 2026, in version 1.16.0.
- **Why:** it ran on the phone's processor only (there is no graphics-chip engine for it yet), so answers were slow; it was not yet as smart as the online AIs; and offline video took hours per clip. Rather than ship it half-done, the developer pulled it to fix it properly.
- **When it comes back:** in a later update, once it is fast and reliable. There is no date yet; What's new in the app will say when it is back.
- **Until then:** the Assistant and Builder use the online AIs you connect. In the app these features are greyed out as Coming soon, and models you downloaded can be deleted in Settings → OmniTor AI to free space.

When it returns: **Settings → OmniTor AI**: tap **Install** next to the model marked **Recommended for this phone**. The app installs its tools, builds the engine for your phone and downloads the model (Wi-Fi, keep charging). You can Pause, Resume or Cancel the download. After that OmniTor AI works offline and steps in when your online AIs run out.

## 12. Keep your accounts safe
**Settings → Account safety → Safe accounts** is on by default. It sends requests at a human pace, waits when an AI asks it to, pauses an account that shows ban signs and moves to the next AI at 99% quota. Leave it on unless you only use API keys and need top speed.

## 13. Keep it running
**Settings → Always on**: Never sleep, Start when phone starts, Restart if it stops, plus the battery checklist.
Rooted phone? **Settings → Root** keeps the server alive no matter what and can run all cores at full speed.

## 14. Updates
OmniTor checks for new versions by itself. **Settings → Check for updates** also updates the engine (OmniRoute) when the new release needs no new parts. If the new engine does not start, the app goes back to the old one by itself.

## 15. Language and look
**Settings → Language** switches the app and the Assistant to Hindi. **Look** (at the top of Settings) has 5 colours (Indigo, Blue, Gold, Coral, Teal) and System, Light or Dark. OmniTor works on phones and tablets, in portrait and landscape.

## Trouble?
**Settings → Help → Server log → Share**, then open an [issue](https://github.com/1tordroid/OmniTor-Releases/issues).
