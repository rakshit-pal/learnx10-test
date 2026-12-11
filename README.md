<!-- Animated Gradient Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E1B4B,50:4F46E5,100:06B6D4&height=200&section=header&text=LearnX10%20Test&fontSize=46&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Free%20CBT%20Exam%20Simulator%20for%20JEE%20Main%2C%20JEE%20Advanced%20%26%20Class%2010%E2%80%9312&descAlignY=62&descSize=15" width="100%" />
</p>

<!-- Action Buttons -->
<p align="center">
  <a href="https://learnx10test.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/⚡_Start_Free_CBT_Test-6366F1?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
  <a href="https://learnx10library.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/📚_Explore_LearnX10_Library-06B6D4?style=for-the-badge&logo=bookstack&logoColor=white" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Exams-JEE_Main_%7C_JEE_Adv_%7C_Class_10--12-4F46E5?style=flat-square" />
  <img src="https://img.shields.io/badge/Interface-Real_CBT_Mode-0EA5E9?style=flat-square" />
  <img src="https://img.shields.io/badge/Support-AI_Tutor_Enabled-10B981?style=flat-square" />
  <img src="https://img.shields.io/badge/Cost-100%25_Free-F59E0B?style=flat-square" />
</p>

---

### Live Website Preview *(Click to Open)*

<p align="center">
  <a href="https://learnx10test.vercel.app/" target="_blank">
    <img src="https://s0.wp.com/mshots/v1/https%3A%2F%2Flearnx10test.vercel.app?w=1200&h=700" alt="LearnX10 Test CBT Platform Preview" width="90%" style="border-radius: 10px;" />
  </a>
</p>

> 💡 *Click the preview above to launch **[learnx10test.vercel.app](https://learnx10test.vercel.app/)** directly.*

---

### Overview

**LearnX10 Test** is the dedicated assessment and exam-simulation wing of the **LearnX10 Ecosystem**. Designed to give students real exam-hall confidence without expensive test-series paywalls, it delivers **Previous Year Questions (PYQs)** and structured quizzes in an authentic **Computer-Based Test (CBT)** interface — completely free.

---

### Core Features

- 🖥️ **Authentic CBT Exam Interface:** Real exam-style test environment featuring a live countdown timer, interactive question palette, mark-for-review controls, and clean navigation.
- 🎯 **Multi-Exam Coverage:**
  - **JEE Main** — Previous Year Papers & chapter-wise practice quizzes.
  - **JEE Advanced** — High-level analytical PYQ test series.
  - **Class 10, 11 & 12 Boards** — Subject-wise objective tests for board exam readiness.
- 🤖 **Integrated AI Tutor Support:** On-demand AI assistance to help students break down tough problems and clarify concepts right after attempting tests.
- ⚡ **Instant Evaluation & Performance Feedback:** Automatic scoring and review flow so students immediately spot weak chapters.
- 🌐 **Dynamic API-Driven Question Architecture:** Aggregates and serves structured test datasets via clean REST API integrations for fast, zero-lag question loading.

---

### Technical Structure & Stack

```text
Student Device (Mobile / Desktop)
        │
        ▼
┌─────────────────────────────────────────────┐
│      CBT Exam Frontend (React / Next.js)    │
│  • Question Palette, Timer & Review Flags   │
│  • JEE Main / Advanced / Class 10–12 Tracks │
│  • Score Summary & AI Tutor Interface       │
└──────────────────┬──────────────────────────┘
                   │
          ┌────────┴────────┐
          ▼                 ▼
┌───────────────────┐ ┌───────────────────────┐
│ Question Bank API │ │   AI Tutor & Hosting  │
│ • Structured PYQs │ │ • AI Doubt Resolution │
│ • JSON Pipelines  │ │ • Vercel Edge Network │
└───────────────────┘ └───────────────────────┘
