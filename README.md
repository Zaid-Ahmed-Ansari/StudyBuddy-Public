# StudyBuddy

**LLM-powered learning & productivity platform** — solo-built production product with 1,500+ registered users.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-study--buddy--pi--rust.vercel.app-7c3aed?style=for-the-badge)](https://study-buddy-pi-rust.vercel.app/)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=nextdotjs)](https://nextjs.org/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/Neon-PostgreSQL-00E599?style=flat-square&logo=postgresql&logoColor=white)](https://neon.tech/)

<p align="center">
  <img src="public/assets/main.png" alt="StudyBuddy landing page" width="920" />
</p>

<p align="center">
  <b>Role:</b> Solo Full-Stack Engineer &nbsp;·&nbsp; <b>Period:</b> 2024 – Present &nbsp;·&nbsp; <b>Type:</b> Production product
</p>

---

## Why this project

Students juggle fragmented tools for notes, revision, quizzes, and planning. Raw ChatGPT sessions rarely become structured study artifacts. StudyBuddy packages those workflows into one authenticated product — generate, save, quiz, revise, and plan — with usage limits and paid unlocks that can sustain the LLM cost of a live product.

| Registered users | Core AI tools | Premium | Hosting |
| :---: | :---: | :---: | :---: |
| **1,500+** | **9+** | **₹99 / $2 · 30 days** | **Vercel + Neon** |

Live: [study-buddy-pi-rust.vercel.app](https://study-buddy-pi-rust.vercel.app/)

---

## Product gallery

<table>
  <tr>
    <td width="50%"><img src="public/assets/dash.png" alt="Dashboard" /><br/><sub>Dashboard — usage summary and feature hub</sub></td>
    <td width="50%"><img src="public/assets/chat.png" alt="AI chat" /><br/><sub>AI tutor chat — streaming, markdown, LaTeX</sub></td>
  </tr>
  <tr>
    <td><img src="public/assets/notesgen.png" alt="Notes generator" /><br/><sub>Notes generator — files, OCR, structured output</sub></td>
    <td><img src="public/assets/planner.png" alt="Study planner" /><br/><sub>Study planner — goals, timers, progress</sub></td>
  </tr>
  <tr>
    <td><img src="public/assets/summarizer.png" alt="Notes summarizer" /><br/><sub>Notes summarizer — PDF / DOCX / text</sub></td>
    <td><img src="public/assets/visuals.png" alt="Visuals generator" /><br/><sub>Visuals generator — Mermaid, charts, export</sub></td>
  </tr>
</table>

<p align="center">
  <img src="public/assets/features.png" alt="Feature overview" width="920" />
  <br/>
  <sub>Feature overview</sub>
</p>

---

## Overview

StudyBuddy is a production AI study platform built with the Next.js App Router. It turns lectures, PDFs, and prompts into notes, quizzes, revision kits, study plans, and visuals using Google Gemini (`gemini-2.5-flash-lite`).

The product ships with:

- NextAuth (credentials + Google)
- Freemium gating via Razorpay
- Redis-backed rate limits and caching
- AES-GCM encrypted chat storage on Neon Postgres
- An admin analytics surface for DAU / WAU / MAU and AI cost tracking

---

## Architecture

```
Browser
  → Next.js App Router (RSC + Route Handlers)
      → Feature gate (subscription + daily usage)
          → Gemini  ·  Neon Postgres  ·  Redis
```

Data lives on **Neon Postgres** via a pooled `pg` client (not Prisma). Redis caches user/subscription state and enforces IP rate limits. **UploadThing** handles files. **Razorpay** covers order, verify, webhook, and reconcile-cron paths.

```mermaid
flowchart LR
  client[Browser]
  next[Next.js App Router]
  gate[Feature gate]
  gemini[Gemini 2.5 Flash-Lite]
  neon[Neon Postgres]
  redis[Redis]
  ut[UploadThing]
  rzp[Razorpay]

  client --> next
  next --> gate
  gate --> gemini
  gate --> neon
  gate --> redis
  next --> ut
  next --> rzp
  rzp --> next
```

---

## Highlights

- Shipped a production app with auth, freemium limits, Razorpay premium, encrypted chat, and admin observability — scaling to **1,500+ registered users**.
- Nine primary AI tools: chat, notes, summarizer, Q&A, revision kit, NeoAssign, visuals, quiz generator, and study planner.
- Atomic usage limits, Redis caching, HMAC webhooks, and payment reconciliation for reliable monetization.
- Gemini cost control via flash-lite, a last-10 chat context window, and monthly token/cost rollups.

---

## Feature groups

### AI study tools

- **AI Chatbot** — streaming tutor with LaTeX/markdown, last-10 message context, optional Tavily search, multimodal image/PDF input, AES-GCM encrypted message store.
- **Notes Generator & Summarizer** — multimodal note generation; client PDF/DOCX parsing and OCR (`pdfjs`, `mammoth`, `tesseract`); PDF/DOCX export.
- **Q&A Generator & Last-Minute Revision Kit** — difficulty-aware Q&A; high-yield revision sections, formulas, exam hacks, and flashcards.
- **Quiz Generator** — MCQ with easy/medium/hard, timed attempts, persistence to `quiz_results`, review history.
- **NeoAssign & Visuals** — structured assignment generation and Mermaid/chart visuals with PNG/PDF export (premium-gated).
- **Study Planner** — markdown → structured `plan_json`, timers, progress tracking, Recharts analytics for premium interactive plans.

### Product surface

- Dashboard as control center with usage summary and feature cards.
- Saved responses, share links (24h expiry + view counts), profiles/avatars.
- Pricing page with geo-aware INR/USD pricing; PaymentModal + Razorpay checkout.
- Blog CMS, reviews/testimonials, and admin dashboard for metrics, usage, and bulk email.

---

## Monetization & access control

- Free vs premium daily limits enforced at every AI route via feature-access + usage-limits transactions.
- 30-day rolling premium; Razorpay HMAC webhooks, idempotent `payment_events`, amount checks, and reconcile cron for missed activations.
- Geo pricing: **₹99 INR / $2 USD** for a 30-day unlock.

---

## Engineering deep-dives

**Encrypted chat at rest** — AES-GCM + PBKDF2 with batch decrypt on read across `chat_messages`, `gen_ai_messages`, and `saved_messages`.

**Caching & scale** — Redis user cache, GenAI chat/message cache keys, quiz-results invalidation, rate-limit with in-memory fallback, connection pooling.

**Document pipelines** — UploadThing → Gemini for images/PDFs; client OCR/DOCX; cleanup of uploaded keys after processing.

**Admin observability** — pre-aggregated DAU/WAU/MAU, feature usage, and top users by AI cost.

---

## Tech stack

| Layer | Stack |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Data | Neon PostgreSQL (`pg` pool), Redis |
| Auth | NextAuth (credentials + Google OAuth) |
| AI | Google Gemini 2.5 Flash-Lite, Tavily (optional search) |
| Payments | Razorpay (order, verify, HMAC webhook, reconcile cron) |
| Files | UploadThing |
| UI | Tailwind CSS, shadcn/ui, Framer Motion, Recharts, Mermaid |
| Hosting | Vercel |

---

## Outcome

Live product with **1,500+ registered users** and **4,000+ monthly views**. End-to-end ownership from product UX through billing, storage encryption, and operational analytics.

---

## Author

**Zaid Ahmed Ansari** — Solo Full-Stack Engineer

[LinkedIn](https://www.linkedin.com/in/zaid-ahmed-ansari-aa9272293/) · [Live demo](https://study-buddy-pi-rust.vercel.app/) · [ahmedzaid2627@gmail.com](mailto:ahmedzaid2627@gmail.com)
