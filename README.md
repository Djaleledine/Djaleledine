# Djaleledine — Full-Spectrum Builder: Games, 3D WebGPU, ERPs, Mobile, Audio DSP & Local-First AI

> **Software shouldn't just be dry plumbing—it should be fast, visual, interactive, and genuinely useful.**  
> I build complete, modern, open-source products across the entire computing stack: custom C++20 games, Rust 3D WebGPU studios, full AI-assisted ERPs, local-first multiplayer webapps, offline mobile super-apps, real-time audio synths, and local AI creative tools.

---

## Full-Spectrum Stack Overview

| Domain | What I Build With |
| :--- | :--- |
| **Games & Real-Time C/C++** | `C++20`, `C17`, `SDL3`, `Vulkan` / `OpenGL`, Custom ECS, SIMD Physics, Lockstep Netcode |
| **3D & WebGPU Graphics** | `Rust`, `wgpu` / `Bevy`, `WGSL` Compute Shaders, `WASM`, 3D Gaussian Splatting, PBR/SSGI |
| **Enterprise & Full-Stack Web** | `TypeScript`, `Next.js`, `React`, `Go`, `Rust`, `PostgreSQL` (RLS), `WebAssembly` Plugins, `Docker` |
| **Local-First Mobile** | `Flutter` (`Dart`), `Rust FFI` (`flutter_rust_bridge`), `SQLCipher`, On-Device `ONNX`/`TFLite`, P2P CRDTs |
| **AI/ML & Creative Media** | `PyTorch`, `ONNX Runtime`, `Whisper`, `Demucs`, `FFmpeg`, `pgvector`, MCP Multi-Agent Systems |
| **Audio DSP & Hardware** | Lock-Free `C17`/`C++20` Audio Kernels, `WASM AudioWorklet`, `WebRTC`, `ESP32` / `Raspberry Pi` |

---

## The 10 Flagship Open-Source Projects

