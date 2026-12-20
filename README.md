<div align="center">

<!-- Animated Systems Hero Banner -->
<img src="./assets/hero-banner.svg" alt="Prachi Bhalla — Full-Stack Systems & AI Engineer" width="100%" />

<br />

<!-- Animated Live Telemetry Terminal -->
<img src="./assets/typing-terminal.svg" alt="Live Engineering Telemetry Terminal" width="100%" />

<br />

<!-- Quick Navigation & Contact Badges -->
<p>
  <a href="https://topio.vercel.app"><img src="https://img.shields.io/badge/Flagship_Live-Topio.vercel.app-7c3aed?style=for-the-badge&logo=vercel&logoColor=white" alt="Topio Live" /></a>
  <a href="https://www.linkedin.com/in/prachi-bhalla-1783b037a"><img src="https://img.shields.io/badge/LinkedIn-Prachi_Bhalla-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:prachibhalla2706@gmail.com"><img src="https://img.shields.io/badge/Email-prachibhalla2706%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=pra27-06&color=22d3ee&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile Views" />
</p>

<p>
  <a href="#-flagship-system--topio">Flagship: Topio</a> &nbsp;•&nbsp;
  <a href="#-featured-engineering-systems">Featured Systems</a> &nbsp;•&nbsp;
  <a href="#-complete-18-repository-index">All 18 Repositories</a> &nbsp;•&nbsp;
  <a href="#-experience-leadership--honors">Experience &amp; Honors</a> &nbsp;•&nbsp;
  <a href="#-toolbelt--architecture">Toolbelt</a> &nbsp;•&nbsp;
  <a href="#-github-telemetry">GitHub Telemetry</a>
</p>

</div>

<img src="./assets/tech-pulse-divider.svg" alt="divider" width="100%" />

## `01 // whoami` — Engineering Profile

I am **Prachi Bhalla**, a **Full-Stack Software Developer & AI Systems Engineer** pursuing **B.Tech in Computer Science & Engineering** at **Maharaja Agrasen Institute of Technology (MAIT), New Delhi** (Class of 2029).

I build **deterministic, production-minded software** where AI pipelines are backed by strict schemas, validation gates, caching, and clean full-stack architecture — spanning **multi-model LLM routers**, **satellite remote sensing (Optical + SAR)**, **client-side computer vision**, **real-time WebSocket systems**, **C++17 OOP engines**, and **interactive academic tools**.

