<div align="center">

<img src="public/logo.png" alt="Techy Tharun's Chatbox Logo" width="120" style="border-radius: 16px;" />

# ðŸ’¬ Techy Tharun's Chatbox â€” Multi-Provider Resilient AI Workspace

### *Next.js 15 App Router Workspace with Multi-Key LLM Failover, Neon PostgreSQL, Google SSO & Attachment Parsing*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render_Portal-6366F1?style=for-the-badge&logo=render&logoColor=white)](https://tharunchatbox.onrender.com)
[![Next.js](https://img.shields.io/badge/Next.js-15.0.3-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Prisma](https://img.shields.io/badge/ORM-Prisma_7_%2B_Neon_PG-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](prisma/schema.prisma)
[![NextAuth](https://img.shields.io/badge/Auth-NextAuth_v5_Google_SSO-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://authjs.dev/)
[![License](https://img.shields.io/badge/License-Proprietary-EF4444?style=for-the-badge)](LICENSE.md)

[Live Demo](https://tharunchatbox.onrender.com) â€¢ [Prisma Schema](prisma/schema.prisma) â€¢ [Render Config](render.yaml) â€¢ [License](LICENSE.md)

</div>

> [!NOTE]
> **Render Free-Tier Cold Start:** When waking the hosted instance at [`tharunchatbox.onrender.com`](https://tharunchatbox.onrender.com), initial container boot can take 50â€“90 seconds before subsequent chat and persistence requests run smoothly.

---

## 🔍 Visual Preview

> Real-time multi-provider AI streaming chat interface with SSE response rendering and automatic key rotation.

---

## Key Features

- **Multi-Key LLM Failover (`lib/key-manager.ts`)**: Automatically rotates comma-separated API key pools across Groq (`500k`/day), OpenRouter (`200k`/day), and OpenAI (`100k`/day) on rate limits before streaming SSE responses.
- **Persistent Neon PostgreSQL Storage (`prisma/schema.prisma`)**: Stores users, chats, messages, file uploads, and per-message token/provider `UsageStat` records using Prisma 7 and `@neondatabase/serverless`.
- **Google OAuth & Rate Limiting (`middleware.ts`)**: Gates `/chat` and `/chat/[id]` with NextAuth v5 Google SSO (`@auth/prisma-adapter`) and enforces an in-memory 30 requests / 60 seconds per-user rate limit on `POST /api/chat`.
- **Document Parsing & Image Storage (`/api/upload`)**: Accepts attachments up to 5 MB, extracting text from `.pdf` (`pdf-parse`), `.docx` (`mammoth`), and UTF-8 files while persisting Base64 image data URLs in PostgreSQL.
- **9 Chat Modes, Voice & Export**: Supports 9 specialized `CHAT_MODES`, slash commands (`/code`, `/doc`, `/clear`, `/export`), Pollinations.ai image generation, Web Speech API voice input, and Markdown / `jsPDF` export.

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Framework & Language** | Next.js `15.0.3` (App Router), React `^18.3.1`, TypeScript `^5` |
| **Styling & UI** | Tailwind CSS `^3.4.14`, Framer Motion `^11.18.2`, Radix UI, `next-themes`, `lucide-react` |
| **Markdown & Code** | `react-markdown ^9.1.0`, `remark-gfm`, `rehype-raw`, `react-syntax-highlighter` |
| **Authentication** | NextAuth `^5.0.0-beta.25` (Google OAuth), `@auth/prisma-adapter ^2.11.1` |
| **Database & ORM** | Neon Serverless PostgreSQL (`@neondatabase/serverless ^1.0.2`), Prisma `^7.7.0` (`@prisma/adapter-neon`) |
| **Files & Export** | `pdf-parse ^1.1.4`, `mammoth ^1.12.0`, `jspdf ^2.5.2` |
| **Deployment** | Render (`render.yaml`), Vercel (`vercel.json`) |

---

## 1. ðŸ“Œ Problem Statement & Context

Developers and students using single-provider LLM wrappers hit recurring reliability, privacy, and workflow bottlenecks:

1. **Single API Key Exhaustion & Provider Downtime**: Binding a chat workspace to a single LLM key causes hard failures once daily token limits or provider rate limits are hit.
2. **Ephemeral Browser-Only History**: Storing chats only in client storage loses multi-session conversation context, document uploads, and token usage telemetry across devices.
3. **Fragmented Document & Image Tools**: Users frequently bounce between separate tools to inspect PDF/DOCX attachments, dictate prompts via microphone, generate images, and export formatted Markdown or PDF transcripts.

---

## 2. ðŸ” Existing Solutions & Critical Gaps

| Evaluation Dimension | Single-Provider Chat UIs | Stateless API Wrappers | **Techy Tharun's Chatbox** |
| :--- | :--- | :--- | :--- |
| **LLM Quota Resilience** | âŒ Hard failure on 429 / daily cap | âŒ Manual key replacement needed | âœ… **Automatic CSV multi-key rotation & failover (`KeyManager`: Groq 500k -> OpenRouter 200k -> OpenAI 100k/day)** |
| **Persistent Multi-Device History** | âŒ Local browser state only | âŒ No conversation DB | âœ… **Neon Serverless PostgreSQL + Prisma 7 (`User`, `Chat`, `Message`, `FileUpload`, `UsageStat`)** |
| **Document & Voice Tooling** | âš ï¸ Copy-paste plain text only | âŒ No file extraction | âœ… **5 MB `pdf-parse` + `mammoth` DOCX text extraction, Base64 DB image storage, Web Speech input & jsPDF/MD export** |
| **Modes & Image Prompts** | âš ï¸ Generic chat prompt | âŒ Text only | âœ… **9 `CHAT_MODES`, slash commands (`/code`, `/doc`, `/clear`, `/export`), + Pollinations.ai image URLs** |

### âš ï¸ Critical Limitations of Existing Alternatives:

- **Zero Provider Failover**: When a free-tier inference key hits `429 Too Many Requests`, conventional chat interfaces abort user sessions instead of rotating cleanly to healthy backup keys or secondary providers.
- **Zero Abuse Throttling**: Open API proxies risk burst abuse without per-user request rate-limiting ahead of upstream LLM providers.

---

## 3. ðŸ’¡ Proposed Solution & Architectural Innovation

**Techy Tharun's Chatbox** is built with **Next.js 15 App Router**, **NextAuth v5 Google OAuth**, **Prisma 7 on Neon PostgreSQL**, and a custom **multi-provider KeyManager**:

- **Multi-Key Priority Failover (`lib/key-manager.ts`)**: Parses comma-separated `GROQ_API_KEYS`, `OPENROUTER_API_KEYS`, and `OPENAI_API_KEYS` pools (supporting daily capacity budgets: Groq `500k/day`, OpenRouter `200k/day`, OpenAI `100k/day`), rotating keys automatically on rate limits before streaming SSE chunks back to the client.
- **Google OAuth Session Gatekeeping (`middleware.ts`)**: Protects `/chat` and `/chat/[id]` with NextAuth v5 beta (`@auth/prisma-adapter`) against PostgreSQL `Account`, `Session`, and `VerificationToken` tables, plus in-memory sliding-window throttling (30 requests per 60 seconds per user on `POST /api/chat`).
- **9 Specialized Chat Modes & Slash Commands**: Adapts system prompts and user memory across 9 `CHAT_MODES` alongside quick slash commands (`/code`, `/doc`, `/clear`, `/export`, etc.), Pollinations.ai (`image.pollinations.ai`) image generation, Web Speech API dictation, and Markdown / jsPDF export.
- **In-App Attachment Extraction (`/api/upload`)**: Accepts files up to 5 MB, parses `.pdf` (`pdf-parse`), `.docx` (`mammoth`), and UTF-8 text into chat context, and persists Base64 image data URLs in PostgreSQL `FileUpload`.

---

## 4. âš™ï¸ Technical Approach & System Architecture

### ðŸ“ High-Level Architectural Flowchart:

```mermaid
graph TD
    subgraph Client ["Next.js 15 App Router + React 18 + Tailwind v3"]
        UI["Chat Workspace (/chat, /chat/[id]) Â· 9 Modes & Slash Commands"]
        VoicePDF["Web Speech Voice Input + react-markdown + jsPDF Export"]
        UI --> VoicePDF
    end

    subgraph EdgeMiddleware ["Next.js API & Auth Gate (middleware.ts)"]
        Auth["NextAuth v5 Google OAuth (/api/auth/[...nextauth])"]
        RateLimit["In-Memory Rate Limiter (30 req / 60s / user)"]
        UploadAPI["Upload API (/api/upload: 5 MB, pdf-parse + mammoth)"]
        KeyMgr["KeyManager.fetchWithFallback() (lib/key-manager.ts)"]
        Auth --> RateLimit --> KeyMgr
        Auth --> UploadAPI
    end

    subgraph Persistence ["Neon Serverless PostgreSQL (prisma/schema.prisma)"]
        PG[("8 Tables: User, Chat, Message, FileUpload, UsageStat, Auth")]
    end

    subgraph Providers ["Upstream AI & Media"]
        Groq["Groq Pool (GROQ_API_KEYS)"]
        OpenRouter["OpenRouter Pool (OPENROUTER_API_KEYS)"]
        OpenAI["OpenAI Pool (OPENAI_API_KEYS)"]
        Pollinations["Pollinations Image Prompts (image.pollinations.ai)"]
    end

    UI --> Auth
    KeyMgr -->|Primary| Groq
    KeyMgr -->|Failover 1| OpenRouter
    KeyMgr -->|Failover 2| OpenAI
    KeyMgr --> Pollinations
    KeyMgr --> PG
    UploadAPI --> PG
```

| Layer | Technologies & Versions | Notes |
| :--- | :--- | :--- |
| **Framework & UI** | Next.js `15.0.3`, React `^18.3.1`, TypeScript `^5`, Tailwind CSS `^3.4.14`, Framer Motion `^11.18.2`, Radix UI, `next-themes` | Renders markdown via `react-markdown ^9.1.0`, `remark-gfm`, `rehype-raw`, `react-syntax-highlighter` |
| **Authentication** | NextAuth `^5.0.0-beta.25`, `@auth/prisma-adapter ^2.11.1` | Google OAuth 2.0 gated via `middleware.ts` (`/login` redirect) |
| **Database & ORM** | Neon Serverless PostgreSQL (`@neondatabase/serverless ^1.0.2`), Prisma `^7.7.0` (`@prisma/adapter-neon`) | Uses `DATABASE_URL` across [`prisma/schema.prisma`](prisma/schema.prisma) (`8` models) |
| **Files & Export** | `pdf-parse ^1.1.4`, `mammoth ^1.12.0`, `jspdf ^2.5.2` | `POST /api/upload` (5 MB max), `GET /api/upload?id=...`, Markdown/PDF chat transcript download |
| **API Routes** | `/api/chat` (`POST`), `/api/chats` (`GET`, `POST`), `/api/chats/[id]` (`GET`, `PATCH`, `DELETE`), `/api/upload`, `/api/keys` (`GET`), `/api/auth/[...nextauth]` | Legacy password/OTP routes return `410 Gone` in favor of Google OAuth SSO |
| **Deployment** | [`render.yaml`](render.yaml) & [`vercel.json`](vercel.json) | Supports Render Node web service or Vercel Next.js hosting |

### ðŸ”„ End-to-End Operational Lifecycle Workflow:

```mermaid
flowchart LR
    Login["1. Google SSO via NextAuth v5"] --> Upload["2. Optional 5 MB PDF / DOCX / Image Upload"]
    Upload --> Route["3. Rate-Limited Chat + KeyManager Failover"]
    Route --> Persist["4. Stream SSE + Persist Message & UsageStat"]
```

1. **Authenticate**: Users sign in via NextAuth Google OAuth (`/login`), initializing PostgreSQL user/session rows.
2. **Compose & Attach**: Choose from 9 `CHAT_MODES`, dictate via Web Speech API, or attach up to 5 MB documents parsed server-side (`pdf-parse` / `mammoth`).
3. **Resilient Inference & Storage**: `KeyManager` selects active API keys across Groq -> OpenRouter -> OpenAI with automatic failover, streams SSE responses, and commits `Message` + `UsageStat` records to Neon PostgreSQL.

### âš¡ Quickstart & Local Setup:

```bash
# 1. Install Dependencies
npm install

# 2. Configure Environment (.env.example -> .env.local or .env)
# Required keys:
# DATABASE_URL, NEXTAUTH_SECRET (or AUTH_SECRET), NEXTAUTH_URL, AUTH_TRUST_HOST=true
# GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET
# GROQ_API_KEYS, OPENROUTER_API_KEYS, OPENAI_API_KEYS (comma-separated)
# NEXT_PUBLIC_APP_NAME, NEXT_PUBLIC_APP_URL

# 3. Generate Prisma Client & Push Schema to Neon PostgreSQL
npm run db:generate
npm run db:push

# 4. Run Local Development Server (http://localhost:3000)
npm run dev

# Production Build & Start
npm run build
npm run start
```

---

## 5. ðŸ“ˆ Quantifiable Impact & Measurable Benefits

- **3-Tier Multi-Key Provider Continuity**: Eliminates single-key deadlocks by automatically rotating through CSV key pools across Groq (`500k`/day), OpenRouter (`200k`/day), and OpenAI (`100k`/day).
- **Predictable Cost & Traffic Control**: In-memory 30 requests / 60 seconds rate limiting protects free/paid key quotas from accidental loops or burst spikes.
- **Persistent Multi-Session Auditability**: Tracks per-message tokens and provider usage stats inside Neon PostgreSQL `UsageStat` alongside full `Chat` history.
- **All-in-One Productivity Surface**: Combines voice dictation, document extraction, image prompt generation, syntax-highlighted code blocks, and one-click PDF/Markdown downloads.

---

## 6. ðŸš€ Feasibility, Operational Viability & Scalability

- **Serverless Connection Compatibility**: Uses `@neondatabase/serverless` with `@prisma/adapter-neon` so both Render (`render.yaml`) and Vercel (`vercel.json`) connect cleanly without exhausting PostgreSQL pools.
- **Drop-In Provider Scaling**: Adding capacity requires only appending comma-separated keys to `GROQ_API_KEYS`, `OPENROUTER_API_KEYS`, or `OPENAI_API_KEYS` with zero code edits.
- **Google Cloud OAuth Whitelisting**: Production instances only need their origin & `/api/auth/callback/google` URI registered in Google Cloud Console.

---

## 7. ðŸ‘¨â€ðŸ’» Engineering Author

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K â€” Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K â€” V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        ðŸŽ“ <b>B.Tech in Information Technology</b> â€” <b>V.S.B. Engineering College, Karur</b> (Batch 2024â€“2028)<br/>
        ðŸ’¼ <b>Full-Stack Engineering Intern</b> â€” <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) Â· <b>Software Intern</b> â€” <b>Infosys Springboard</b><br/>
        ðŸ† <b>1st Place Winner</b> â€” <b>Code Thugs 2K26</b> | ðŸ¥‰ <b>3rd Prize</b> â€” <b>Neural Minds AI/ML Hackathon</b><br/>
        ðŸ‡®ðŸ‡³ <b>National Finalist</b> â€” <b>Odoo Ã— NMIT 2026 &amp; India Innovates 2026</b> | ðŸš€ <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        ðŸš€ <b>Flagship Engineering Systems:</b><br/>
        â€¢ âš¡ <b>GOAT Code Editor (GOAT-CE)</b> â€” Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        â€¢ ðŸ›ï¸ <b>VSBEC IT Vault (TaskManager)</b> â€” Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        â€¢ ðŸ” <b>FINDORA AI</b> â€” 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        â€¢ ðŸ§  <b>TK-Vault (AURA)</b> â€” Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        â€¢ ðŸ›¡ï¸ <b>SecureMailScope</b> â€” AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 8. ðŸ”’ License

Governed by [`LICENSE.md`](LICENSE.md) (*Copyright Â© 2024â€“2026 Tharunkumar K â€” All Rights Reserved*). Built by **Tharunkumar K** ([@Tharun4743](https://github.com/Tharun4743)).

<!-- =========================================================================
   SEO & RECRUITER METADATA
   Project: Techy Tharun's Chatbox
   Canonical URL: https://github.com/Tharun4743/Tharun-s-Chatbox
   Author: Tharunkumar K (Tharun4743)
========================================================================= -->
