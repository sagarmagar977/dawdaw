# Project Master Plan: AI Hybrid Workspace & Custom DAW

## 1. Executive Summary & Vision
You have two massive, exciting ideas that can either live as separate tools or merge into an ultimate creative production suite:
1. **The AI Hybrid Assistant & Automation Engine:** A local/offline-capable hybrid desktop and mobile app with a chatbot that reads multiple PDFs, searches the web, connects to local LLMs or the **Antigravity IDE** as its backend, and uses **screen-overlay computer vision/UI automation** to control external software like **FL Studio** via natural language commands.
2. **The Hybrid Web & Mobile DAW (FL Studio + Koala Sampler):** A custom cross-platform Digital Audio Workstation (Web + Android) featuring a timeline/playlist, live Koala-style performance pads, BPM/key detection, pitch-preserving time-stretching, choke groups, a MIDI piano roll, and an **AI Beat & Melody Generator** that arranges your own imported samples.

---

## 2. Feasibility Analysis: Can We Do All of This?
**Yes—100%.** Every single feature you described is technically achievable using modern web, desktop, and AI technologies. Below is how each piece works under the hood.

---

## 3. Architecture Part A: The AI & Antigravity Backend

### A. Hybrid App Architecture (Offline + Desktop/Mobile)
* **Framework:** Use **Tauri** (Rust + Web) or **Electron** for Desktop (Windows/macOS), and **Capacitor** for Android. This lets you write the UI **once** (React/TypeScript) and deploy it as a fast local web app, a native PC installer, and an Android app.
* **Multi-PDF & Web Research Chatbot:**
  * **Local RAG (Retrieval-Augmented Generation):** Use local vector storage (like `LanceDB` or `SQLite-vss`) so you can drop in dozens of PDFs, ask questions, get suggestions, and work completely **offline**.
  * **Web Search Toggle:** When online, route queries through a search API (like Tavily or DuckDuckGo) to pull live internet data.

### B. Connecting to Antigravity IDE vs. Local LLM APIs
You asked whether to use Antigravity as the backend, a local LLM API, or a prompt-bridge tool. Here is the best approach:
* **Local LLM API (Ollama / LM Studio):** For instant, offline responses inside your chatbot and DAW (like generating MIDI patterns or answering PDF questions), connect directly to a local API (`http://localhost:11434`). It is fast, private, and requires zero UI overhead.
* **Antigravity IDE Bridge (Headless / Prompt-Forwarding):** If you want Antigravity's agentic coding capabilities to build features, write scripts, or manage files:
  * **CLI / Local Server Bridge:** Run a lightweight local Node.js/Python bridge service. When you type a command in your frontend, the bridge forwards the prompt to Antigravity's workspace/CLI or uses an automated prompt-injector to trigger Antigravity agents, returning the output back to your app.

### C. FL Studio Screen Overlay & Human-Like Control
Can an AI look at FL Studio and control it like a human? **Yes.**
* **How it works:**
  1. **Transparent Click-Through Overlay:** Built with Tauri/Electron (`alwaysOnTop: true`, `transparent: true`) that draws bounding boxes, status indicators, and a command bar right over FL Studio.
  2. **Vision + Action Loop:** When you say *"Route Kick to Mixer Track 1 and add Fruity Parametric EQ 2"*, a background Python agent takes a screenshot, uses a Vision-Language Model (or UI template matching) to locate FL Studio's buttons/menus, and executes precise mouse/keyboard actions (`pyautogui` / Windows UI Automation).
  3. **FL Studio MIDI Scripting API (Bonus Pro Tip):** FL Studio has an official built-in **Python MIDI Scripting API**. Pairing screen vision with FL Studio's Python API gives you 100% deterministic control over the Mixer, Channel Rack, Transport, and Playlist without ever misclicking.

---

## 4. Architecture Part B: The Custom Hybrid DAW (FL Studio + Koala Style)

You want a DAW that merges **FL Studio's Playlist & Piano Roll** with **Koala Sampler's tactile live pads and resampling workflow**—available on both **Web** and **Android**.

