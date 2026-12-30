# 🏮 Jeny & Han's AI Mandarin Conversation Tutor

> A zero-install, subscription-free AI Mandarin Chinese speaking coach.  
> Practice real-life Chinese conversations on desktop, tablet, or mobile with dual tutors **Jeny (吉妮老師)** and **Han's (瀚思老師)**, instant **Traditional / Simplified** script switching, **3-layer Hanyu Pinyin** support, and English grammar feedback.  
> Ideal for Beginner (HSK 1–2) through Advanced (HSK 5–6) learners.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🌐 **Single-File Pure Frontend** | Everything runs in a single `index.html` file with no custom backend server—your browser communicates directly with your chosen AI provider |
| 🆓 **Free Cloud AI + Offline Fallback** | Ready out of the box with third-party Free Cloud AI (Pollinations, no API key required), plus a built-in Pinyin-aware offline simulator if rate-limited or offline |
| 👩‍🏫👨‍🏫 **Dual Mandarin Tutors** | Switch anytime between **Jeny (吉妮老師・Female)** and **Han's (瀚思老師・Male)** with matching portraits, fallback SVG avatars, and paired Chinese voices |
| 🀄 **Traditional / Simplified Toggle** | Instantly switch between **繁體 Traditional** and **简体 Simplified** in the header or settings—updates UI phrases, chat history, AI prompt preference, TTS voice, and STT locale (`zh-TW` / `zh-CN`) |
| 🔤 **3-Layer Pinyin & Pinyin Input** | Every tutor message and starter phrase shows **Chinese Characters + Hanyu Pinyin + English Translation** (with a quick `Pinyin: ON/OFF` toggle). You can even type pure Pinyin (e.g., `Ni hao, wo xiang he kafei`) and the tutor will reconstruct it into Chinese characters |
| 🎭 **Six Real-Life Scenarios** | **Daily Life**, **Ordering Food & Café**, **Travel & Directions**, **Shopping & Bargaining**, **Workplace & Culture**, and **Free Talk** |
| 🎙️ **Beginner-Friendly Voice Practice** | Uses Web Speech API recognition (`zh-TW` / `zh-CN`) with pause tolerance and Android auto-resume, plus Mandarin TTS (`zh-TW` / `zh-CN`) prioritizing Natural neural voices |
| 💡 **English Coaching Feedback Cards** | Every turn gives gentle, English-explained **Praise**, **Grammar & Word Choice Tips** (word order, measure words, `了`, `是` + adjective, literal translations), and **Natural Expressions** with Pinyin |
| 🔑 **BYOK (Bring Your Own Key)** | Optionally connect your own **Google Gemini**, **OpenAI (`gpt-4o-mini`)**, **xAI Grok (`grok-4.3`)**, **DeepSeek (`deepseek-flash`)**, or **Dify App API** key |
| 💾 **Independent Local Persistence** | Saves your tutor, script, Pinyin visibility, proficiency level, voice, and per-provider API keys in browser `localStorage` (`zh_ai_*`, `zh_tts_*`, `zh_script_mode`, `zh_pinyin_visible`) |

---

## 🚀 Getting Started

### Option 1: Use Online via GitHub Pages (Recommended for Mobile & Tablet)

#### Deploying Your Own Copy to GitHub Pages
1. Create a new GitHub repository and upload all project files (`index.html`, `吉妮(Jeny)老師.png`, `瀚思(Han's)老師.png`, `README.md`, and optionally `啟動.bat`) to the repository root.
2. Go to your repository's **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**, select your main branch (`main` / `master`) and `/ (root)` folder, then click **Save**.
4. Wait 1–2 minutes for GitHub Pages to publish your site at `https://<your-username>.github.io/<your-repo-name>/`.