- **Current Roles:** Teaching & Technical Content Intern @ **AHEAD** · Campus Ambassador @ **Google Student Ambassador (GSA Worldwide)** · Growth & Operations @ **SparkIIT** · Member @ **IOSD Society, MAIT**
- **Prior Industry Experience:** AI for Sustainability Virtual Intern @ **IBM × AICTE (Edunet Foundation)**
- **National Recognitions:** **HackIIITD 2026** National Finalist *(Top 180 / 2,000+ Teams)* · **MAITRON Hackathon** Top 13 Finalist · **GirlScript Summer of Code (GSSoC '25)** Contributor
- **Location:** New Delhi, India · **Contact:** [prachibhalla2706@gmail.com](mailto:prachibhalla2706@gmail.com)

<br />

<div align="center">
  <img src="./assets/architecture-matrix.svg" alt="Four Core Engineering Pillars" width="100%" />
</div>

<img src="./assets/tech-pulse-divider.svg" alt="divider" width="100%" />

## `02 //` Flagship System — **TOPIO**

<div align="center">
  <a href="https://topio.vercel.app">
    <img src="./assets/topio-spotlight.svg" alt="TOPIO Flagship Architecture Spotlight" width="100%" />
  </a>
</div>

> **Live Production App:** [topio.vercel.app](https://topio.vercel.app) &nbsp;|&nbsp; **Repository:** [pra27-06/Topio](https://github.com/pra27-06/Topio)  
> *"From PDFs to full-marks thinking — your syllabus in, your study system out."*

**Topio** is not a generic chat wrapper over a PDF upload button. It is a **modular-monolith AI academic document pipeline** built for **CBSE Classes 6–12**, **UG / B.Tech learners**, and **coaching institutes** — transforming raw study PDFs into validated, diagram-resolved, multi-format learning assets.

### How Topio Works Under the Hood

```mermaid
flowchart LR
    U["Student / Teacher (Next.js 15 + React 19)"] --> API["FastAPI /v1 Gateway"]
    API --> AUTH["Google OAuth + JWT + Role Gating"]
    API --> ING["PyMuPDF Multi-PDF Ingest (<=10 PDFs, 25MB/file)"]
    ING --> HASH["Deterministic Request-Hash Cache + Diagram Manifest"]
    HASH --> QUOTA["Supabase RPC: consume_daily_credit"]
    QUOTA --> RTR["Hybrid LLM Router (gpt-4o-mini <-> Gemini)"]
    RTR --> VAL["Pydantic v2 Schema Validation + Auto-Repair"]
    VAL --> EXP["Playwright PDF/PNG + python-pptx + KaTeX"]
    EXP --> STG[("Supabase PostgreSQL & Private Storage")]
```

| Engineering Layer | Implementation & Design Decisions |
| :--- | :--- |
| **Multi-PDF & Figure Engine** | Ingests up to **10 PDFs per request (25 MB/file)** using **PyMuPDF**, extracting page-aware context, cropping native figures into a tracked **diagram manifest**, and resolving source diagrams directly into generated outputs. |
| **Hybrid Multi-Model Router** | Provider abstraction routing **School Notes & Cheat Sheets** to OpenAI (`gpt-4o-mini`) in hybrid mode and **CBSE Papers, College Notes & Assignment Solutions** to **Google Gemini** (`gemini-3-flash-preview`), with automatic Gemini fallback on supported OpenAI failures. |
| **Schema Contracts & Repair** | Enforces typed **Pydantic v2** document contracts (`SCHEMA_CONTRACT.md`) with task-specific validators (such as CBSE total-marks checks) and a targeted **auto-repair pass** when a model response fails validation. |
| **Cost-Aware Cache & Quotas** | Computes deterministic hashes across source PDFs and generation settings for **cache-first reuse**, decouples generation from re-export, and enforces atomic daily credits via PostgreSQL RPC (`consume_daily_credit`). |
| **Multi-Format Renderers** | Renders **3 adaptive document themes** (`classes_6_8`, `classes_9_12`, `college`) into **PDF & PNG** (Playwright + Chromium + Jinja2 + **KaTeX**) and **PPTX** (`python-pptx`) in both **English** and **Hinglish**. |

<img src="./assets/tech-pulse-divider.svg" alt="divider" width="100%" />

## `03 //` Featured Engineering Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛰️ <a href="https://github.com/pra27-06/satquery">SatQuery AI</a> — Earth Observation Intelligence</h3>
      <p>
        <a href="https://satquery-coral.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel" alt="SatQuery Live" /></a>
        <img src="https://img.shields.io/badge/SIH_2026-ISRO_SIH26167-0ea5e9?style=flat-square" alt="SIH 2026" />
        <img src="https://img.shields.io/badge/Python-FastAPI_·_OpenCV-3776AB?style=flat-square" alt="Python FastAPI" />
      </p>
      <ul>
        <li><strong>Problem Solved:</strong> Built for <strong>ISRO / Dept. of Space (SIH26167)</strong> to eliminate generic VLM hallucinations on Synthetic Aperture Radar (SAR) &amp; multispectral imagery.</li>
        <li><strong>5-Stage Agentic Pipeline:</strong> Modality diagnosis (<code>Δ(R,G,B)</code> + speckle index <code>Cv = σ/μ</code>) → Intent classification → Co-registration check → 5 specialist tools (Single VQA, Grounding, Bi-Temporal Change, Change VQA, Optical+SAR Fusion) → Dual-estimate confidence scoring.</li>
        <li><strong>Edge Performance:</strong> Runs purely on CPU in <strong>&lt;300ms latency</strong> and <strong>&lt;150MB RAM</strong>, exporting standalone HTML/JSON audit reports.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌱 <a href="https://github.com/pra27-06/ecobite">EcoBite AI</a> — Sustainable Campus Nutrition</h3>
      <p>
        <a href="https://pra27-06.github.io/ecobite/"><img src="https://img.shields.io/badge/Live-GitHub_Pages-22c55e?style=flat-square&logo=github" alt="EcoBite GH Pages" /></a>
        <a href="https://ecobite-ai.web.app/"><img src="https://img.shields.io/badge/Live-Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="EcoBite Firebase" /></a>
        <img src="https://img.shields.io/badge/MAITRON-Top_13_Finalist-f59e0b?style=flat-square" alt="MAITRON Top 13" />
      </p>
      <ul>
        <li><strong>Dual-Portal Architecture:</strong> Evolved from my <strong>IBM × AICTE</strong> internship into a live Student + Canteen Manager platform (React 19, TypeScript, Vite, Firebase Cloud Firestore).</li>
        <li><strong>Zero-Hallucination Vision OCR:</strong> Uses <strong>Gemini 1.5 Flash Vision</strong> for menu photo/PDF ingestion with strict draft isolation (<code>status: 'DRAFT'</code> vs <code>'PUBLISHED'</code>) and QR-verified campus menus.</li>
        <li><strong>Smart Swap Engine:</strong> Category-locked (<code>MEAL→MEAL</code>, <code>SNACK→SNACK</code>) &amp; price-proximate (<code>≤10%</code> delta) swaps optimizing Health, Budget, and Carbon Footprint.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ <a href="https://github.com/pra27-06/Ask_AI">AskAI</a> — Multimodal Chat &amp; Document Engine</h3>
      <p>
        <img src="https://img.shields.io/badge/React_19-Vite_8-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
        <img src="https://img.shields.io/badge/Express_5-SQLite-000000?style=flat-square&logo=express" alt="Express 5" />
        <img src="https://img.shields.io/badge/Gemini-2.5_Flash-8E75B2?style=flat-square" alt="Gemini 2.5" />
      </p>
      <ul>
        <li><strong>Capabilities:</strong> Multi-turn context-aware chat, AI Prompt Enhancer (rewriting rough ideas into structured 8-point prompts), Vision Q&amp;A (PNG/JPG/WEBP/GIF), and PDF document Q&amp;A via <code>pdf-parse</code> v2.</li>
        <li><strong>Hardened Backend:</strong> Binary magic-byte signature validation, 20 MB cap, guaranteed temp-file cleanup in <code>finally</code> blocks, per-IP fixed-window rate limiting, and keyword safety filtering.</li>
        <li><strong>UI Craft:</strong> Tailwind CSS v4 glassmorphism, dark/light persistence, GFM tables, and Prism syntax-highlighted code blocks.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🏛️ <a href="https://github.com/pra27-06/WebVision2.0">Setu (NSP Direct)</a> — GovTech Scholarship UX</h3>
      <p>
        <img src="https://img.shields.io/badge/Next.js_16-React_19-111827?style=flat-square&logo=nextdotjs" alt="Next.js 16" />
        <img src="https://img.shields.io/badge/Edge_CV-Laplacian_+_OCR-06B6D4?style=flat-square" alt="Edge CV" />
      </p>
      <ul>
        <li><strong>3 Friction Fixes for India's NSP:</strong> Bilingual (EN/HI) <strong>Scheme Matchmaker</strong> (7 hard checks + soft scoring), <strong>Domino SLA Tracker</strong> with nodal desk queue visibility, and <strong>Zero-Upload Doc Health Check</strong>.</li>
        <li><strong>Real Browser-Side Algorithms:</strong> Binary-search JPEG quantization compression hitting strict 200 KB / 50 KB portal caps, <code>pdf-lib</code> A4 PDF packaging, <code>tesseract.js</code> OCR, and <strong>3×3 discrete Laplacian variance</strong> blur detection.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔗 <a href="https://github.com/pra27-06/profilio">Profilio</a> — Privacy-First Link Hub &amp; Studio</h3>
      <p>
        <img src="https://img.shields.io/badge/React_19-TypeScript_5.8-3178C6?style=flat-square&logo=typescript" alt="TS" />
        <img src="https://img.shields.io/badge/Express_5-SQLite3_·_JWT-003B57?style=flat-square" alt="SQLite" />
      </p>
      <ul>
        <li><strong>Access Control:</strong> Public &amp; Friend-Only Private Mode gated by revocable secret keys (<code>/p/:username?key=...</code>) or approved-friend allowlists, plus Bcrypt + JWT + Google OAuth 2.0.</li>
        <li><strong>Live Social Sync &amp; Studio:</strong> Real-time stats sync from GitHub, Reddit, YouTube &amp; Instagram, drag-and-drop link reordering, QR code export, click analytics, and 10 full-bleed themes.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ VendorShield AI — FinTech Vendor Due-Diligence</h3>
      <p>
        <img src="https://img.shields.io/badge/HackIIITD_2026-Top_180_/_2000+_Teams-ef4444?style=flat-square" alt="HackIIITD" />
        <img src="https://img.shields.io/badge/Next.js_15-FastAPI_·_SQLAlchemy-111827?style=flat-square" alt="Stack" />
      </p>
      <ul>
        <li><strong>Deterministic Risk Engine:</strong> Pairs PDF invoice extraction and <strong>Modulo-36 GSTIN checksum verification</strong> with TinyFish web agents.</li>
        <li><strong>Fail-Closed Compliance:</strong> Routes vendor onboarding through strict <strong>PASS / REVIEW / BLOCK</strong> decision gates backed by immutable <strong>SHA-256 audit trails</strong> and Pydantic v2 validation.</li>
      </ul>
    </td>
  </tr>
</table>

<img src="./assets/tech-pulse-divider.svg" alt="divider" width="100%" />

## `04 //` Complete 18-Repository Index

Every single public repository on [`github.com/pra27-06`](https://github.com/pra27-06?tab=repositories), audited and categorized by engineering domain:

<details open>
<summary><strong>🤖 AI, Multimodal &amp; Intelligent Web Platforms (6 Repositories)</strong></summary>
<br />

| Repository | Stack | Engineering Summary &amp; Links |
| :--- | :--- | :--- |
| [**Topio**](https://github.com/pra27-06/Topio) | `Next.js 15` `FastAPI` `PyMuPDF` `Supabase` `OpenAI` `Gemini` | Flagship AI academic workspace converting up to 10 PDFs/request into validated Notes, Cheat Sheets, CBSE Papers &amp; Assignment Solutions (`PDF`/`PPTX`/`PNG`). [Live App](https://topio.vercel.app) |
| [**satquery**](https://github.com/pra27-06/satquery) | `Python` `FastAPI` `OpenCV` `NumPy` `React` `TanStack Query` | ISRO SIH26167 Earth Observation platform auto-detecting Optical vs. SAR Radar imagery and running 5 physical/spectral tools in &lt;300ms on CPU. [Live App](https://satquery-coral.vercel.app) |
| [**ecobite**](https://github.com/pra27-06/ecobite) | `React 19` `TypeScript` `Tailwind` `Firebase` `Gemini Vision` | Dual Student &amp; Canteen Manager sustainable nutrition platform with Gemini 1.5 Flash menu OCR, draft isolation, QR menus, and category-locked Smart Swaps. [GH Pages](https://pra27-06.github.io/ecobite/) · [Firebase](https://ecobite-ai.web.app/) |
| [**Ask_AI**](https://github.com/pra27-06/Ask_AI) | `React 19` `Vite 8` `Tailwind v4` `Express 5` `SQLite` `Gemini 2.5` | Full-stack multimodal AI assistant with Prompt Enhancer, Vision Q&amp;A, PDF text extraction (`pdf-parse` v2), magic-byte validation, and rate limiting. |
| [**WebVision2.0**](https://github.com/pra27-06/WebVision2.0) | `Next.js 16` `React 19` `TypeScript` `pdf-lib` `tesseract.js` | **Setu (NSP Direct)** — GovTech prototype solving National Scholarship Portal friction via deterministic eligibility rules, SLA tracker, and client-side Laplacian blur/compression checks. |
| [**profilio**](https://github.com/pra27-06/profilio) | `React 19` `TypeScript` `Express 5` `SQLite3` `JWT` `Bcrypt` | Full-stack Linktree-style hub with Friend-Only Private Mode, Google OAuth 2.0, Multer uploads, QR modals, click analytics, and live GitHub/Reddit/YouTube/IG sync. |

</details>

<details open>
<summary><strong>⚙️ Real-Time Systems, Debugging &amp; C++17 OOP Architecture (4 Repositories)</strong></summary>
<br />

| Repository | Stack | Engineering Summary &amp; Links |
| :--- | :--- | :--- |
| [**gym**](https://github.com/pra27-06/gym) | `React 19` `Vite` `Express 5` `better-sqlite3` `Socket.IO` `JWT` | **GYMFLOW** — Real-time gym slot booking &amp; turnstile pass system using SQLite transactions (zero race conditions), FIFO waitlists, 6-char hex check-in codes, WebSocket seat sync, and 8 automated test suites. [Live App](https://gymflow-htdo.onrender.com) |
| [**canteen-chaos**](https://github.com/pra27-06/canteen-chaos) | `Node.js` `Express 4` `Vanilla JS` `CSS3` | **Byte Challenge '26** debugging submission: diagnosed, fixed, and documented 10 full-stack bugs (`CC-01`–`CC-10` — stacking contexts, theme contrast, sticky `overflow-x: clip`, atomic stock checks, cancellation stock restoration, coupon expiry, pagination, sorting) + wrote `test-backend-bugs.js` &amp; `test-frontend-css.js`. |
| [**detective**](https://github.com/pra27-06/detective) | `Standard C++17` `OOP` `STL` `MinGW g++` | **CASE CLOSED** — Dependency-free terminal forensic mystery simulator implementing an abstract `Character` hierarchy (`Detective`, `Suspect`, `Witness`), `ClueBoard`, `GameEngine`, `SaveManager`, 3 multi-suspect mysteries, UML class diagram, and OOP viva documentation. |
| [**tic-tac-toe**](https://github.com/pra27-06/tic-tac-toe) | `HTML5` `CSS3` `JavaScript` `Web Audio API` `GitHub Actions` | **Kawaii Arcade** — Multi-game web arcade featuring **Zero Kata** (powered by depth-evaluated unbeatable **Minimax** AI), **1P/2P/3P Stone Paper Scissor Battle Royale**, **Baby Memory Match**, and synthesized procedural audio. [Play Live](https://pra27-06.github.io/tic-tac-toe/) |

</details>

<details open>
<summary><strong>📘 Academic EdTech, Interactive Study Systems &amp; Creative Web (3 Repositories)</strong></summary>
<br />

| Repository | Stack | Engineering Summary &amp; Links |
| :--- | :--- | :--- |
| [**discrete_maths**](https://github.com/pra27-06/discrete_maths) | `React 19` `TypeScript` `Tailwind v4` `Express 4` `Gemini API` | **CIC-205 Complete 10 CGPA Prep Booklet** — 35/35 syllabus modules, 73 solved 2023–2025 GGSIPU PYQs, 21 custom interactive SVG diagrams (K-Maps, Hasse lattices, Euler/Hamiltonian/Dijkstra/BFS/DFS), Hinglish AI tutor, 112+ progress checkpoints, and A4 PDF booklet export. |
| [**dlcd**](https://github.com/pra27-06/dlcd) | `React 19` `TypeScript` `Tailwind v4` `Express 4` `Gemini API` | **ECC-207 DLCD 1-Day Crashpad** — Interactive Digital Logic &amp; Computer Design exam system covering all 4 units, PYQ markschemes, interactive digital logic labs, and custom circuit diagram renderers in Hinglish. |
| [**Baby**](https://github.com/pra27-06/Baby) | `Next.js 16` `React 19` `TypeScript` `Framer Motion` `Web Audio` | **Pip the Skull Baby · Junior Dream Engineer** — Track 1 submission for haX.baby hackathon featuring a synthesized Web Audio pentatonic music box, SVG delivery radar, sparkle cursor trail, `localStorage` guestbook, and chaos mode. [Live App](https://baby-six-green.vercel.app) |

</details>

<details>
<summary><strong>🧱 C++ DSA Foundations &amp; Initialized Project Workspaces (5 Repositories)</strong></summary>
<br />

| Repository | Stack | Engineering Summary |
| :--- | :--- | :--- |
| [**array-max-min-function**](https://github.com/pra27-06/array-max-min-function) | `C++` `STL` | Foundational C++ DSA utility computing array minimum and maximum elements via modular `getmin`/`getmax` functions and STL comparators. |
| [**DSA-ARRAY-BASICS-**](https://github.com/pra27-06/DSA-ARRAY-BASICS-) | `C++` | Early C++ Data Structures &amp; Algorithms repository covering static array initialization, traversal, and input/output fundamentals. |
| [**seaCID_SIH**](https://github.com/pra27-06/seaCID_SIH) | `Git Workspace` | Smart India Hackathon (SIH) project workspace initializer. |
| [**dm**](https://github.com/pra27-06/dm) | `Git Workspace` | Initialized Discrete Mathematics study repository (evolved and shipped in full inside [`discrete_maths`](https://github.com/pra27-06/discrete_maths)). |
| [**vid**](https://github.com/pra27-06/vid) | `Git Workspace` | Initialized media and video experimentation workspace. |

</details>

<img src="./assets/tech-pulse-divider.svg" alt="divider" width="100%" />

## `05 //` Experience, Leadership &amp; Honors

### Work &amp; Leadership Experience

| Role &amp; Organization | Timeline | Technical &amp; Community Impact |
| :--- | :--- | :--- |
| **Teaching &amp; Technical Content Intern** · *AHEAD (Applied Engineering Materials Unit)* | `Oct 2026 – Present` | Authored **Applied Engineering Materials** (59 technical slides), **Computer Organisation** (Units 1–4), and practical lab sheets (**Experiments 9–14**). |
| **Campus Ambassador** · *Google Student Ambassador (GSA Worldwide)* | `Nov 2026 – Present` | Leading campus developer outreach, technical workshops, and peer adoption of Google developer technologies across MAIT. |
| **AI for Sustainability Virtual Intern** · *IBM × AICTE (Edunet Foundation)* | `Mar 2026 – Jun 2026` | Built **EcoBite AI** using **IBM Granite**, **Google Gemini**, Computer Vision, and Python — engineering 4-step RAG prompt workflows and dual Health/Eco scoring targeting **₹1,500/mo** &amp; **1,200 kg CO₂** savings. |
| **Growth &amp; Operations** · *SparkIIT (Remote)* | `May 2024 – Present` | Driving student community growth, cross-campus networking, and coordination for IIT-led technical programs and workshops. |
| **Student Ambassador** · *OneStop.ai &amp; Kshitij, IIT Kharagpur* | `2025 – 2026` | Awarded **Certificate of Excellence** for campus technical outreach and event execution. |

### Hackathons, Open Source &amp; Milestones

- 🏆 **HackIIITD 2026 (Esya, IIIT Delhi)** — **National Finalist (Top 180 / 2,000+ Teams)** for *VendorShield AI* *(Oct 2026)*
- 🏆 **MAITRON Hackathon (ISTE Society, MAIT)** — **Top 13 Finalist** for *EcoBite AI (Campus Edition)* *(Sept 2026)*
- 🌍 **GirlScript Summer of Code (GSSoC '25)** — **Selected Open-Source Contributor** *(2025)*
- 🚀 **Earlier Hackathon Prototypes:** *Multi-Modal AI Damage Claim System* (Orchestra Hackathon · Python + Gemini 1.5 Flash), *Rural Healthcare Triage Assistant* (HackWithMAIT 6.0 · Multilingual LLM + GPS Clinics), *Unified AI Healthcare Ecosystem* (Fish Tank 2.0, Startup Sphere MAIT)
- 🎓 **Education & Community:** **B.Tech CSE @ MAIT, New Delhi** (2025–2029) · Member, **IOSD Society**

<img src="./assets/tech-pulse-divider.svg" alt="divider" width="100%" />

## `06 //` Toolbelt &amp; Architecture

<div align="center">
  <img src="./assets/toolbelt-constellation.svg" alt="Engineering Toolbelt Constellation" width="100%" />
</div>

<br />

| Layer | Technologies Used in Production &amp; Hackathons |
| :--- | :--- |
| **Languages** | `Python` · `TypeScript` · `JavaScript` · `C++17` · `C` · `SQL` |
| **Frontend &amp; UI** | `Next.js 15/16` · `React 19` · `Vite 8` · `Tailwind CSS v4` · `Framer Motion` · `KaTeX` · `Lucide` |
| **Backend &amp; APIs** | `FastAPI` · `Uvicorn` · `Node.js` · `Express 5` · `Pydantic v2` · `Socket.IO` · `SQLAlchemy` |
| **AI, Vision &amp; Docs** | `Google Gemini (2.5 / 1.5 Flash)` · `OpenAI SDK` · `IBM Granite` · `RAG` · `OpenCV` · `PyMuPDF` · `tesseract.js` · `pdf-lib` · `Playwright` · `python-pptx` |
| **Databases &amp; Auth** | `PostgreSQL` · `Supabase (RPC + RLS + Storage)` · `Firebase Firestore` · `SQLite / better-sqlite3` · `JWT` · `Bcrypt` · `Google OAuth 2.0` |
| **Infra &amp; Quality** | `Docker` · `Vercel` · `Render` · `Railway` · `GitHub Actions` · `Pytest` · `ESLint / Oxlint` |

<img src="./assets/tech-pulse-divider.svg" alt="divider" width="100%" />

## `07 //` GitHub Telemetry

<div align="center">
  <img src="./assets/github-telemetry-hud.svg" alt="GitHub Telemetry HUD" width="100%" />
</div>

<br />

<div align="center">

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=pra27-06&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b1120&title_color=22d3ee&icon_color=a78bfa&text_color=cbd5e1" alt="Prachi's GitHub Stats" height="175" />
  &nbsp;
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=pra27-06&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b1120&title_color=22d3ee&text_color=cbd5e1" alt="Top Languages" height="175" />
</p>

<p>
  <img src="https://streak-stats.demolab.com?user=pra27-06&theme=tokyonight&hide_border=true&background=0b1120&ring=22d3ee&fire=a78bfa&currStreakLabel=22d3ee" alt="GitHub Streak" />
</p>

</div>

---

<div align="center">
  <sub><strong>Engineered by Prachi Bhalla</strong> · New Delhi, India · <a href="https://topio.vercel.app">Topio</a> · <a href="https://www.linkedin.com/in/prachi-bhalla-1783b037a">LinkedIn</a> · <a href="mailto:prachibhalla2706@gmail.com">Email</a></sub>
</div>
