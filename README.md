Try my first Vietnamese rebadged Chatbot (")>

# <img src="icon.ico" width="32" height="32" alt="LiemAI Icon"> LiemAI — Evolution of a Custom AI Assistant (CLI & Web Studio)

![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Status](https://img.shields.io/badge/Status-Active-success)

> An open-source showcase tracking the architectural evolution of **LiemAI** (created by **Lương Minh Quân**) — from a minimalist command-line prototype (`v1.0`) to an Object-Oriented Multi-Model Terminal Studio (**LiemAI 3.0**), the **LiemAI Lumique 3** web experience, and the static, browser-based **LiemAI Aurius 3**.

### 🌐 Live Aurius 3 Deployment

Try **LiemAI Aurius 3** directly in your browser:

**[https://minhquanluong2137.github.io/LiemAI/](https://minhquanluong2137.github.io/LiemAI/)**

---

## 🚀 Architectural Evolution Roadmap

| Version | Edition Name | Core Architecture & Milestone Features |
| :--- | :--- | :--- |
| **v1.0** | `LiemAI 1.0` | Initial CLI prototype powered by Groq; basic request/response loop and trial question limit. |
| **v1.5** | `LiemAI 1.5` | Migrated to Gemini API; added multiline input (`input_handler.py`) and persistent `systemInstruction`. |
| **v2.0** | `LiemAI 2.0` | Real-time SSE Streaming, `rich` Markdown terminal UI, local file inspection (`/file`), and JSON session persistence (`/save`, `/load`, `/reset`). |
| **v2.1** | `LiemAI 2.1 Demo` | Unified event loop, HTTP Header API key security, Sliding Window context (`MAX_CONTEXT_TURNS`), and runtime `/key` & `/status` commands. |
| **v3.0 (CLI)** | **`LiemAI 3.0`** | **OOP Terminal Studio:** 4-class modular OOP design, Dual-Engine hot-swapping (Gemini + Groq), TCP connection pooling (`requests.Session`), `shlex` file path parser, `/undo`, `/history`, and Markdown report exporting (`/export`). |
| **v3.0 (Web)** | **`LiemAI Lumique 3`** | **Full-Stack Web Studio:** Modern browser GUI (Flask + Tailwind CSS + Marked.js + Highlight.js) in a sleek Soft Rose palette, featuring 3-mode theme switching (**🌙 Dark / ☀️ Light / ⚡ High Contrast**), **Personal Intelligence & Custom Skills** management, 1-click file attachments (`📎`), and a direct header shutdown button (`⏻ Exit`). |
| **Aurius 3 (Static Web)** | **`LiemAI Aurius 3`** | **Browser-Based AI Studio:** A dependency-light JavaScript application optimized for GitHub Pages, with Groq and Google Gemini BYOK support, live streaming, local browser settings, sessions and memory, custom skills, file attachments, Markdown export, dark/light themes, and responsive navigation. |

---

## 🖥️ Edition Overview

### 1. LiemAI Lumique 3 (Web Studio Edition)
Designed for a seamless, modern browser experience similar to leading web AI studios:
* **Direct Header Shutdown Button (`⏻ Exit`):** A compact button in the top-right header that cleanly terminates the Flask background process and Python runtime without touching the terminal.
* **3-Mode Dynamic Theming:** Switch seamlessly between **🌙 Dark**, **☀️ Light (soft & eye-friendly)**, and **⚡ High Contrast** modes, all styled in a refined Soft Rose accent palette.
* **Personal Intelligence & Custom Skills:** Define a persistent personal profile and toggle/manage modular skills (OOP & Clean Code, Novel Writing, Concise Answers, etc.) saved locally in `liemai_intelligence.json`.
* **1-Click File Attachments (`📎`):** Pick local files (`.java`, `.py`, `.md`, `.txt`, etc.) directly via native file explorer with live size badges before sending.
* **Real-Time SSE Streaming & Session Tools:** Smooth token streaming, automatic syntax highlighting, visual Free Tier quota meter (`0/5`), instant 👑 PREMIUM unlock, and 1-click Markdown (`.md`) transcript export.

### 2. LiemAI 3.0 (Terminal Studio - CLI Edition)
Built for developers who love fast, keyboard-centric terminal workflows:
* **Object-Oriented Architecture:** Clean separation of concerns across `LiemConfig`, `SessionManager`, `AIClient`, and `LiemAIApp`.
* **Rich TUI Dashboard:** Live status bar displaying active user, current model engine, temperature, context turns, auto-save state, and account tier.
* **Graceful Stream Interruption:** Press `Ctrl + C` mid-generation to stop a lengthy response cleanly without crashing the application.
* **Smart Sliding Context Window:** Automatically trims old messages while preserving strict `user`/`assistant` role alignment.

### 3. LiemAI Aurius 3 (Static Browser Edition)
[Launch LiemAI Aurius 3](https://minhquanluong2137.github.io/LiemAI/) — no Python server is required:
* **Static GitHub Pages Deployment:** Runs entirely as a browser application from `LiemAI_Aurius_3/`.
* **Dual-Provider BYOK:** Uses Groq or Google Gemini API keys supplied through the in-app settings panel.
* **Live Streaming Chat:** Streams model responses, supports Markdown and syntax-highlighted code blocks, and provides Undo/Reset controls.
* **Local Workspace:** Stores settings and conversations in browser local storage, with JSON session import/save and Markdown transcript export.
* **Personal Intelligence:** Supports a persistent personal memory profile and toggleable custom skills.
* **Files and Conversations:** Attaches local files through the picker or drag-and-drop, and keeps the recent-session list available from the sidebar.
* **Privacy-Friendly Configuration:** API keys and preferences remain in the current browser and are not sent to a LiemAI-hosted server.

---

## 🛠️ Installation & Quick Start

### 1. Environment Configuration (`.env`)
Create a `.env` file in the project root directory with your API credentials:

```env
GEMINI_API_KEY_V20=your_google_gemini_api_key_here
API_KEY_V10=your_groq_api_key_here
```

### 2. System Prompt Configuration (`prompt_v30.txt`)
Create a `prompt_v30.txt` file in the project root to define LiemAI's behavior. The public Python source files do not embed personal or creator details; keep any private prompt content in this ignored file or in `.env`.

> **Important:** Include `{name}` wherever the validated current user's name should be inserted.

Example template for `prompt_v30.txt`:
```text
You are LiemAI, a helpful AI assistant chatting with {name}.
Treat {name} as the current conversation user.
Respond accurately, clearly, and in the user's language.
```
The apps prefer `LIEMAI_SYSTEM_PROMPT` (or `SYS_PROMPT`) from `.env` when set; otherwise, they load `prompt_v30.txt`. If neither is configured, they use a minimal fallback prompt with no personal details.

### 3. Launch Your Preferred Edition

* **To open LiemAI Aurius 3 (Static Browser Edition):**

  [https://minhquanluong2137.github.io/LiemAI/](https://minhquanluong2137.github.io/LiemAI/)

  API keys are entered locally in the app's settings panel. No Python server or external LiemAI backend is required.

* **To launch LiemAI Lumique 3 (Web Studio):**
  ```bash
  python LiemAI_Lumique_3.py
  ```
  *(Your default browser will automatically open at `[http://127.0.0.1:5000](http://127.0.0.1:5000)`)*

* **To launch LiemAI 3.0 (Terminal CLI):**
  ```bash
  python LiemAI_3.0.py
  ```


⌨️ LiemAI 3.0 Integrated Slash Commands (CLI)

Execute these commands directly inside the terminal prompt:

| Command | Syntax | Description |
| :--- | :--- | :--- |
| **Attach File** | `/file "<path>" [prompt]` | Reads a local file (supports spaces in paths) and attaches its content to your query. |
| **Switch Model** | `/model` | Hot-swaps between Gemini 4 Argon, Gemini 3.6/3.5 Flash, and Groq Qwen 3.8 27B. |
| **Temperature** | `/temp <0.0 - 2.0>` | Adjusts response creativity in real time. |
| **Undo Turn** | `/undo` | Removes the most recent question-and-answer pair from active memory. |
| **View Memory** | `/history` | Displays a formatted summary table of all messages in the current context window. |
| **Export Report** | `/export [filename.md]` | Exports the full conversation history into a clean Markdown document. |
| **Save Session** | `/save [filename.json]` | Saves the active conversation state into a JSON file. |
| **Load Session** | `/load <filename.json>` | Restores a previously saved JSON session (backward-compatible with v2.0/v2.1). |
| **Unlock Pro** | `/key [secret_key]` | Upgrades the current session from Free Trial to unlimited PREMIUM. |
| **System Status** | `/status` / `/help` | Displays the status bar or opens the interactive command reference table. |
| **Clear Memory** | `/reset` | Flushes context memory to start a fresh conversation. |
| **Safe Exit** | `esc` or `throat` | Gracefully closes the session. |
### ⚠️ Disclaimer & Acknowledgments

#### Disclaimer
> **Notice:** *LiemAI is an independent, non-commercial project developed by Lương Minh Quân solely for educational, research, and personal experimentation purposes.*

* This software is distributed on an **"AS IS" basis**, without warranties or conditions of any kind, either express or implied.
* The author assumes no liability or responsibility for API billing, rate limits, token consumption, or any outputs/hallucinations generated by the underlying AI models.
* Users are responsible for managing their own API credentials and adhering to the respective provider's terms of service.

#### Special Thanks
* Heartfelt gratitude to **Google** and the **Google AI Studio** team for providing the high-performance Gemini models and streaming infrastructure powering LiemAI.
* Big thanks to **Groq** for delivering the lightning-fast LPU inference engine that powered the original LiemAI 1.0 prototype and the Dual-Engine mode in v3.0.
* Appreciation to the open-source communities behind Python and web libraries including `rich`, `flask`, `requests`, `python-dotenv`, **Tailwind CSS**, **Marked.js**, and **Highlight.js**.

---

<div align="center">

### 🤖 LiemAI

Fun. Useful. Open.

Built with passion for learning, productivity, and creativity.

Copyright © 2026 MinhQuan Luong

Licensed under the MIT License.

</div>
