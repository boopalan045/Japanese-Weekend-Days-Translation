# 🎙️ AI Live Voice Call & Roleplay Assessment Guide
## Complete Hands-Free Spoken Japanese Roleplay & Keigo Evaluation Engine

This guide explains the AI speech recognition, synthesis, and scoring engines built into `index.html`.

---

## 🚀 1. Continuous Live Voice Call (Voice-Only Mode)

### How It Works
* Click the green **`📞 通話開始 (Start Live Call)`** button at the top header or floating control bar.
* The system connects to a hands-free conversational loop:
  1. **AI Speaks First:** The AI acts as your senior colleague, client, or receptionist and speaks its line in natural Japanese (using Web Speech Synthesis `ja-JP`).
  2. **Microphone Auto-Arms:** As soon as the AI finishes speaking, the microphone activates automatically with a subtle visual pulse. There is zero need to click a record button.
  3. **Real-Time Speech Recognition:** You speak your Japanese reply. The system transcribes your speech in real time.
  4. **Auto-Detection of Silence:** When you finish speaking (1.4 seconds of silence), the engine automatically ends recording, runs the multi-dimensional evaluation, and either speaks feedback or delivers the partner's next line.
* To pause or hang up at any time, tap **`⏹️ 通話終了 (Hang Up)`**.

---

## 🎯 2. Single-Dialogue "Full Auto AI Test" (完全自動 AI試験)

Inside every conversation card in `index.html`, you will find an amber **`⚡ 完全自動 AI試験`** button:
1. **Trigger:** Click the button on any conversation you want to test.
2. **Audio Prompt:** The browser reads the conversation setup and partner line.
3. **Your Turn:** The mic opens automatically. Speak the target line in Japanese.
4. **Immediate Verdict:**
   * Radar metrics appear with **Keigo Accuracy (%)**, **Corporate Politeness (%)**, and **Fluency (%)**.
   * The AI gives specific feedback on missing particles, verb conjugations, and humble/honorific mismatches.
   * The AI verbally announces the result (e.g., *"素晴らしい敬語です！"* or *"惜しいです。文末の表現を確認しましょう"*).

---

## 🔍 3. Kanji & Vocabulary Inspector (Hover / Highlight Rule)

### Instant Kanji Analysis
Whenever you encounter an unfamiliar Kanji or compound word:
* **Simply highlight or select the Japanese text** anywhere on the screen.
* The right sidebar instantly opens and renders:
  * **English Meanings**
  * **Hiragana Reading**
  * **JLPT Level (N5 to N1)**
  * **On'yomi (音読み) & Kun'yomi (訓読み)**
  * **Business Usage Examples & Collocations**
* On mobile devices, tapping any underlined word opens the same bottom-sheet inspector.

---

## 🧠 4. AI Evaluation Engine Architecture

### Hybrid Offline & Online Architecture
* **Offline High-Precision Engine:**
  * Uses Bigram Sorensen-Dice similarity, phoneme-level Levenshtein distance, and a strict Keigo vocabulary matrix (`謙譲語`, `尊敬語`, `丁寧語`, `クッション言葉`).
  * Works 100% offline with zero external network dependencies and sub-50ms latency.
* **Optional Cloud Gemini AI:**
  * If you click **`⚙️ AI設定`** and enter your Google Gemini API key (`gemini-1.5-flash` or `gemini-2.0-flash`), the system seamlessly upgrades to live generative LLM evaluations, providing deep linguistic coaching and custom situational banter.

---

## 📱 5. Recommended Browsers

* **Google Chrome / Microsoft Edge (Desktop & Android):** Full continuous Web Speech Recognition (`webkitSpeechRecognition`) and high-definition Japanese neural voices.
* **Apple Safari (macOS & iOS):** Supported. Note that iOS requires the initial microphone permission grant upon starting the call.