| # | Project | Category | Primary Stack | What It Replaces / Solves | Horizon |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **01** | [**Aetherfall**](#01-aetherfall--destructible-voxel--falling-sand-action-factory-game) | C++20 Indie Game | `C++20`, `C`, `SDL3`, `Vulkan` | *Noita × Factorio × Terraria* with 100% destructible physics & co-op | 6–10 mo |
| **02** | [**LumenSpace**](#02-lumenspace--real-time-3d-world-interior-designer--gaussian-splatting-studio) | Rust 3D / WebGPU Studio | `Rust`, `wgpu`, `WGSL`, `WASM` | Open-source *Spline × SketchUp × Phone-to-3D Gaussian Splatting* | 6–9 mo |
| **03** | [**NexoERP**](#03-nexoerp--complete-modern-erp-offline-pos--ai-business-copilot) | Complete ERP + AI | `Next.js`, `Go`/`Rust`, `Postgres` | Modern alternative to Odoo Enterprise / NetSuite with AI copilot & offline POS | 8–12 mo |
| **04** | [**VeloCanvas**](#04-velocanvas--multiplayer-local-first-infinite-mixed-media-workspace) | Local-First WebApp | `Next.js`, `Rust/WASM`, `CRDTs` | Open-source local-first *Miro × Notion × Heptabase* at 60 FPS | 5–8 mo |
| **05** | [**Kora**](#05-kora--privacy-first-finance-on-device-ocr--p2p-family-mobile-super-app) | Mobile App + On-Device AI | `Flutter`, `Rust FFI`, `ONNX` | Zero-cloud finance, receipt OCR, habits & P2P family sync | 5–7 mo |
| **06** | [**CutFlow Studio**](#06-cutflow-studio--local-first-ai-video-editor-auto-clipper--dubbing-studio) | Local AI Video App | `Rust`/`Tauri`, `FFmpeg`, `PyTorch` | Local-first *Descript × CapCut × OpusClip* with zero watermarks | 6–9 mo |
| **07** | [**SynapseOS**](#07-synapseos--visual-multi-agent-mission-control--self-hosted-ai-workspace) | AI Agent Workspace | `Next.js`, `Python`, `Rust`, `MCP` | Visual node-graph command center for autonomous coding/research agents | 5–8 mo |
| **08** | [**HarmoniaDSP**](#08-harmoniadsp--modular-synth-ai-stem-splitter--browser-collaborative-daw) | C/C++ Audio & Music App | `C17`/`C++20`, `WASM`, `ONNX` | *Ableton × Teenage Engineering × Browser Jam Studio* | 6–9 mo |
| **09** | [**OmniDeck**](#09-omnideck--sub-10ms-native-command-bar-semantic-file-search--plugin-launcher) | Native Desktop Utility | `Rust`, `Tantivy`, `ONNX`, `WASM` | Open-source *Raycast × Everything Search × Local AI Spotlight* | 4–6 mo |
| **10** | [**AeroSim**](#10-aerosim--interactive-3d-drone--robotics-rl-playground-with-hardware-export) | 3D Robotics + ML + Embedded | `Rust`/`C++`, `PyTorch RL`, `ESP32` | Interactive 3D drone/rover RL sandbox that exports to real hardware | 6–10 mo |

---

## Deep Project Blueprints

### 01. Aetherfall — Destructible Voxel & Falling-Sand Action-Factory Game
> **Category:** Custom C++20/C Indie Game · **Stack:** `C++20`, `C17`, `SDL3`, `Vulkan` / `OpenGL`, `Lua` (modding)

- **Why Open Source Needs This Right Now:** Open-source games rarely push modern custom-engine tech with *Noita*-style per-pixel physics AND *Factorio*-style automation. Most OSS games wrap Unity/Godot for small demos instead of showing what a lean, blazing-fast custom C++20 engine can feel like.
- **What You Can Actually Do With It:**
  - Blow open subterranean caverns where **every single pixel/voxel obeys physics**: water floods mineshafts, oil catches fire, acid eats through steel, steam rises and condenses, and conductive copper veins power automated smelters and turrets.
  - Play **co-op multiplayer** with a friend, or open the **built-in live level & mod editor** to paint materials, script custom spells/machines, and see changes instantly without restarting.
- **Under the Hood (The Serious Engineering Complexity):**
  - Custom data-oriented Entity Component System (ECS) + custom slab/arena memory pools (zero GC pauses, locked 60–144 FPS).
  - Multithreaded SIMD cellular-automata chunk simulation (`64×64` dirty-rect active chunks).
  - 2D/2.5D GPU raymarched dynamic lighting, fire glow, and real-time soft shadows.
  - Deterministic lockstep/rollback multiplayer netcode + hot-reloadable modding API.
- **Phased Roadmap:**
  - *Alpha (Months 1–3):* Playable falling-sand physics sandbox, player movement, dynamic lighting, 20+ interacting elements.
  - *Beta (Months 4–6):* Automated conveyors/pipes/circuits, enemies, procedural biomes, in-game level editor.
  - *v1.0 (Months 7–10):* Deterministic co-op multiplayer, mod workshop support, full boss progression & steam-ready polish.

---

### 02. LumenSpace — Real-Time 3D World, Interior Designer & Gaussian Splatting Studio
> **Category:** Rust 3D & WebGPU Creative Studio · **Stack:** `Rust`, `wgpu` (`Bevy` / custom render graph), `WGSL`, `WASM`, `TypeScript`

- **Why Open Source Needs This Right Now:** Proprietary tools like *Spline* and *SketchUp* lock 3D scenes behind cloud paywalls, while *Blender* is intimidating for quick interactive architectural/product staging. Meanwhile, **3D Gaussian Splatting** (turning phone videos into photorealistic 3D scenes) is exploding, yet open source lacks a unified studio where you can mix real-world 3D scans with editable PBR 3D objects right in the browser.
- **What You Can Actually Do With It:**
  - Import a **phone-captured 3D Gaussian Splat** of a real room, storefront, or street alongside standard `glTF`/`USDZ` 3D models.
  - Drag-and-drop furniture, lights, and materials with snapping gizmos; drag a **time-of-day sun slider** to watch realistic shadows and bounce light shift across the room.
  - Walk through in first-person FPS mode and **export a single interactive WebGPU link** anyone can open in Chrome/Edge/Safari.
- **Under the Hood (The Serious Engineering Complexity):**
  - GPU radix sorting for real-time 3D Gaussian Splatting rendered inside `WGSL` compute/fragment shaders.
  - Physically-Based Rendering (PBR) + screen-space global illumination (SSGI) & reflections in `wgpu`.
  - Smooth 3D transform gizmos, raycast picking, undo/redo command history, and cross-compilation to both native desktop and `WASM` + `WebGPU`.
- **Phased Roadmap:**
  - *Alpha (Months 1–3):* Native + browser `wgpu` viewport, `glTF` loader, PBR lighting, and transform gizmos.
  - *Beta (Months 4–6):* Real-time WGSL 3D Gaussian Splatting renderer + material editor + sun/sky simulation.
  - *v1.0 (Months 7–9):* First-person walkthrough mode, one-click shareable web viewer bundle, and asset library.

---

### 03. NexoERP — Complete Modern ERP, Offline POS & AI Business Copilot
> **Category:** Complete Enterprise WebApp + AI · **Stack:** `TypeScript`, `Next.js`, `Go` / `Rust` (core ledger), `PostgreSQL` (RLS), `WebAssembly` (`wasmtime`), `Docker`

- **Why Open Source Needs This Right Now:** Small and mid-sized businesses hate choosing between bloated, ugly legacy ERPs (*Odoo Community* / *ERPNext* requiring expensive consultants) and expensive SaaS lock-in (*NetSuite*, *Shopify POS*). Open source desperately needs an **ERP with Linear/Stripe-level UX, true offline POS, regional tax packs, and a built-in AI copilot that actually understands your business numbers**.
- **What You Can Actually Do With It:**
  - **All-in-One Business Suite:** Double-entry Accounting & live P&L/cashflow charts, Multi-Warehouse Inventory & Barcode Scanning, **Offline-Capable Retail/Restaurant POS**, CRM & Quotes-to-Invoices, HR/Payroll, and Manufacturing (BOM/MRP).
  - **Pluggable Country Tax Packs:** Drop in sandboxed tax rules (e.g., Algeria/MENA TVA & timbre fiscal, EU VAT/Factur-X, US sales tax) without touching core code.
  - **AI Business Copilot:** Ask *"Which SKUs will stock out in 30 days? Draft purchase orders for the cheapest suppliers and explain why our Q3 margin dropped."*
- **Under the Hood (The Serious Engineering Complexity):**
  - Immutable double-entry General Ledger (`sum(debits) == sum(credits)`) enforced at both application and PostgreSQL constraint levels.
  - Concurrency-safe stock reservations + `FIFO`/`WAC` inventory valuation (zero overselling under parallel POS checkouts).
  - PostgreSQL Row-Level Security (RLS) multi-tenancy + sandboxed `wasmtime` country-tax plugins + local IndexedDB POS sync queue.
- **Phased Roadmap:**
  - *Alpha (Months 1–4):* Auth/RLS, Chart of Accounts, General Ledger, Products/Warehouses, Invoicing & clean Next.js UI.
  - *Beta (Months 5–8):* Offline-first POS mode, Procurement, FIFO/WAC costing, and `wasmtime` tax plugin engine.
  - *v1.0 (Months 9–12):* HR/Payroll, Manufacturing MRP, AI Business Copilot (grounded SQL/RAG), and one-command Docker deployment.

---

### 04. VeloCanvas — Multiplayer Local-First Infinite Mixed-Media Workspace
> **Category:** Interactive Full-Stack WebApp · **Stack:** `TypeScript`, `Next.js`, `Rust` (`WASM`), `WebGL`/`Canvas2D`, `CRDTs` (`Yjs`/`Loro`), `IndexedDB`

- **Why Open Source Needs This Right Now:** *Miro*, *Figma*, and *Notion* are cloud-only—if your internet drops or they raise prices, your visual brain is locked away. Existing open-source whiteboards choke when you drop 50 PDFs, videos, and thousands of cards onto one board.
- **What You Can Actually Do With It:**
  - Pan and zoom across an **infinite 60 FPS canvas** where you drop PDFs, videos, voice notes, vector sketches, Kanban boards, Markdown docs, and **live runnable code blocks** side by side.
  - **Real-time multiplayer cursors & co-editing** with teammates, plus **offline-first local semantic search** (*"find that architecture diagram I sketched near the Redis notes"*).
- **Under the Hood (The Serious Engineering Complexity):**
  - Rust compiled to `WASM` powering an R-tree/quadtree spatial index and viewport culling so 10,000+ rich nodes stay locked at 60 FPS.
  - Conflict-free replicated data types (`CRDTs`) for zero-conflict offline editing + instant merge when reconnecting.
  - Local IndexedDB storage + optional lightweight self-hosted WebSocket sync relay + local vector embeddings for offline search.
- **Phased Roadmap:**
  - *Alpha (Months 1–2):* Rust-WASM spatial canvas, sticky notes, vector drawing, Markdown cards, local IndexedDB persistence.
  - *Beta (Months 3–5):* PDF/video/code-cell embeds, live multiplayer cursors via CRDTs, self-hosted sync server.
  - *v1.0 (Months 6–8):* Offline semantic search, presentation/frame mode, and export to static HTML/Markdown.

---

### 05. Kora — Privacy-First Finance, On-Device OCR & P2P Family Mobile Super-App
> **Category:** Cross-Platform Mobile App + On-Device ML · **Stack:** `Flutter` (`Dart`), `Rust` (`flutter_rust_bridge`), `SQLCipher`, `ONNX` / `TFLite`, `Noise` P2P

- **Why Open Source Needs This Right Now:** Nearly every modern finance/habit mobile app sells your spending data, forces a $10/mo subscription, and breaks completely without internet or a Firebase server.
- **What You Can Actually Do With It:**
  - **Snap a photo of any paper receipt or bank slip** → on-device AI extracts merchant, line items, currency, and category in `<1 second` with zero cloud upload.
  - Track multi-currency wallets, shared household budgets, split bills, savings goals, and daily habit/fitness streaks with silky 120 Hz charts.
  - **Sync directly phone-to-phone** with your partner/family over local Wi-Fi or encrypted relay—no central server ever sees your financial data.
- **Under the Hood (The Serious Engineering Complexity):**
  - Flutter adaptive Material 3 / Cupertino UI paired with a shared Rust core via `flutter_rust_bridge`.
  - On-device quantized `ONNX`/`TFLite` receipt OCR + text classification models running smoothly on mobile NPUs/CPUs.
  - End-to-end encrypted (`Noise` protocol) delta-state CRDT sync over LAN mDNS / peer relay + `SQLCipher` local database encryption + biometric lock.
- **Phased Roadmap:**
  - *Alpha (Months 1–2):* Encrypted local wallets, budgets, multi-currency tracker, and interactive Flutter charts.
  - *Beta (Months 3–5):* Camera on-device receipt OCR + automatic categorization + habit/goal tracker.
  - *v1.0 (Months 6–7):* Encrypted P2P family sync, CSV/PDF export, and full accessibility + dark/light polish.

---

### 06. CutFlow Studio — Local-First AI Video Editor, Auto-Clipper & Dubbing Studio
> **Category:** Desktop Creative AI App · **Stack:** `Rust` (`Tauri`), `React` / `TypeScript`, `FFmpeg`, `WebGPU`, `PyTorch` / `ONNX` (`Whisper`, Face Tracking, TTS)

- **Why Open Source Needs This Right Now:** Creators pay $30–$60/month for *Descript*, *CapCut*, and *OpusClip*, wait forever to upload gigabytes of raw 4K footage to cloud servers, and get hit with watermarks. Open source needs a **fast, local-first AI video studio** that runs on your own GPU/CPU.
- **What You Can Actually Do With It:**
  - Drop in a 2-hour podcast, tutorial, or gameplay video → **edit the video like a Word document** by deleting words or sentences from the auto-generated transcript.
  - Click **"Auto-Clip"** to detect high-energy viral moments, **auto-track the active speaker's face** into 9:16 TikTok/Reels framing, remove dead silences, and burn in animated karaoke captions.
  - **One-click local AI voice dubbing** into another language using open-weight speech models.
- **Under the Hood (The Serious Engineering Complexity):**
  - Rust/Tauri native shell orchestrating hardware-accelerated `FFmpeg` decoding/encoding and a `WebGPU` real-time timeline preview.
  - Local `Whisper` word-level timestamp alignment driving non-destructive EDL (Edit Decision List) video cuts.
  - Smooth Kalman-filtered face/speaker tracking splines for jitter-free 9:16 vertical cropping + local ONNX audio denoising & voice cloning.
- **Phased Roadmap:**
  - *Alpha (Months 1–3):* Tauri + FFmpeg timeline, local Whisper transcription, and text-based cut/export.
  - *Beta (Months 4–6):* Silence removal, animated word-by-word captions, and AI face-tracking 9:16 auto-reframing.
  - *v1.0 (Months 7–9):* Viral highlight scorer, local multi-language voice dubbing, and GPU batch export.

---

### 07. SynapseOS — Visual Multi-Agent Mission Control & Self-Hosted AI Workspace
> **Category:** Modern AI WebApp & Agent Platform · **Stack:** `TypeScript`, `Next.js`, `Python`, `Rust` (sandbox), `PostgreSQL` (`pgvector`), `MCP`

- **Why Open Source Needs This Right Now:** Most AI agent frameworks are headless Python scripts where you have no idea what the agent is doing until it burns $10 of tokens or breaks a file. Teams want a **visual, interactive mission control** where humans and AI agents collaborate safely.
- **What You Can Actually Do With It:**
  - **Drag and wire up an AI team** on a visual node canvas (e.g., *Web Researcher* → *Software Architect* → *Coder* → *QA Reviewer*).
  - Watch live streaming thought logs, file diffs, and browser previews in real time; **pause at approval gates** to steer or edit an agent's plan before it executes shell commands.
  - Connect **any local LLM (`Ollama`/`vLLM`) or cloud model** plus any **Model Context Protocol (MCP)** tool server with one click.
- **Under the Hood (The Serious Engineering Complexity):**
  - Stateful, resumable cyclic/DAG agent execution engine with persistent checkpoints and human-in-the-loop interrupts.
  - Isolated Rust/containerized code & terminal execution sandbox with resource limits and audit logging.
  - Hybrid `pgvector` + BM25 shared agent memory + native MCP client/server registry + WebSocket live telemetry.
- **Phased Roadmap:**
  - *Alpha (Months 1–2):* Visual workflow canvas, Ollama/OpenAI model router, live streaming agent execution logs.
  - *Beta (Months 3–5):* Sandboxed code/file/browser tools, human approval gates, and one-click MCP server integration.
  - *v1.0 (Months 6–8):* Shared team memory, replayable execution traces, cost/latency analytics, and Docker template library.

---

### 08. HarmoniaDSP — Modular Synth, AI Stem-Splitter & Browser Collaborative DAW
> **Category:** C/C++ Audio DSP + WebAssembly + AI · **Stack:** `C17` / `C++20`, `WebAssembly` (`AudioWorklet`), `ONNX` (`Demucs`), `WebRTC`, `TypeScript`

- **Why Open Source Needs This Right Now:** Professional DAWs (*Ableton*, *FL Studio*) are expensive and single-player, while browser music tools lack serious low-latency C/C++ synthesis and modern AI stem separation.
- **What You Can Actually Do With It:**
  - Patch **glowing virtual cables** between analog-modeled oscillators, ladder filters, granular samplers, step sequencers, and shimmer reverbs.
  - Drag in **any MP3/WAV song** and split it locally with AI into separate **Vocals, Drums, Bass, and Synth stems** to mute, loop, or remix live.
  - Plug in a real USB MIDI keyboard and **send a room link to jam live with a friend in the browser**.
- **Under the Hood (The Serious Engineering Complexity):**
  - Hard real-time lock-free `C17`/`C++20` DSP audio kernel (zero heap allocations, zero mutexes, zero syscalls on the audio callback thread).
  - SIMD-optimized anti-aliased oscillators (PolyBLEP), zero-delay-feedback ladder filters, and polyphonic voice stealing compiled to both native VST/desktop and `WASM AudioWorklet`.
  - Local `ONNX` Demucs stem separation worker + `WebRTC` DataChannel MIDI/pattern sync.
- **Phased Roadmap:**
  - *Alpha (Months 1–3):* Lock-free C/C++ synth & effects engine compiled to native + WASM `AudioWorklet` + interactive patch UI.
  - *Beta (Months 4–6):* 16-track pattern sequencer, MIDI controller support, and local AI 4-stem audio splitter.
  - *v1.0 (Months 7–9):* Real-time WebRTC multiplayer jam rooms, custom preset sharing, and WAV/stem export.

---

### 09. OmniDeck — Sub-10ms Native Command Bar, Semantic File Search & Plugin Launcher
> **Category:** Native Rust Desktop Super-Utility · **Stack:** `Rust`, `Tauri` / `gpui`, `Tantivy`, `ONNX` (`CLIP` / MiniLM), `WASM` Plugins

- **Why Open Source Needs This Right Now:** Windows Search and macOS Spotlight are slow and miss context; *Raycast* is macOS-only and closed-source; *Everything* only searches filenames. Developers and power users want a **blazing-fast, cross-platform command palette that searches inside files AND images by meaning, completely offline**.
- **What You Can Actually Do With It:**
  - Press `Alt+Space` anywhere → search millions of files, PDFs, codebases, clipboard history, and screenshots in **`<10ms`** (*"that blue invoice PDF from March"* or *"screenshot showing nginx 502 error"*).
  - Run instant interactive mini-apps right inside the bar: window tiling, color picker, live currency/unit math, JSON formatter, REST API tester, and Git repo switcher.
  - Install community plugins safely (sandboxed WebAssembly) without trusting arbitrary native binaries.
- **Under the Hood (The Serious Engineering Complexity):**
  - Native Rust desktop UI + OS-specific instant filesystem watchers (`USN Journal` on Windows, `FSEvents` on macOS, `inotify` on Linux).
  - Hybrid `Tantivy` full-text index + embedded `HNSW` vector index powered by local `ONNX` text & CLIP image embeddings.
  - Sandboxed `wasmtime` plugin runtime with strict capability permissions (clipboard, HTTP, FS).
- **Phased Roadmap:**
  - *Alpha (Months 1–2):* Instant app/file launcher (`<10ms` filename + full-text search) on Windows/Linux/macOS.
  - *Beta (Months 3–4):* Local ONNX semantic document + screenshot search + clipboard history manager.
  - *v1.0 (Months 5–6):* Sandboxed WASM plugin marketplace, window manager, and developer mini-apps.

---

### 10. AeroSim — Interactive 3D Drone & Robotics RL Playground with Real Hardware Export
> **Category:** 3D Physics + Reinforcement Learning + Embedded C · **Stack:** `Rust` (`wgpu` / `Rapier3D`) or `C++20`, `PyTorch` (PPO/SAC), `Embedded C` (`ESP32` / `STM32`)

- **Why Open Source Needs This Right Now:** Robotics simulators like *Gazebo* or *Isaac Sim* are either clunky/ugly or require massive enterprise GPUs and complex ROS setups. Hobbyists, students, and robotics engineers lack a **fun, playable 3D simulator where you visually build a drone/rover, watch AI learn to fly it live, and flash that exact brain onto real $5 hardware**.
- **What You Can Actually Do With It:**
  - Snap together frames, motors, propellers, wheels, LiDAR, and cameras in an interactive 3D garage.
  - Drop your creation into procedural cities, forests, or wind tunnels and **watch 256 drones train simultaneously in real time** with live reward graphs and neural-network overlays.
  - Fly manually with an Xbox/PlayStation controller to race against your own AI—then click **"Export Firmware"** to generate clean C code for an **ESP32 / Raspberry Pi / PX4** drone.
- **Under the Hood (The Serious Engineering Complexity):**
  - Custom batched 3D rigid-body & aerodynamics physics engine (blade-element lift, drag, wind gusts, battery sag) running parallel environments at thousands of FPS.
  - PyTorch `PPO`/`SAC` reinforcement learning pipeline with Sim2Real domain randomization.
  - Real-time 3D LiDAR/depth sensor raycasting in `wgpu` + quantized fixed-point/float32 `C17` neural inference codegen for microcontrollers.
- **Phased Roadmap:**
  - *Alpha (Months 1–3):* 3D quadcopter/rover physics sandbox, gamepad manual flight, procedural obstacle courses.
  - *Beta (Months 4–7):* Batched parallel simulation + live PyTorch RL training visualizer + LiDAR sensor raycasting.
  - *v1.0 (Months 8–10):* Visual 3D vehicle builder, AI-vs-Human race mode, and one-click `ESP32`/`PX4` C firmware export.

---

## How Every Project Ships

- **Show, Don't Just Tell:** Every repo ships with interactive live demos, playable binaries, or one-command `docker compose up`, plus short walkthrough videos/GIFs right at the top of the README.
- **Clean Architecture & Automated CI:** Strict typing, automated unit/E2E tests, memory/thread sanitizers for C/C++/Rust, and zero-bloat Git history.
- **Built for Real Humans:** Open-source MIT/Apache-2.0 licensing, clear contributor guides, and zero proprietary cloud lock-in.
