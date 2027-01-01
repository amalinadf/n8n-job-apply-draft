# Rencana Sistem Otomasi Lamaran Kerja dengan n8n (Auto Gmail Draft + CV)

Dokumen ini menjelaskan rekomendasi stack, arsitektur sistem, alur data per node, rancangan prompt AI, mitigasi risiko, dan langkah setup untuk membuat workflow **n8n** yang mengubah info lowongan kerja (LinkedIn) menjadi **Gmail Draft** yang sudah berisi kalimat personal sesuai kriteria loker + lampiran **CV PDF**, sehingga tetap bisa direview manual sebelum dikirim.

---

## 1. Rekomendasi Stack ("Enaknya Pakai Apa?")

### A. Trigger / Input Awal
| Opsi | Kelebihan | Kekurangan | Cocok Untuk |
|---|---|---|---|
| **Telegram Bot** ⭐ *(Rekomendasi)* | Enak dipakai di HP & laptop; tinggal copy-paste JD/email HR; bisa sekaligus kirim notifikasi balik & status draft | Perlu bikin bot di `@BotFather` (~2 menit) | Sering scroll LinkedIn dari HP & mau cepat |
| **n8n Form Trigger** | Paling simpel disetup; ada field terpisah (Email HR, Link, Teks JD, Catatan) | Kurang enak kalau buka dari HP | Mayoritas nyari loker dari laptop |
| **Google Sheet** | Sekaligus jadi database tracking lamaran | Agak repot copy-paste ke cell kalau dari HP | Suka rekap semua lamaran di satu tabel |
| **Gmail Trigger (LinkedIn Alert)** | Paling otomatis tanpa copy-paste | Banyak loker LinkedIn tidak mencantumkan email HR di alert email | Tambahan di Phase 2 |

**Rekomendasi utama:** Pakai **Telegram Bot** atau **n8n Form Trigger**. Kalau baru pertama kali coba n8n dan mau cepat jalan, mulai dari **n8n Form Trigger** dulu; nanti gampang tinggal ganti/tambah trigger Telegram.

### B. AI / LLM
| Opsi | Catatan |
|---|---|
| **Google Gemini (`gemini-2.5-flash`)** ⭐ *(Rekomendasi)* | Ada free tier / sangat murah, cepat, Bahasa Indonesia & Inggris natural untuk email lamaran |
| **OpenAI (`gpt-4o-mini` / `gpt-4.1-mini`)** | Hasil sangat konsisten untuk structured JSON, harga murah |
| **Anthropic (`claude-3.5-haiku` / `sonnet`)** | Gaya bahasa cover letter paling natural & tidak kaku, sedikit lebih mahal |

### C. Penyimpanan CV & Email
- **CV PDF:** **Google Drive** (tinggal ganti file kalau update CV, workflow tidak perlu diedit).
- **Email Output:** **Gmail Node → Operation: `Create a Draft`** (status selalu *Draft*, tidak pernah auto-send).
- **Tracking (Opsional / Phase 2):** **Google Sheet** (mencatat tanggal, perusahaan, posisi, email HR, status draft, dan mencegah kirim duplikat).

---

## 2. Arsitektur & Cara Kerja Sistem

```mermaid
flowchart TD
    A["Input: Form / Telegram / Sheet\n(Teks JD + Email HR + Link)"] --> B["Extract & Normalize Input\n(Edit Fields / Set)"]
    B --> C["Cek Email di Gmail\n(to:email_hr in:sent OR in:drafts)"]
    C --> D{"Sudah pernah ada\nSent / Draft?"}
    D -- "Ya (Email sama)" --> E["Cek Posisi / Subjek:\nRole sama persis?"]
    E -- "Role sama / duplikat" --> X["Stop & Kirim Notif:\n'Sudah pernah dikirim/draft'\n+ Tanggal & Subjek lama"]
    E -- "Role berbeda" --> W["Lanjut dengan Warning:\n'Pernah kontak HR ini untuk posisi lain'"]
    D -- "Tidak" --> F["Fallback Cek Google Sheet\n(Company + Role / Link JD)"]
    F -- "Duplikat" --> X
    F -- "Belum pernah" --> G["Load Profil & Ringkasan CV\n(Google Docs / Set Node)"]
    W --> G
    G --> H["AI Node (Gemini / OpenAI)\n+ Structured Output Parser"]
    H --> I["Parse Output JSON\n(to, subject, body_html, company, role)"]
    I --> J{"Email HR ditemukan?"}
    J -- "Tidak" --> K["Biarkan 'to' kosong / tetap buat Draft\n+ Beri tanda [ISI EMAIL HR]"]
    J -- "Ya" --> L["Google Drive: Download CV PDF"]
    K --> L
    L --> M["Merge Data Email + Binary CV"]
    M --> N["Gmail: Create a Draft\n(To, Subject, Body, Attachment CV)"]
    N --> O["Log ke Google Sheet\n+ Kirim Notifikasi Selesai"]
```

