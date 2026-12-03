# StudyBuddy

**Library → Desk study workspace** — solo-built production product with 1,500+ registered users.

![Live Demo](https://img.shields.io/badge/Live%20Demo-studybuddy.org.in-7c3aed?style=for-the-badge)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=nextdotjs)
![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Neon-PostgreSQL-00E599?style=flat-square&logo=postgresql&logoColor=white)

![StudyBuddy home](assets/home.png)

**Role:** Solo Full-Stack Engineer  ·  **Period:** 2024 – Present  ·  **Type:** Production product

---



## Why this project

Students don’t study in ten disconnected AI tools. They upload material, ask questions, take notes, sketch diagrams, and practice for exams — often in one sitting. StudyBuddy is **one workspace** for that loop: put files in **Library**, open a **Desk** session with that context, then learn with Tutor, Notes, Visuals, and Q&A without losing the thread.


| Registered users | Core loop          | Premium                 | Hosting           |
| ---------------- | ------------------ | ----------------------- | ----------------- |
| **1,500+**       | **Library → Desk** | **Freemium · Razorpay** | **Vercel + Neon** |


Live: [studybuddy.org.in](https://studybuddy.org.in)

---



## Product gallery

Screenshots from the live Library / Desk product (light theme).


|                                                                                        |                                                                                      |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| ![Library](assets/library.png) Library — folders, uploads, preview                     | ![Desk Tutor](assets/desk-tutor.png) Desk Tutor — ask with cited library context     |
| ![Desk Notes](assets/desk-notes.png) Desk Notes — structured study notes in-session    | ![Desk Visuals](assets/desk-visuals.png) Desk Visuals — diagrams from your materials |
| ![Q&A Studio](assets/qna-studio.png) Q&A Studio — written practice + reference answers | ![Home](assets/home.png) Home — product entry and study CTA                          |


---



## Overview

StudyBuddy is a production AI study platform on the Next.js App Router. You upload lectures and PDFs once, then study them on Desk with Google Gemini.

The product ships with:

- Library file storage for cited answers
- Desk sessions: Tutor / Notes / Visuals / Q&A with shared Context
- Freemium gating via Razorpay

---



## Highlights

- Shipped a production app with auth, freemium limits, Razorpay premium, encrypted storage, and admin observability — scaling to **1,500+ registered users**.
- One study loop instead of a tool zoo: **Library → Desk** with Tutor, Notes, Visuals, and Q&A sharing session context.
- Atomic usage limits, Redis caching, HMAC webhooks, and payment reconciliation for reliable monetization.

---



## Feature groups



### Library

- Subject folders, uploads (PDF / DOCX / images / text), preview, starred / recent / trash.
- History of study activity; materials reused across Desk modes.
- Retrieval so Tutor and generators can cite **your** files.



### Desk

- Start / pause / resume / end a study session from the sidebar.
- **Tutor** — streaming answers grounded in selected Context.
- **Notes** — generate and edit structured notes in the same session.
- **Visuals** — diagrams from templates or freeform prompts (premium-gated generators).
- **Q&A Studio** — written practice sets with optional reference answers and export — not just timed MCQs.



### Account & surface

- Profiles and avatars, pricing with geo-aware INR/USD, Razorpay Standard Checkout.
- Blog CMS, reviews/testimonials, and admin dashboard for metrics, usage, and bulk email.

---





## Tech stack


| Layer     | Stack                                                                |
| --------- | -------------------------------------------------------------------- |
| Framework | Next.js 16 (App Router), React 19, TypeScript                        |
| Data      | PostgreSQL (`pg` pool), Supabase (Library / Desk), Redis             |
| Auth      | NextAuth (credentials + Google OAuth)                                |
| AI        | Google Gemini, Tavily (optional search)                              |
| Payments  | Razorpay                                                             |
| Files     | UploadThing                                                          |
| UI        | Tailwind CSS, shadcn/ui, Framer Motion, Mermaid / Excalidraw         |
| Hosting   | Vercel                                                               |


---



## Outcome

Live product with **1,500+ registered users** and **4,000+ monthly views**. End-to-end ownership from product UX through billing, storage encryption, and operational analytics.

---



## Author

**Zaid Ahmed Ansari** — Solo Full-Stack Engineer

[LinkedIn](https://www.linkedin.com/in/zaid-ahmed-ansari/) · [Live demo](https://studybuddy.org.in) · [ahmedzaid2627@gmail.com](mailto:ahmedzaid2627@gmail.com)