# 🌙 DreamFlow — AI Dream Interpretation & Video Generator

DreamFlow is an **n8n-powered AI workflow** that takes a **Telegram voice message describing a dream**, analyzes its psychological meaning, and generates a **cinematic AI video** visualizing the dream — fully automated end to end.

---

## ✨ Features

* 🎙 Accepts dream narration as **Telegram voice messages**
* 🧠 Generates a **psychological interpretation** of the dream
* 🎬 Creates a **cinematic, hyper-realistic AI video** of the dream
* 📩 Sends the video with meaning back to the user on Telegram
* 🔒 No sensitive data stored inside the workflow JSON

---

## 🧩 Workflow Overview

```text
Telegram Voice Message
        ↓
Download Audio (Telegram)
        ↓
Speech-to-Text (Gemini)
        ↓
Dream Interpretation (Gemini)
        ↓
Prompt Processing (JavaScript)
        ↓
Video Generation (Veo)
        ↓
Send Video to Telegram
```

---

## 🔧 Tech Stack

* **Automation**: n8n
* **Messaging**: Telegram Bot API
* **AI Models**

  * **Gemini 2.5 Pro** — Audio transcription
  * **Gemini 2.5 Flash** — Dream analysis & prompt generation
  * **Veo 3** — Cinematic video generation
* **Logic Layer**: JavaScript (n8n Code node)

---

## 📂 Workflow Nodes

| Node                   | Purpose                                  |
| ---------------------- | ---------------------------------------- |
| Telegram Trigger       | Listens for incoming voice messages      |
| Get a File             | Downloads the Telegram voice note        |
| Transcribe a Recording | Converts audio to text using Gemini      |
| Message a Model        | Generates dream meaning and video prompt |
| Code in JavaScript     | Parses structured AI JSON safely         |
| Generate a Video       | Creates cinematic dream video            |
| Send a Video           | Sends video + caption back to Telegram   |

---

## 🧠 AI Output Contract

The AI model is instructed to return **strict JSON only**:

```json
{
  "meaning": "A short psychological interpretation of the dream",
  "video_prompt": "A cinematic, hyper-realistic scene description of the dream"
}
```

### Why this matters

* Ensures predictable parsing
* Prevents markdown or hallucinated output
* Keeps automation stable and production-safe

---

## 🔐 Security & Privacy

* All API keys are stored in **n8n Credentials**
* No secrets are embedded in the workflow JSON
* No dream data is stored or logged
* Audio is processed only during execution

---

## 🚀 Setup Instructions

1. Install **n8n**
2. Create a **Telegram Bot** using BotFather
3. Generate **Google Gemini API credentials**
4. Import the DreamFlow workflow JSON into n8n
5. Connect Telegram and Gemini credentials
6. Activate the workflow
7. Send a voice message to your Telegram bot 🎙️

---

## 🎯 Use Cases

* Dream journaling bots
* Mental wellness & reflection tools
* Creative AI automation demos
* AI storytelling pipelines
* Telegram-based AI assistants

---

## 🛠 Customization Ideas

* Store dream history in a database
* Add multilingual support
* Generate images instead of videos
* Add text-based dream input
* Enhance psychological depth or tone

---

## ⭐ Built With

**n8n · Google Gemini · Telegram · Veo**
