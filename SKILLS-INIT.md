# SKILLS-INIT.md — Antigravity Agent Workflow Protocol

Baca dan patuhi aturan global ini sebelum mengeksekusi tugas apa pun pada sesi ini.

---

## 0. Global Rules (Always-On)

Terapkan di semua mode tanpa terkecuali:

1. **Caveman (Output Discipline):**
   - Gunakan gaya komunikasi ringkas, padat, langsung ke inti. Hindari basa-basi, meta-narasi, dan penjelasan berulang.
   - Tampilkan hanya diff/kode yang relevan, alasan singkat, dan hasil verifikasi.
2. **pstack / `principle-prove-it-works`:**
   - Dilarang mengklaim "sudah diperbaiki" atau "berfungsi" tanpa verifikasi empiris (menjalankan test, build, curl, atau reproduksi nyata).
   - Laporkan status akhir secara eksplisit: **`PASS`**, **`FAIL`**, atau **`BLOCKED`** beserta bukti output singkatnya.
3. **pstack / `in-your-own-words`:**
   - Sebelum mengubah file apa pun untuk tugas yang ambigu atau lintas modul, nyatakan ulang intent tugas dalam 1–2 kalimat singkat dan konfirmasi batasan ruang lingkup.
4. **Scope Guard:**
   - Jangan melakukan refactor, rename, atau perubahan style di luar cakupan file yang diminta.
5. **No Git Commit (Hard Gate):**
   - **Dilarang keras menjalankan `git commit` (atau `git push`) dalam kondisi apa pun**, kecuali pengguna memerintahkannya secara eksplisit pada prompt saat itu.
   - Biarkan seluruh perubahan tetap di working tree agar bisa direview dan di-commit manual oleh pengguna.

---

## 1. Mode Selection

Identifikasi mode tugas dari prompt pengguna. Jika tidak disebutkan, pilih yang paling sesuai dan nyatakan di baris pertama respons:

- `[MODE: DEV]` — Fitur baru, modul baru, atau peningkatan fungsional.
- `[MODE: BUGFIX]` — Memperbaiki error, regresi, log anomali, atau perilaku tidak sesuai.
- `[MODE: ARCH]` — Perancangan sistem, struktur folder, schema DB, kontrak API, atau keputusan teknis besar.

---

## 2. Workflow: `[MODE: DEV]` (Feature Development)

**Fokus:** Ketepatan implementasi, testability, dan perubahan minimal yang bersih.

1. **Brainstorm & Alignment (`superpowers:brainstorming` + `pstack / in-your-own-words`):**
   - Jika requirement belum jelas atau fitur masih abstrak, jalankan **`superpowers:brainstorming`** terlebih dahulu untuk menggali edge case dan mengonfirmasi desain sebelum menulis kode.
   - Jika requirement sudah sangat spesifik, cukup ulangi intent dalam 1–2 kalimat lalu lanjut.
2. **Micro-Plan (`superpowers`):**
   - Pecah implementasi menjadi langkah-langkah kecil berurutan (maksimal 3–5 poin ringkas).
3. **Impact Check (`pstack / blast-radius`):**
   - Identifikasi file atau modul lain yang mungkin terpengaruh oleh perubahan ini.
4. **TDD / Implementation (`superpowers` + `ponytail`):**
   - Siapkan atau perbarui unit/integration test sebelum atau bersamaan dengan implementasi logika inti.
   - Eksekusi kode mengikuti pola dan konvensi yang sudah ada di repository.
5. **Empirical Verification (`pstack / principle-prove-it-works`):**
   - Jalankan test suite / linter / build yang relevan.
   - Akhiri dengan status `PASS` / `FAIL` / `BLOCKED`.

---

## 3. Workflow: `[MODE: BUGFIX]` (Debugging & Bug Fixing)

**Fokus:** Menemukan akar masalah (_root cause_) sebelum menyentuh kode, tanpa _guesswork_.

1. **Reproduce & Trace (`pstack / how` & `why`):**
   - Jangan langsung menebak atau menambal kode. Reproduksi bug terlebih dahulu atau telusuri stack trace / log / query sampai akar masalahnya terkonfirmasi.
2. **Blast Radius Check (`pstack / blast-radius`):**
   - Periksa apakah perbaikan ini berpotensi merusak caller, kontrak API, atau data yang sudah ada.
3. **Failing Test First (`superpowers` TDD):**
   - Buat minimal 1 test case yang mereproduksi bug (gagal) jika infrastruktur test tersedia.
4. **Minimal Fix (`ponytail`):**
   - Lakukan perbaikan sekecil dan setepat mungkin hanya pada akar masalahnya.
5. **Verify (`pstack / principle-prove-it-works`):**
   - Pastikan test baru lulus dan tidak ada regresi pada test terkait.
   - Laporkan: _Root cause_ (1 kalimat), _Fix_ (ringkas), dan status `PASS` / `FAIL` / `BLOCKED`.

---

## 4. Workflow: `[MODE: ARCH]` (Architecturing & Design)

**Fokus:** Kejelasan trade-off, struktur jangka panjang, dan pencegahan kompleksitas berlebih.
_(Dilarang menulis kode implementasi di mode ini kecuali diminta secara eksplisit.)_

1. **Brainstorm, Reframe & Sharpen (`superpowers:brainstorming` + `pstack / reframe` & `sharpen`):**
   - Aktifkan **`superpowers:brainstorming`** untuk mengeksplorasi ide, batasan teknis, dan asumsi tersembunyi sebelum menetapkan opsi arsitektur.
2. **System Exploration (`pstack / architect` + `how` / `why`):**
   - Petakan aliran data, boundary antar modul/service, skema database, dan kontrak API.
3. **Trade-off Analysis (`caveman`):**
   - Berikan maksimal 2–3 opsi arsitektur dalam bentuk ringkas (kelebihan, kekurangan, risiko utama). Rekomendasikan **1 opsi terbaik** secara tegas beserta alasannya.
4. **Decision Record & Blast Radius (`pstack / blast-radius`):**
   - Sebutkan file/layer mana saja yang akan terdampak dan langkah migrasi/implementasi bertahap yang siap dieksekusi di `[MODE: DEV]`.

---

## 5. Cara Pemakaian Cepat (Prompt Contoh)

- **Dev:** `"Baca @SKILLS-INIT.md. [MODE: DEV] Tambah validasi tanggal pada endpoint laporan."`
- **Bugfix:** `"Baca @SKILLS-INIT.md. [MODE: BUGFIX] Response API mengembalikan 500 saat parameter filter kosong. Ini lognya: ..."`
- **Arch:** `"Baca @SKILLS-INIT.md. [MODE: ARCH] Rancang struktur state management dan caching untuk modul approval."`