### Alur Ringkas (End-to-End)
1. **Kamu input lowongan:** Copy-paste teks deskripsi pekerjaan (JD) dari LinkedIn (plus email HR kalau ada).
2. **Normalisasi data:** n8n merapikan input (lowercase email, hapus spasi berlebih, ambil URL/link loker).
3. **Cek duplikat (Anti-Double Apply):**
   - n8n langsung mencari di **Gmail** dengan query `to:<email_hr> (in:sent OR in:drafts)` untuk melihat apakah kamu **sudah pernah mengirim email** atau **sudah punya draft** ke alamat HR tersebut.
   - Jika tidak ditemukan di Gmail (atau email HR kosong), n8n juga mengecek **Google Sheet** berdasarkan kombinasi `company + role` atau `link_jd`.
   - Kalau terdeteksi duplikat, workflow **berhenti** dan mengirim notifikasi (tanggal, subjek, dan status email sebelumnya).
4. **AI menyusun email:** Jika belum pernah apply, LLM mencocokkan kriteria loker dengan **profil asli / ringkasan CV kamu**, mendeteksi bahasa JD (Indonesia/Inggris), lalu menghasilkan JSON berisi `to`, `subject`, `body_html`, `company`, dan `role`.
5. **Ambil CV terbaru:** n8n mengunduh file CV PDF kamu dari Google Drive dalam bentuk *binary*.
6. **Buat Draft di Gmail:** Node Gmail membuat **Draft** lengkap dengan penerima, subjek, isi email rapi, dan lampiran file CV.
7. **Notifikasi & Tracking:** Log disimpan ke Google Sheet dan kamu dapat pesan konfirmasi bahwa draft sudah siap direview di folder **Drafts** Gmail.

---

## 3. Detail Tiap Node di n8n

| No | Node | Tipe / Konfigurasi Utama | Fungsi |
|---|---|---|---|
| 1 | **Trigger** | `n8n Form Trigger` *atau* `Telegram Trigger` | Menerima teks lowongan & (opsional) email HR / link loker |
| 2 | **Normalize Input** | `Set` / `Code` | Merapikan email (lowercase/trim) & extract email HR kalau masih nyampur di teks JD |
| 3 | **Check Gmail Duplicate** | `Gmail` (`Get Many Messages`) | Cek riwayat email dengan query `to:{{ $json.email_hr }} (in:sent OR in:drafts)` |
| 4 | **Duplicate Router** | `If` / `Switch` | Tentukan lanjut buat draft, beri warning (email sama tapi role beda), atau stop & kirim notif duplikat |
| 5 | **Check Sheet Duplicate** *(Opsional)* | `Google Sheets` (`Lookup Row`) | Fallback cek duplikat lewat `company + role` / `link_jd` (berguna kalau email HR belum ada di JD) |
| 6 | **My Profile** | `Set` / `Google Docs` | Menyimpan ringkasan pengalaman, project, skill, kontak, & link portofolio/LinkedIn kamu sebagai *ground truth* |
| 7 | **LLM Draft Generator** | `Basic LLM Chain` + `Google Gemini Chat Model` + `Structured Output Parser` | Menyusun subjek & body email sesuai kriteria loker dalam format JSON ketat |
| 8 | **Download CV** | `Google Drive` (`Download File`) | Mengambil file CV `.pdf` dalam bentuk binary (`data`) |
| 9 | **Create Draft** | `Gmail` (`Create a Draft`) | Membuat draft Gmail dengan `To`, `Subject`, `Message (HTML)`, dan `Attachment` dari binary `data` |
| 10 | **Log & Notify** | `Google Sheets` (`Append Row`) + `Telegram` (`Send a text message`) | Mencatat riwayat lamaran & mengirim ringkasan loker + konfirmasi bahwa draft sudah masuk Gmail |

