# n8n Job Apply Auto-Draft (Anti-Duplicate + CV)

Workflow **n8n** untuk mengotomatiskan pembuatan **draft email lamaran kerja di Gmail** dari teks lowongan LinkedIn — lengkap dengan pengecekan duplikat dan lampiran CV PDF otomatis dari Google Drive.

> **Human-in-the-loop:** Workflow ini **selalu menyimpan email sebagai Draft**, tidak pernah auto-send, sehingga tetap bisa direview manual sebelum dikirim.

## Fitur Utama
- **Form Input Praktis:** Paste teks deskripsi lowongan (JD), email HR (opsional — otomatis diekstrak dari teks JD jika kosong), link lowongan, dan catatan tambahan.
- **Anti-Double Apply (Gmail Check):** Otomatis mengecek `to:<email_hr> (in:sent OR in:drafts)` di Gmail. Jika email HR sudah pernah dikirim atau masih ada di Drafts, workflow berhenti dan menampilkan subjek + status email sebelumnya.
- **AI Tailored Email (`gemini-3.5-flash-lite`):** Menyusun email sesuai kriteria JD dengan berpegang pada fakta profil/CV asli (`My Profile (Ground Truth)`) dan otomatis mengikuti bahasa JD (Indonesia / Inggris).
- **Auto Attach CV:** Mengunduh file CV PDF terbaru dari Google Drive dan melampirkannya langsung ke Gmail Draft.
- **Google Sheet Tracker:** Otomatis mencatat setiap draft lamaran (tanggal, perusahaan, posisi, email HR, subjek, bahasa, link lowongan, status, catatan) ke spreadsheet.

## Isi Repository
- [`workflow-n8n-job-apply-draft.json`](./workflow-n8n-job-apply-draft.json) — File workflow n8n siap import.
- [`SETUP.md`](./SETUP.md) — Panduan singkat import & setup credentials.
- [`plan-n8n-job-apply-draft.md`](./plan-n8n-job-apply-draft.md) — Dokumen arsitektur, alur node, logika duplikat, dan mitigasi risiko.

## Keamanan
File JSON yang di-commit **tidak berisi** API key, Client Secret, maupun token OAuth — seluruh credentials dikelola langsung di dalam instance n8n lokal masing-masing.