#### Opening & Practicing
1. Open your GitHub Pages URL in **Google Chrome**, **Microsoft Edge**, or **Safari**.
2. Pick your preferred script (**繁體 Traditional** or **简体 Simplified**) and tutor (**Jeny** or **Han's**).
3. Click **"✨ Start Lesson (Enable Voice)"** to unlock browser audio and start practicing.

> [!IMPORTANT]
> **Do NOT open the link inside LINE, Facebook, or Instagram in-app browsers.**  
> In-app browsers often restrict microphone permissions and speech APIs. Copy the URL and open it directly in Chrome, Edge, or Safari.

#### 📲 Add to Home Screen (Use Like a Native App)

**iPhone / iPad (Safari):**
1. Open the page in Safari and tap the **Share** button (square with an upward arrow).
2. Scroll down and tap **Add to Home Screen**.
3. Name it `AI Chinese Tutor` and tap **Add**.

**Android (Chrome):**
1. Open the page in Chrome and tap the **⋮ Menu** in the top-right corner.
2. Tap **Add to Home screen** or **Install app** (depending on Chrome version).
3. Confirm to place the shortcut on your home screen.

---

### Option 2: Run Locally on Windows (Desktop / Laptop)

**One-time setup:**
1. Make sure **Python 3** is installed (`python --version` or `py --version` in Command Prompt). If not, download it from [python.org](https://www.python.org/downloads/) and check **"Add Python to PATH"** during installation.
2. Keep `吉妮(Jeny)老師.png` and `瀚思(Han's)老師.png` in the **same folder** as `index.html` with their exact filenames (if missing, the app automatically falls back to built-in SVG avatars).

**Every time you practice:**
1. Double-click `啟動.bat` in the project folder.
2. Wait a few seconds—your browser will automatically open `http://localhost:8000`.
3. Keep the black Command Prompt window open while practicing; close it when you are done.

> [!WARNING]
> Opening `index.html` directly via `file:///` will cause browsers to block microphone access. Always use `啟動.bat` (`http://localhost:8000`) locally or **GitHub Pages (`https://`)**.

---

## 🔑 BYOK: Bring Your Own API Key (Optional)

By default, the app uses third-party **Free Cloud AI (Pollinations)** with zero setup. During peak traffic, free endpoints may be rate-limited; if a request fails, the app automatically falls back to its built-in Pinyin-aware offline simulator and displays a notice.

For faster, higher-reliability conversations, you can plug in your own API key in **⚙️ Settings**:

### Google Gemini API
1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey) and sign in with your Google account.
2. Create and copy an API key.
3. In the app, click **⚙️ Settings** → select **Google Gemini API** → paste your key → **Save & Apply**.

> [!TIP]
> Google Gemini offers a free tier on selected models, subject to Google's current quota and terms.

### OpenAI (`gpt-4o-mini`)
1. Visit [OpenAI API Keys](https://platform.openai.com/api-keys) and create a Secret Key.
2. In **⚙️ Settings**, select **OpenAI**, paste your key, and save.

> [!NOTE]
> OpenAI API billing is separate from a ChatGPT Plus subscription and is billed per token usage.

### xAI Grok / DeepSeek / Dify
- **xAI Grok (`grok-4.3`)**: Get an API key at [console.x.ai](https://console.x.ai).
- **DeepSeek (`deepseek-flash`)**: Get an API key from your DeepSeek developer console.
- **Dify App API**: Copy your App Secret Key and Endpoint URL (e.g., `https://api.dify.ai/v1`) from Dify Studio → **Publish → API Access**.

> [!IMPORTANT]
> The app does **not** send its tutor prompt to Dify. Set up the prompt in your Dify app and have it reply in JSON with these fields: `speech_zh`, `pinyin`, `translation_en`, `praise`, `mistake`, `better_way_zh`, `better_way_pinyin`. A plain-text reply is shown without Pinyin or translation.

---

## 🎓 Interface Overview

```text
┌────────────────────────────────────────────────────────┐
│ 🏮 AI Chinese Tutor  [繁體|简体] [Pinyin: ON] [🟢AI] [⚙️] │  ← Script, Pinyin, AI & Settings
├────────────────────────────────────────────────────────┤
│ [Avatar]  Jeny / Han's  [🔄 Switch Tutor]  [💤 Standby]│
│           Chinese line + Pinyin + English translation  │
├────────────────────────────────────────────────────────┤
│ 💬Daily 🧋Food & Café 🚇Travel 🛍️Shopping 💼Work 🗣️Free│  ← 6 Real-life Scenarios
├────────────────────────────────────────────────────────┤
│                   (Conversation Area)                  │
│  👩‍🏫 Tutor Chinese Bubble (Hanzi + Pinyin + English)    │
│  💡 Coaching Card: 🌟 Praise + 💡 Grammar Tip          │
│                    + ✨ Natural Expression (w/ Pinyin) │
│                              Your Mandarin / Pinyin →  │
├────────────────────────────────────────────────────────┤
│ 💡 Try Saying: [3-layer Starter Phrase Chips]          │  ← Tap any chip to practice
├────────────────────────────────────────────────────────┤
│ 🎙️ Live speech preview (pauses won't cut you off)      │
│ [🔊 Listen]  [🎤 Tap to Speak (Chinese)]  [✕]          │
│ [ Type Chinese characters or Pinyin (e.g., Ni hao)... ]│  ← Supports Hanzi or Pinyin
└────────────────────────────────────────────────────────┘
```

---

## 🔐 Privacy & Data Notice

1. **AI Conversation Data:** When using Free Cloud AI (Pollinations) or another cloud provider, your messages are sent directly from your browser to that third-party service. Do not enter passwords, IDs, financial details, or other sensitive personal information.
2. **Speech Recognition:** Voice input uses your browser's Web Speech API, which may send audio to the browser vendor's speech service (e.g., Google for Chrome).
3. **API Keys in `localStorage`:** Keys are stored locally in your browser's `localStorage` (separated per provider under `zh_ai_api_key_<provider>`), not in an encrypted vault. Avoid saving personal API keys on shared or public computers, and clear site data to remove them.
4. **Third-Party Availability:** Quotas, pricing, and policies of third-party AI providers are governed by their respective terms of service.

---

## 📁 Project Structure

```text
AI中文會話虛擬教師/
├── index.html             ← Main single-file web application (HTML + CSS + JS)
├── 吉妮(Jeny)老師.png      ← Jeny tutor portrait (must be in same folder as index.html)
├── 瀚思(Han's)老師.png     ← Han's tutor portrait (must be in same folder as index.html)
├── 啟動.bat                ← Windows one-click local server launcher (requires Python 3)
└── README.md              ← Documentation
```

---

## 🔧 FAQ & Troubleshooting

**Q: Clicking the microphone button does nothing or shows a permission error?**  
A: Make sure the URL starts with `https://` (GitHub Pages) or `http://localhost:8000` (via `啟動.bat`), **not** `file:///`. Click the lock/settings icon on the left side of your browser's address bar and set **Microphone** to **Allow**.

**Q: I don't hear any Mandarin voice, or Han's doesn't have a male voice?**  
A: Voice output depends on the Chinese TTS voices installed on your device/browser. **Microsoft Edge** (Windows/macOS) usually includes built-in Natural neural voices such as **HsiaoChen** / **YunJhe** (`zh-TW`) and **Xiaoxiao** / **Yunxi** (`zh-CN`). You can also install Chinese (Traditional or Simplified) speech packs in your OS settings and test them in **⚙️ Settings → Preview This Voice**.

**Q: The teacher portrait image doesn't load?**  
A: Confirm that `吉妮(Jeny)老師.png` and `瀚思(Han's)老師.png` are in the same directory as `index.html` (including on GitHub Pages) with exact filenames. Even if an image is missing, the app automatically displays a custom animated SVG tutor avatar.

**Q: Can I practice if I can't type Chinese characters yet?**  
A: Yes! Type Hanyu Pinyin directly into the bottom text box (e.g., `Ni hao, wo xiang he kafei` or `wo3 yao4 yi1 bei1 cha2`). Both the AI prompt and the offline simulator understand Pinyin and help convert it into proper Chinese characters.

**Q: On my iPhone, the microphone button sometimes stops picking up my voice for a few minutes. What can I do?**  
A: Safari on iPhone occasionally gets its audio system stuck right after the tutor finishes speaking. The app retries automatically, but if it keeps failing, tap the text box and use the 🎤 key on the iPhone keyboard to dictate Chinese (make sure **Settings → General → Keyboard → Enable Dictation** is on), then tap **Send**. Voice input usually recovers after a few minutes. Adding `?debug=1` to the page address shows a small diagnostic log at the top of the screen.

**Q: Does voice input work on iOS Safari or Firefox?**  
A: iOS Safari requires `https://` (GitHub Pages) and microphone permission enabled in iOS Settings → Safari. Browsers without Web Speech Recognition support (such as Firefox) can still use all features by typing Chinese characters or Pinyin.

---

## 🤝 Contributing

This project aims to provide a free, accessible Mandarin conversation partner for learners worldwide. Feedback on natural phrasing, Pinyin accuracy, learner pain points, and UI improvements is warmly welcomed.

---

## 📄 Usage & Copyright Notice

Created and shared freely for Mandarin Chinese learners for personal study, classroom demonstrations, and non-commercial educational use.

- Do not use this project or derivative versions for commercial profit, paid courses, or ad-monetized distribution without written permission from the author.
- Please retain original author attribution when sharing or redistributing.
- Third-party AI services remain subject to their own terms of service.

---

<div align="center">

Author: Charles Chao Han (`hanswisdom@gmail.com`)  
Made with 🏮 for Mandarin Chinese learners everywhere

</div>
