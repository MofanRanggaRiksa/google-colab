# 💼 Job Recommendation System — Rekomendasi Pekerjaan dengan GloVe & Cosine Similarity

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MofanRanggaRiksa/google-colab/blob/main/job-recommendation/PROYEK_JOB_LINKEDIN.ipynb)
![Python](https://img.shields.io/badge/Python-3-blue)
![Flask](https://img.shields.io/badge/Flask-web%20app-black)
![GloVe](https://img.shields.io/badge/GloVe-100%20dimensi-purple)
![Dataset](https://img.shields.io/badge/dataset-50%20lowongan-green)

Aplikasi web rekomendasi pekerjaan yang berjalan dari satu notebook Google Colab. Profil pengguna — skill, pengalaman, minat, pendidikan, dan deskripsi diri — diubah menjadi vektor kata dengan **GloVe**, lalu dibandingkan dengan **50 lowongan pekerjaan** (data lowongan LinkedIn) memakai **Cosine Similarity**. Hasilnya berupa daftar rekomendasi terurut berdasarkan skor kemiripan, lengkap dengan riwayat rekomendasi dan dashboard admin untuk mengelola data lowongan.

> Skor similarity adalah ukuran **kemiripan teks** antara profil dan lowongan, bukan peluang diterima bekerja.

---

## ✨ Fitur

### Untuk pengguna

- 👤 **Akun & profil** — daftar, login, dan isi profil: pendidikan, jurusan, skill, pengalaman, minat, skill tambahan, lokasi, dan deskripsi.
- 🎯 **Rekomendasi pekerjaan** — lowongan diurutkan dari skor kemiripan tertinggi; rekomendasi ditolak secara jujur kalau tidak ada lowongan yang cukup mirip (skor terbaik di bawah ambang).
- 📋 **Daftar & detail pekerjaan** — jelajahi semua lowongan, lihat skill, perusahaan, lokasi, sistem & tipe pekerjaan, dan link lowongan aslinya.
- 🧾 **Riwayat rekomendasi** — hasil rekomendasi tersimpan per pengguna dan bisa dibuka lagi.

### Untuk admin

- 🛠️ **CRUD lowongan** — tambah, ubah, dan hapus data pekerjaan dari dashboard admin (login admin juga bisa dibuka dengan shortcut `Alt+Shift+K`).
- 🔐 Password admin dibuat saat pertama kali notebook dijalankan (prompt tersembunyi atau environment variable `ADMIN_PASSWORD`) dan disimpan sebagai hash.

### Di balik layar

- 🧹 **Pembersihan teks dua bahasa** — kamus terjemahan Indonesia→Inggris, stopword Indonesia + Inggris, dan normalisasi istilah (`node.js` → `nodejs`, `c++` → `cplusplus`, dll.) supaya cocok dengan kosakata GloVe.
- 🧠 **Embedding GloVe** `glove-wiki-gigaword-100` (400 ribu kata, 100 dimensi), diunduh sekali lalu disimpan di Drive.
- 🗄️ **SQLite** untuk data lowongan, pengguna, riwayat, dan admin; data pengguna juga disinkronkan ke file Excel.
- 🧪 **Pengujian bawaan** — 12 skenario pengujian algoritma dan pengujian website dengan test client Flask, hasilnya disimpan ke `hasil_pengujian.csv`.

## 🧮 Cara Skor Dihitung

Profil pengguna dan tiap lowongan diubah menjadi vektor rata-rata kata GloVe, lalu skor akhir menggabungkan empat komponen:

| Komponen | Bobot | Yang dibandingkan |
| :--- | ---: | :--- |
| Skill | 0,30 | Profil vs skill lowongan |
| Judul pekerjaan | 0,20 | Profil vs nama pekerjaan |
| Deskripsi | 0,10 | Profil vs deskripsi lowongan |
| Kecocokan kata | 0,40 | Kata profil yang persis muncul di lowongan |

Skor kemudian disesuaikan dengan cakupan kata profil yang dikenal model, dan lokasi yang cocok memberi bonus kecil (+0,03). Rekomendasi hanya diberikan kalau skor terbaik mencapai **0,55** (atau ada skill yang persis sama dengan skor minimal 0,50).

```mermaid
flowchart LR
    P["Profil pengguna<br/>skill • pengalaman • minat"] --> C["Cleaning + kamus<br/>ID → EN"]
    J["50 lowongan<br/>dataset pekerjaan"] --> C
    C --> G["Vektor GloVe<br/>100 dimensi"]
    G --> S["Cosine Similarity<br/>berbobot"]
    S --> R["Rekomendasi terurut<br/>+ skor kemiripan"]
```

## 📁 Isi Folder Ini

| File | Keterangan |
| :--- | :--- |
| `PROYEK_JOB_LINKEDIN.ipynb` | Notebook utama: seluruh aplikasi (Cell 1–25) dalam satu cell Python. |
| `data/dataset_pekerjaan_lengkap.csv` | 50 lowongan pekerjaan (kategori IT, Data, dan DevOps) beserta link lowongan LinkedIn-nya. |
| `data/dataset_pengguna.csv` | 29 data profil pengguna contoh; kolom nama dianonimkan menjadi `Pengguna 01`, `Pengguna 02`, dst. |
| `README.md` | Dokumentasi ini. |

> **Catatan format data:** notebook membaca dataset pekerjaan sebagai **Excel** dari Google Drive (`JobRecommendationSystem/data/dataset_pekerjaan_lengkap.xlsx`). CSV di repo ini adalah salinan teksnya agar mudah dilihat dan diunduh — untuk menjalankan notebook, simpan kembali sebagai `.xlsx` di folder Drive tersebut (nama kolomnya sudah sesuai yang diharapkan notebook). File Excel aslinya tidak ikut di repo karena format biner.

## 🚀 Cara Menjalankan di Google Colab

1. Klik badge **Open in Colab** di atas.
2. Siapkan file Excel dataset pekerjaan di Google Drive:

   ```text
   MyDrive/JobRecommendationSystem/data/dataset_pekerjaan_lengkap.xlsx
   ```

   Folder `JobRecommendationSystem` (beserta subfolder `data`, `model`, `database`) dibuat otomatis oleh notebook; file Excel-nya yang perlu kamu taruh sendiri.
3. Jalankan cell-nya (**Runtime → Run all**). Notebook akan:
   - menginstal `gensim`, `flask`, `pandas`, `scikit-learn`, dan `openpyxl`,
   - menghubungkan Google Drive — setujui aksesnya,
   - mengunduh model GloVe pada jalan pertama (beberapa menit), lalu menyimpannya di Drive agar jalan berikutnya cepat,
   - membaca dataset, membuat database SQLite, dan mengisi lowongan,
   - meminta **password admin** (minimal 8 karakter) saat akun admin pertama kali dibuat,
   - menjalankan pengujian algoritma & website.
4. Di akhir, link website muncul di output:

   ```text
   Buka website di: https://<...>.colab.dev
   ```

5. Buka link itu, daftar akun, lengkapi profil, lalu proses rekomendasi. Login admin ada di `/admin/login` dengan username `admin`.

> ⏳ Link Colab hanya hidup selama runtime berjalan. Kalau runtime berhenti, jalankan ulang cell-nya untuk mendapat link baru. Database dan model tetap aman di Drive.

## 🧭 Rute Utama

| Rute | Fungsi |
| :--- | :--- |
| `/` | Beranda |
| `/register`, `/login`, `/logout` | Akun pengguna |
| `/profil` | Profil pengguna |
| `/dashboard` | Dashboard pengguna |
| `/pekerjaan`, `/pekerjaan/<id>` | Daftar & detail lowongan |
| `/rekomendasi` | Proses & hasil rekomendasi |
| `/riwayat`, `/riwayat/<id>` | Riwayat rekomendasi |
| `/admin/login` | Login admin |
| `/admin` | Dashboard admin |
| `/admin/pekerjaan/tambah` | Tambah lowongan |
| `/admin/pekerjaan/<id>/ubah`, `/admin/pekerjaan/<id>/hapus` | Ubah & hapus lowongan |

## 🔐 Catatan Keamanan

- Password pengguna dan admin disimpan sebagai **hash** (Werkzeug), form dilindungi token CSRF, dan secret key Flask dibuat acak lalu disimpan di folder database Drive.
- Data pengguna di repo ini sudah dianonimkan namanya. Jangan commit database `job_recommendation.db`, file `secret_key.txt`, atau data pribadi asli ke repo.
- Link Colab bersifat publik selama runtime hidup — gunakan password admin yang kuat dan hentikan runtime setelah selesai demo.

## 📄 Lisensi

Belum ditentukan — sesuaikan dengan kebutuhan proyek/tugas kamu. Data lowongan berasal dari LinkedIn; gunakan untuk keperluan belajar/demo dan hormati ketentuan platform sumbernya.
