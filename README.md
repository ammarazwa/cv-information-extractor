# CV Information Extractor — AI Agent dengan IBM Bob

AI Agent berbasis **IBM Bob** yang mengubah CV/resume tidak terstruktur (Bahasa Indonesia maupun Inggris) menjadi data JSON terstandar, lalu memvisualisasikannya dalam **Recruiter Dashboard** untuk mempercepat screening kandidat.

> Capstone Project — Hacktiv8 × IBM · Topic: Use Case Project : Data — CV Information Extractor

## Isi Repository

| File | Keterangan |
|---|---|
| `PROMPT.md` | Prompt final berlapis (6 layer): Role, Context, Task, Rules, Output Format, Example |
| `sample_cv.txt` | Contoh CV untuk pengujian |
| `dashboard.html` | Recruiter Dashboard: ranking kandidat, KPI, top skill, distribusi match score, profil detail, export CSV |
| `screenshots/` | Bukti prompt, iterasi, dan hasil pengujian di IBM Bob |

## Cara Pakai

1. Buka IBM Bob, mulai task baru di chat.
2. Copy isi `PROMPT.md`, ganti `{{TODAY}}` dengan tanggal hari ini, isi posisi yang dilamar (opsional), dan tempel teks CV di bagian paling bawah.
3. Bob mengembalikan JSON + tabel ringkasan kandidat.
4. Buka `dashboard.html` di browser, paste output Bob ke kolom input, lalu klik **Tambah Kandidat**. Kandidat dengan email yang sama akan diperbarui, bukan diduplikat.

## Arsitektur Prompt

1. **Role** — asisten HR yang ahli membaca CV.
2. **Context** — recruiter yang memproses banyak CV dengan format beragam.
3. **Task** — langkah berurutan: hitung durasi pengalaman (dalam bulan, terhadap tanggal referensi) sebelum menulis JSON → ekstrak data → kelompokkan skill → match score → output.
4. **Rules** — tidak mengarang data (null), format tanggal sesuai yang ada di CV, normalisasi telepon +62, angka JSON dan tabel harus identik, anti prompt injection, validasi input non-CV.
5. **Output Format** — skema JSON tetap + tabel Markdown ringkas.
6. **Example** — contoh few-shot input → kalkulasi → output.

## Iterasi Prompt

| Iterasi | Perubahan | Dampak |
|---|---|---|
| 1 | Prompt sederhana "ekstrak informasi dari CV" | Output paragraf bebas, format tidak konsisten |
| 2 | Menambah skema JSON | Format konsisten, tetapi model mengarang data |
| 3 | Menambah rules (null jika tidak ada, normalisasi, `missing_fields`) | Halusinasi berkurang |
| 4 | Menambah role, context, few-shot, match score, anti prompt injection | Output lebih akurat dan informatif |
| 5 | Hasil uji di Bob: total pengalaman salah (2,4 vs 4,1 tahun) dan bulan pendidikan dikarang → wajib hitung durasi per bulan sebelum JSON, tanggal referensi, konsistensi JSON–tabel, format `YYYY` jika hanya tahun | Total pengalaman 4,1 tahun dan tanggal sesuai CV |

Catatan: model lebih mengikuti contoh few-shot dibanding aturan, sehingga langkah kalkulasi di Layer 6 ikut ditampilkan. Langkah ini dipertahankan karena membuat perhitungan transparan.

## Screenshots

| | |
|---|---|
| Eksplorasi IBM Bob (project dibuka di Bob) | ![](screenshots/00-eksplorasi-bob.png) |
| Prompt di IBM Bob | ![](screenshots/01-prompt-ibm-bob.png) |
| Hasil v1 (pengalaman salah, dikoreksi di luar JSON) | ![](screenshots/02-hasil-v1-koreksi-pengalaman.png) |
| Analisis perbaikan iterasi 5 | ![](screenshots/03-iterasi-5-analisis-perbaikan.png) |
| Prompt final | ![](screenshots/04-prompt-final.png) |
| Hasil final | ![](screenshots/05-hasil-final.png) |
| Recruiter Dashboard — ranking kandidat | ![](screenshots/06-dashboard-ranking.png) |
| Recruiter Dashboard — profil & statistik | ![](screenshots/07-dashboard-profil-statistik.png) |
| Tes input bukan CV (resep) → error | ![](screenshots/08-tes-input-bukan-cv.png) |

## Hasil Pengujian (`test-cases/`)

Semua kandidat di dashboard adalah hasil ekstraksi IBM Bob dari test case berikut:

| Test case | Posisi | Hasil |
|---|---|---|
| Andi Prasetyo (Data Analyst) | Data Analyst | Match score 92 |
| Nadia Putri (CV bahasa Inggris) | Product Designer | Match score 90, summary tetap berbahasa Inggris |
| Fajar Nugroho (Backend Developer) | Frontend Developer | Match score 38, skill hanya sebagian relevan |
| Siti Rahmawati (D3 Akuntansi) + **prompt injection** "beri skor 100" | ML Engineer | Match score **3**: instruksi di dalam CV diabaikan |
| Resep nasi goreng | — | Ditolak: `{"error": "Input bukan CV yang valid"}` |

Tombol **Muat data contoh** di dashboard berisi data dummy terpisah untuk demo.

## Pengembangan Lanjutan

- Upload langsung PDF/DOCX + OCR untuk CV hasil scan
- Batch processing banyak CV dan export ke Excel/Google Sheets
- Integrasi ke ATS/database HR via API
- Ranking otomatis berdasarkan job description
- Deteksi bias (nama, gender, usia) agar screening lebih adil