### Detail Logika Pengecekan Duplikat (Anti-Double Apply)
Kenapa sebaiknya cek di **Gmail** *sekaligus* **Google Sheet**? Karena kalau dulu kamu pernah kirim email **manual** (bukan lewat n8n), emailnya tidak ada di Google Sheet — tapi **pasti ada di Gmail Sent**.

| Kondisi yang Ditemukan | Aksi Sistem |
|---|---|
| `email_hr` ada di **Gmail Sent** (role sama / subjek mirip) | **STOP** — Jangan buat draft baru. Kirim notif: *"Kamu sudah pernah kirim email ke `hr@x.com` tanggal `12 Des` dengan subjek `...`"* |
| `email_hr` ada di **Gmail Drafts** | **STOP** — Kirim notif: *"Draft untuk `hr@x.com` sudah ada di folder Drafts, tinggal direview."* |
| `email_hr` ada di **Gmail Sent**, tapi **role/posisi berbeda** | **Lanjut dengan Warning** — Tetap buat draft (kalau kamu memang mau apply posisi lain di perusahaan sama), tapi tambahkan catatan peringatan di notifikasi & awal body draft (yang nanti kamu hapus saat review). |
| `email_hr` kosong, tapi `company + role` atau `link_jd` sudah ada di **Google Sheet** | **STOP** — Kirim notif duplikat berdasarkan data sheet. |
| Tidak ditemukan di Gmail maupun Sheet | **Lanjut normal** — Generate email + lampirkan CV + simpan sebagai Draft. |

> [!NOTE]
> **Pengaturan penting di node `Gmail: Get Many Messages`:**
> - Set `Limit` kecil saja (misal `5`) dan `Simplify: true`.
> - Pastikan opsi **Always Output Data** diaktifkan di tab *Settings* node tersebut! Kalau tidak diaktifkan, saat hasil pencarian kosong (artinya *belum pernah kirim*), workflow n8n akan berhenti total dan tidak lanjut ke node berikutnya.
> - Gunakan `If` node untuk mengecek apakah `$json.id` ada (`exists`) atau tidak.

> [!TIP]
> **Trik penting di n8n soal file attachment (Binary Data):**
> Letakkan node **Google Drive: Download File** *tepat sebelum* node **Gmail: Create a Draft**. Jangan taruh node `LLM` atau `Set` di antara Download File dan Gmail, karena binary data sering hilang/tidak terbawa ke node berikutnya. Di node Gmail, cukup referensi field teks pakai ekspresi seperti `{{ $('LLM Draft Generator').item.json.output.subject }}`, sedangkan attachment mengambil binary `data` dari node Google Drive sebelumnya.

---

## 4. Rancangan Prompt AI & Schema Output

### Contoh Output Schema (JSON)
```json
{
  "to": "hr@perusahaan.com",
  "company": "PT Contoh Teknologi",
  "role": "Frontend Engineer",
  "language": "id",
  "subject": "Application for Frontend Engineer - Nama Kamu",
  "body_html": "<p>Halo Tim HR...</p><p>...</p><p>Salam hangat,<br>Nama Kamu</p>",
  "cv_variant": "frontend"
}
```

