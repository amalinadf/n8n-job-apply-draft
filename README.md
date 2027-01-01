# ✉️ n8n Job Apply Auto-Draft (Anti-Duplicate + CV + Tracker)

An **n8n** workflow that turns LinkedIn job descriptions into tailored **Gmail drafts** — complete with duplicate checking, automatic **CV PDF attachment** from Google Drive, and **Google Sheets application tracking**.

> 🛡️ **Human-in-the-loop by design:** This workflow **always saves emails as Drafts** (never auto-sends), so you can manually review and tweak every application before hitting send.

---

## ✨ Features

- 📝 **Quick Form Trigger** — Paste the job description (JD), optional HR email (auto-extracted from the JD if left blank), job link, and extra notes.
- 🚫 **Anti-Duplicate Check (Gmail)** — Searches `to:<email_hr> (in:sent OR in:drafts)` before creating anything. If you already applied or have a draft, it stops automatically and shows the previous subject & status.
- 🤖 **AI-Tailored Cover Letter (`gemini-3.5-flash-lite`)** — Matches JD requirements to your real profile/CV (`My Profile (Ground Truth)`) and automatically writes in **English** or **Bahasa Indonesia** depending on the JD language.
- 📎 **Auto CV Attachment** — Downloads your latest CV PDF from Google Drive and attaches it straight to the Gmail draft.
- 📊 **Google Sheets Tracker** — Logs every generated draft into your tracker sheet (`Tanggal`, `Perusahaan`, `Posisi`, `Email HR`, `Subjek`, `Link Lowongan`, `Status Apply`, `Lokasi`, `Jenis`), compatible with dropdown pill rules (`G2:G1000` & `I2:I1000`).

---

## 🔄 How It Works

```text
📋 Form Input Lowongan
   ↓
🧹 Normalize & Extract Email
   ↓
❓ Has HR Email?
   ├─ Yes → 🔍 Check Gmail (Sent & Drafts) → 🚫 Stop if duplicate
   └─ No  → Continue without email (fill recipient manually)
   ↓
👤 My Profile (Ground Truth)
   ↓
🤖 AI Generate Email Draft (Gemini 3.5 Flash-Lite + Structured Output Parser)
   ↓
📥 Download CV (Google Drive)
   ↓
✉️ Gmail - Create Draft + CV
   ↓
📊 Log ke Google Sheet
   ↓
✅ Completion Summary
```

---

## 📊 Google Sheet Tracker Columns

| Column | Name | Example |
|---|---|---|
| A | `Tanggal` | `2027-01-01T17:11:57.207Z` |
| B | `Perusahaan` | `Workora` |
| C | `Posisi` | `Software Testing Intern` |
| D | `Email HR` | `hr@company.com` |
| E | `Subjek` | `Application for QA Engineer - Your Name` |
| F | `Link Lowongan` | `https://www.linkedin.com/jobs/view/...` |
| G | `Status Apply` | `Apply` *(dropdown: `Apply`, `HR Interview`, `User interview`, `Reject`, `Offering`)* |
| H | `Lokasi` | `Jakarta (Hybrid)` |
| I | `Jenis` | `Full Time` *(dropdown: `Intern`, `Full Time`)* |

> 💡 **Tip:** Set your Google Sheets Data Validation dropdown ranges to `G2:G1000` and `I2:I1000` so every new row appended by n8n automatically gets colored dropdown pills.

---

## 📂 Repository Contents

- [`workflow-n8n-job-apply-draft.json`](./workflow-n8n-job-apply-draft.json) — Ready-to-import n8n workflow JSON.
- [`SETUP.md`](./SETUP.md) — Step-by-step import & credential setup guide.
- [`plan-n8n-job-apply-draft.md`](./plan-n8n-job-apply-draft.md) — Architecture notes, duplicate-check logic, and risk mitigation.

---

## 🚀 Quick Setup

1. **Import** `workflow-n8n-job-apply-draft.json` into a new n8n workflow (`⋯` → **Import from File**).
2. **Connect credentials** inside n8n:
   - `Google Gemini(PaLM) Api`
   - `Gmail OAuth2`
   - `Google Drive OAuth2`
   - `Google Sheets OAuth2`
3. **Select your files**:
   - In `Download CV (Google Drive)`, switch to **`From list`** and pick your CV PDF.
   - In `Log ke Google Sheet`, switch to **`From list`** and pick your tracker spreadsheet (`Sheet1`).
4. **Publish** the workflow and bookmark the **Form Production URL** for fast daily use.

For detailed instructions, check out [`SETUP.md`](./SETUP.md).

---

## 🔒 Security

This repository contains **no** API keys, OAuth Client Secrets, or access tokens. All credentials live strictly inside your local/self-hosted n8n instance.
