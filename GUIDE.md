# OmniTor guide

A short walk through the app. Everything here also works by asking the Assistant in plain words.

## 1. First start
Open OmniTor. The Home card shows **Setting up…** the first time (about a minute), then **Running**.
The address under it, `http://127.0.0.1:20128/v1`, is what you paste into any AI app. Tap the copy icon.

## 2. Connect an AI
On Home, tap an AI under **Connect more**.

- **Sign in** (Claude, ChatGPT, Gemini, Grok, GitHub Copilot): tap **Sign in with … account**. A secure browser tab opens; sign in there and come back. The app picks up the login by itself.
  - GitHub Copilot and Grok show a short code. It is already copied; paste it on the page that opens.
  - If the app doesn't notice you finished, paste the final link or code into **Stuck? Paste the code or link instead**.
- **API key** (every AI in the list): tap **Get a key from …**, copy your key, paste it and tap **Save and test**. A bad key is never saved.

Need an AI that isn't on the list? Tap **See all 390+ providers**.

## 3. Merge all AIs
Turn on **Merge all AIs** on Home. Now any app can use the model name **`omnitor`**.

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
Pick a personality at the top (Tor, Nova, Mira, Rex, Zen) and type or tap the mic. The mic opens a voice bar inside the chat that shows your words as you speak; tap ✓ to keep them or X to cancel. Try:
- "Merge all my AIs" · "Which AIs are connected?" · "Test all my AIs"
- "Save my login for example.com" then "Log me in to example.com". If a CAPTCHA, a code or a "tap the number" prompt shows up, the app pauses and asks you.
- "Download this video: <link>" · "What is this link?"
- "Install the repo owner/name as a plugin" · "Read HANDOFF.md from my repo"
- "Build my app in Projects/MyApp"
- "Remember that I like short answers"

Each reply can be copied, shared or regenerated. Chats are saved in the ☰ menu.

## 6. Build on the phone
On **Build**, tap **Install** on a target (Android, iOS, Windows, Linux, macOS, Media). Shared tools download only once. Then ask the Assistant to build.

## 7. Photos and videos
Attach a photo or video in the Assistant (📎) and say what you want:
- "Compress this video" · "Cut from 10 to 25 seconds" · "Make it vintage" · "Make a GIF" (on the phone, no AI quota)
- "Enhance this photo" · "Make it look like an old photo" · "Turn it into a cartoon" (uses your AI account)
- "Make this photo dance" · "Bring this photo to life" (photo → video; connect Grok, Kie, fal, Replicate, Runway or MiniMax first)

Results appear in the chat with **Open** and **Share**, and are saved in Pictures/OmniTor and Movies/OmniTor.

## 8. OmniTor AI: AI on the phone (withdrawn for now, coming soon)
The developer has withdrawn support for these offline features for now: OmniTor AI on the phone (offline chat), offline video generation, uncensored offline photo generation, photo to video generation, and offline support for the build tools. They will come back soon, after several bug fixes. Until then all of these need an online connection, and **Settings → OmniTor AI** shows them greyed out as Coming soon. If you downloaded models before, **Delete downloaded phone AI models** there frees the space.

When it returns: **Settings → OmniTor AI**: tap **Install** next to the model marked **Recommended for this phone**. The app installs its tools, builds the engine for your phone and downloads the model (Wi-Fi, keep charging). You can Pause, Resume or Cancel the download. After that OmniTor AI works offline and steps in when your online AIs run out.

## 9. Keep your accounts safe
**Settings → Account safety → Safe accounts** is on by default. It sends requests at a human pace, waits when an AI asks it to, pauses an account that shows ban signs and moves to the next AI at 99% quota. Leave it on unless you only use API keys and need top speed.

## 10. Keep it running
**Settings → Always on**: Never sleep, Start when phone starts, Restart if it stops, plus the battery checklist.
Rooted phone? **Settings → Root** keeps the server alive no matter what and can run all cores at full speed.

## 11. Language and look
**Settings → Language** switches the app and the Assistant to Hindi. **Appearance** has 4 themes and light/dark.

## Trouble?
**Settings → Help → Server log → Share**, then open an [issue](https://github.com/1tordroid/OmniTor-Releases/issues).