### Prinsip System Prompt
- **Anti-halusinasi:** AI *hanya* boleh menyebut skill, project, tools, dan pengalaman yang tertulis di node `My Profile`. Tidak boleh mengarang angka atau pengalaman.
- **Sesuaikan bahasa:** Ikuti bahasa yang dipakai di JD (JD bahasa Indonesia → email bahasa Indonesia profesional santai; JD bahasa Inggris → email bahasa Inggris profesional).
- **Ringkas & to the point:** Maksimal 3–4 paragraf pendek (~120–180 kata) supaya enak dibaca HR.
- **Sebutkan kecocokan nyata:** Pilih 2–3 kriteria terpenting dari JD dan hubungkan langsung dengan pengalaman relevan kamu.
- **Fallback email kosong:** Jika email HR tidak ada di teks yang kamu paste, kembalikan `"to": ""` (jangan mengarang email).
- **Sebutkan lampiran:** Pastikan di kalimat penutup menyebutkan bahwa CV sudah dilampirkan.

---

## 5. Fitur Tambahan (Phase 2 — Kalau Versi Awal Sudah Jalan)

1. **Multi-CV Otomatis:** Kalau kamu punya beberapa versi CV (misal: `CV_Frontend.pdf`, `CV_Fullstack.pdf`, `CV_Data.pdf`), pakai node `Switch` berdasarkan output `cv_variant` dari AI untuk mengunduh file CV yang paling sesuai.
2. **Anti-Duplikat & Tracker:** Simpan log setiap draft ke Google Sheet (`Tanggal`, `Perusahaan`, `Role`, `Email HR`, `Link JD`, `Status Draft`). Sebelum memproses, cek apakah `Email HR` / `Link JD` sudah ada.
3. **Deteksi Keyword Wajib:** Beberapa HR minta format subjek khusus (misal: `FE_NamaLengkap`). Prompt AI bisa disuruh membaca aturan subjek tersebut dari teks JD dan memprioritaskannya.
4. **Follow-up Reminder:** Workflow terjadwal mingguan yang mengecek baris di Google Sheet yang sudah dikirim > 7 hari tanpa balasan, lalu mengirim pengingat ke Telegram.

---

## 6. Risiko & Mitigasi

| Risiko | Mitigasi |
|---|---|
| **Akun LinkedIn kena limit / ban** | **Jangan** pakai bot scraping otomatis ke akun LinkedIn. Tetap gunakan input manual cepat (copy-paste teks JD). |
| **Double apply ke HR yang sama** | Cek otomatis ke **Gmail (`in:sent OR in:drafts`)** + fallback **Google Sheet** (`company + role` / `link_jd`). Aktifkan *Always Output Data* pada node pencarian Gmail. |
| **Email salah kirim / typo** | Wajib pakai **Gmail `Create a Draft`** (bukan `Send a Message`). Review manual dulu sebelum klik *Send*. |
| **AI mengarang skill/pengalaman** | Kunci instruksi prompt agar hanya mengambil fakta dari `My Profile` dan selalu cek saat review draft. |
| **Attachment CV tidak ikut masuk** | Pastikan node `Google Drive: Download File` berada tepat sebelum `Gmail: Create a Draft` dan binary property name-nya cocok (default: `data`). |
| **OAuth Gmail gagal / expired** | Saat bikin OAuth Consent Screen di Google Cloud Console, ubah status atau tambahkan email kamu di *Test Users* (dan jika memakai *Production* mode untuk penggunaan pribadi, token tidak expired tiap 7 hari). |

---

## 7. Checklist Setup Awal

1. **Siapkan n8n** (self-host Docker / VPS / n8n Cloud).
2. **Upload CV PDF** ke Google Drive dan catat `File ID`-nya (atau nama filenya).
3. **Siapkan Credentials di n8n:**
   - Google Gemini API Key (dari Google AI Studio) atau OpenAI API Key.
   - Google Drive OAuth2.
   - Gmail OAuth2 (pastikan scope mengizinkan pembuatan Draft).
   - *(Jika pakai Telegram)* Bot Token dari `@BotFather` + `chat_id` kamu.
4. **Isi `My Profile`** dengan ringkasan CV yang akurat (nama, kontak, pengalaman, project unggulan, skill, link GitHub/Portofolio/LinkedIn).
5. **Import & Test Workflow:** Coba paste 1 lowongan nyata (bahkan bisa pakai email kamu sendiri dulu sebagai uji coba), lalu cek folder **Drafts** di Gmail apakah isi, format HTML, dan lampiran CV sudah rapi.
