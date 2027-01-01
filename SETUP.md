# Panduan Import & Setup Workflow n8n

File workflow siap import: [workflow-n8n-job-apply-draft.json](file:///Users/amalinadwi/.t3/scratch/2027-01-01-eh-gw-mau-bikin-n8n-bf2a8b94/workflow-n8n-job-apply-draft.json)

## Stack yang Dipakai (Paling Aman & Simpel)
- **Trigger:** `n8n Form Trigger` (aman, nggak scraping LinkedIn, nggak perlu bikin bot Telegram dulu).
- **Anti-Duplicate Check:** `Gmail: Get Many Messages` dengan query `to:<email_hr> (in:sent OR in:drafts)` + `alwaysOutputData: true`. Kalau email HR belum pernah kamu kirim dan nggak ada di Drafts, baru lanjut bikin draft.
- **AI:** `Google Gemini Chat Model` (`gemini-3.5-flash-lite`) + `Structured Output Parser`.
- **CV Attachment:** `Google Drive: Download File` ditaruh **tepat sebelum** node Gmail biar file binary CV nggak hilang.
- **Output:** `Gmail: Create a Draft` (**selalu Draft, tidak pernah auto-send**).
- **Tracker:** `Google Sheets: Append Row` (mencatat setiap draft lamaran ke spreadsheet tracker).

---

## Cara Import & Setup (6 Langkah)

1. **Import JSON ke n8n**
   - Buka n8n → klik tombol **`+`** / menu **`⋮`** → **Import from File** → pilih `workflow-n8n-job-apply-draft.json`.

2. **Sambungkan Credentials (4 akun)**
   - **Gmail OAuth2** → pilih di node `Cek Duplikat di Gmail` dan `Gmail - Create Draft + CV`.
   - **Google Drive OAuth2** → pilih di node `Download CV (Google Drive)`.
   - **Google Sheets OAuth2** → aktifkan **Google Sheets API** di Google Cloud Console (pakai `Client ID` & `Client Secret` yang sama persis kayak Gmail/Drive), lalu pilih di node `Log ke Google Sheet`.
   - **Google Gemini (PaLM) API** → masukkan API key dari Google AI Studio di node `Google Gemini Chat Model`.

3. **Siapkan Google Sheet Tracker**
   - Buat 1 Google Sheet baru dengan nama tab **`Sheet1`** dan header baris 1 persis seperti ini:
     `Tanggal` | `Perusahaan` | `Posisi` | `Email HR` | `Subjek` | `Link Lowongan` | `Status Apply` | `Lokasi` | `Jenis`
   - *(Opsional)* Tambahkan Data Validation dropdown pada kolom `Status Apply` (`Apply`, `HR Interview`, `User interview`, `Reject`, `Offering`) dan `Jenis` (`Intern`, `Full Time`) untuk range `G2:G100` dan `I2:I100`.
   - Di node `Log ke Google Sheet`, pilih spreadsheet tersebut (mode **`From list`**) atau paste `Spreadsheet ID`-nya.

4. **Masukkan File ID CV PDF kamu**
   - Upload CV `.pdf` kamu ke Google Drive → di node `Download CV (Google Drive)`, pilih mode **`From list`** lalu pilih file CV PDF kamu (atau paste `<FILE_ID>` di mode `By ID`).

5. **Isi Data Diri Asli**
   - Buka node `My Profile (Ground Truth)` → pastikan data & ringkasan CV sudah sesuai.

6. **Test & Pakai**
   - Klik **Test workflow** (atau aktifkan workflow dan buka *Production URL* dari node `Form Input Lowongan`).
   - Coba submit 1 lowongan nyata — cek:
     - Kalau email HR **sudah ada di Sent/Drafts**, akan muncul pesan **Duplikat Terdeteksi - Draft Tidak Dibuat**.
     - Kalau **belum ada**, draft baru + lampiran CV akan muncul di **Gmail → Drafts**.
   - Untuk uji coba duplikat: coba submit email HR yang sama dua kali!

> **Catatan:** Jika saat import ada node yang meminta pilih ulang opsi `Operation`, pastikan di node `Gmail - Create Draft + CV` tetap memilih **`Resource: Draft`** dan **`Operation: Create`** (jangan sampai ke `Send`).