### A. Core Audio Engine (Web Audio API + C++/WASM)
To run smoothly in a browser *and* on an Android WebView/Capacitor app without lag:
* **Audio Core:** Web Audio API + **AudioWorklets** (custom low-latency audio threads).
* **Time-Stretching & Pitch Shifting (Like FL's `e3 generic` / `Stretch` mode):**
  * Integrate **Rubber Band Library** or **SoundTouchJS** compiled to **WebAssembly (WASM)**.
  * **Capabilities:** Drag the edge of any audio clip on the timeline to stretch/compress it to fit the project BPM **without changing its pitch**, or shift pitch/formants independently without changing tempo.

### B. Smart Sample Analysis & Processing
* **Auto-Detection on Import:**
  * **BPM Detection:** Onset-strength peak detection algorithm.
  * **Musical Key & Scale Detection:** Chromagram pitch-class profiling (detects Major/Minor scales).
  * **Auto-Normalization & Trimming:** Peak amplitude scanning to normalize volume to $0\text{ dB}$ (or target LUFS), plus silence-threshold auto-trimming.

### C. The Dual-Mode Workflow (Playlist Mode $\leftrightarrow$ Koala Live Pad Mode)
Your DAW will feature a seamless toggle between two main views that share the exact same audio pool:

| Feature | Playlist / Timeline View (FL Style) | Live Sampler View (Koala Style) |
| :--- | :--- | :--- |
| **Arrangement** | Multi-track timeline with zoom, snap-to-grid, razor cut, slip-edit, fade-in/out handles, and volume automation curves. | 16/32/64 tactile trigger pads organized into color-coded banks. |
| **Choke Groups** | Assign clips or tracks to **Choke Group 1–16**. If Sound 6 plays in Bar 1 and Sound 8 triggers in Bar 2 (same choke group), Sound 6 immediately mutes or smoothly micro-fades out (preventing frequency clash/bleed). | Classic MPC/Koala choke behavior: hitting Pad 8 instantly cuts off Pad 6 (essential for open/closed hi-hats and 808s). |
| **Looping & Resampling** | Select any bar range (e.g., 4 or 8 bars) to loop. Bounce/resampling exports the loop directly back into a pad or timeline track. | **Live Resampling:** Record your live pad finger-drumming + FX directly into a new pad slot on the fly. |

### D. Structured Group Architecture & AI Beat/Pattern Generator
You described a smart, slot-based instrument grouping system where an AI helps arrange your own sounds:
* **Dedicated Group Slots:**
  1. **Drums Group:** Dedicated sub-slots for `Kick`, `Snare/Clap`, `Closed Hat`, `Open Hat`, `Percussion/FX`.
  2. **Bassline Group:** Sub-bass / 808 / Synth Bass slots.
  3. **Melody Group:** Lead, Chords, Plucks, Pads.
  4. **Ear Candy / FX Group:** Risers, sweeps, vocal chops, textures.
* **How the AI Pattern & Beat Generator Works:**
  1. You load your own samples into the slots (or let the AI pick matching samples from your library based on Key & BPM).
  2. You pick a **Genre/Vibe** (e.g., Trap, Boom Bap, Lo-Fi, House, Drill) and **Bar Length** (4, 8, 16 bars).
  3. The ML/Algorithmic engine generates MIDI/trigger patterns for your Kick, Snare, Hats, Bass, and Ear Candy, placing them directly onto the **Timeline** and **Piano Roll**—while ensuring Kick and 808 rhythms complement each other without clashing.

### E. MIDI Piano Roll & Sample-to-MIDI
* **Piano Roll:** Full grid editor with velocity lanes, scale highlighting (auto-locked to the detected key of your sample), ghost notes from other groups, and chord stamp tools.
* **Audio-to-MIDI Extraction:** Drop a melodic audio sample into the Melody Group $\rightarrow$ run a pitch-tracking algorithm (**Basic Pitch** by Spotify / CREPE in WASM) $\rightarrow$ automatically extracts the notes and rhythm into the Piano Roll so you can edit or layer new sounds onto it.

---

## 5. Recommended Tech Stack

| Layer | Recommended Technology | Why? |
| :--- | :--- | :--- |
| **Frontend UI** | React + TypeScript + Tailwind CSS + HTML5 Canvas | High-performance rendering for waveforms, timeline zooming, and piano roll grids. |
| **Desktop & Mobile Wrapper** | **Tauri** (PC) + **Capacitor** (Android) | Native file-system access, offline capability, tiny bundle size, and mobile WebView support. |
| **DSP & Audio Engine** | Web Audio API + AudioWorklets + **RubberBand WASM** | Glitch-free pitch shifting, time-stretching, fades, and low-latency pad triggering. |
| **AI / ML Audio Models** | `Spotify Basic Pitch` (ONNX/WASM) + `Essentia.js` | Runs 100% locally in-browser/app for BPM, Key detection, and Audio-to-MIDI. |
| **LLM & PDF Backend** | Python (`FastAPI`) + `Ollama` + `LanceDB` | Handles multi-PDF indexing, web search, and bridges prompts to Antigravity IDE. |
| **FL Studio Automation** | Python (`pyautogui` + `mss` screen capture + FL MIDI API) | Transparent overlay + vision-guided UI automation + direct MIDI scripting. |

---

## 6. Phased Development Roadmap

To avoid getting overwhelmed, build this in **4 clear phases**:

* **Phase 1: The Web DAW Core (MVP)**
  * Build the Timeline/Playlist + Koala Pad Grid toggle.
  * Implement sample import, BPM/Key detection, waveform rendering, trim/cut, fade-in/out, Choke Groups, and WASM time-stretching.
* **Phase 2: Piano Roll & AI Beat/Pattern Generator**
  * Add the Group system (Drums, Bass, Melody, Ear Candy).
  * Build the MIDI Piano Roll with scale-locking and the rule/ML-based rhythm/melody generator.
  * Package the app for **Android** (via Capacitor) and **Desktop** (via Tauri).
* **Phase 3: Multi-PDF RAG Chatbot & Antigravity Bridge**
  * Add the slide-out AI Assistant drawer supporting multi-PDF ingestion, offline local LLM queries, web search, and prompt forwarding to Antigravity IDE.
* **Phase 4: FL Studio Overlay & Automation Agent**
  * Build the transparent desktop overlay mode that watches FL Studio and executes commands via screen vision + FL Studio's Python MIDI API.

---

## 7. Next Steps: Visual Mockup & Interactive Prototype
Yes! I can build **both** for you right here:
1. **A UI Wireframe / Visual Reference** mapping out the exact screen layout (Playlist + Koala Pads + Choke Group controls + AI Assistant sidebar).
2. **A Working Interactive Web DAW Prototype** right in your browser (where you can drag/drop real audio files, test BPM/Key detection, trigger Koala pads, test Choke Groups, stretch clips on a timeline, and generate drum patterns).

**Which would you like to start with first—the interactive Web DAW prototype or the visual UI wireframe?**