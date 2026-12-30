# 📓 Google Colab Projects

Kumpulan proyek aplikasi web yang berjalan dari notebook **Google Colab** — tinggal buka, jalankan cell-nya, dan website-nya langsung bisa diakses lewat link yang muncul di output.

| Proyek | Metode | Notebook | Dokumentasi |
| :--- | :--- | :--- | :--- |
| 💼 **Job Recommendation System** | GloVe + Cosine Similarity | [`PROYEK_JOB_LINKEDIN.ipynb`](job-recommendation/PROYEK_JOB_LINKEDIN.ipynb) | [README proyek](job-recommendation/README.md) |
| 🧴 **Sistem Pakar Face Wash** | Forward Chaining + Certainty Factor | [`UAS_FW.ipynb`](UAS_FW.ipynb) | Di halaman ini, di bawah |

## 💼 Job Recommendation System

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MofanRanggaRiksa/google-colab/blob/main/job-recommendation/PROYEK_JOB_LINKEDIN.ipynb)

Rekomendasi pekerjaan berdasarkan kemiripan profil pengguna dengan **50 lowongan** (data LinkedIn): teks profil dan lowongan diubah menjadi vektor **GloVe** 100 dimensi, lalu diurutkan dengan **Cosine Similarity berbobot** (skill 0,30 · judul 0,20 · deskripsi 0,10 · kecocokan kata 0,40). Dilengkapi akun pengguna, profil, riwayat rekomendasi, dashboard admin CRUD lowongan, database SQLite, dan pengujian bawaan.

Dataset-nya ada di folder [`job-recommendation/data/`](job-recommendation/data/) sebagai CSV — 50 lowongan dan 29 profil pengguna contoh (nama dianonimkan). Cara menjalankan, rute, dan catatan keamanannya lengkap di **[README Job Recommendation System](job-recommendation/README.md)**.

---

# 🧴 Sistem Pakar Face Wash — Forward Chaining & Certainty Factor

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MofanRanggaRiksa/google-colab/blob/main/UAS_FW.ipynb)
![Python](https://img.shields.io/badge/Python-3-blue)
![Flask](https://img.shields.io/badge/Flask-web%20app-black)
![Google Colab](https://img.shields.io/badge/Google%20Colab-notebook-orange)

Aplikasi web **sistem pakar rekomendasi face wash** yang berjalan dari satu notebook Google Colab. Pengguna menjawab konsultasi seputar kondisi kulit, lalu sistem mengidentifikasi **jenis kulit** dan **masalah kulit**, kemudian merekomendasikan **3 produk face wash teratas** lengkap dengan jejak penalarannya.

Penalaran memakai dua metode yang saling melengkapi:

- **Forward Chaining** — fakta dari jawaban pengguna dicocokkan berulang ke aturan `IF → THEN` sampai tidak ada aturan baru yang bisa dijalankan, termasuk untuk memilih produk yang cocok.
- **Certainty Factor (CF)** — tingkat keyakinan tiap jenis kulit dihitung dari `CF user × CF pakar`, lalu bukti-buktinya digabung dengan rumus `CFcombine = CF lama + CF baru × (1 − CF lama)`.

Seluruh basis pengetahuan (aturan, gejala, produk, dan referensi jurnal) dibaca dari file Excel di Google Drive, jadi datanya bisa diperbarui tanpa mengubah kode.

---

## ✨ Fitur

### Untuk pengguna

- 📝 **Konsultasi kulit** — pertanyaan gejala, faktor risiko, kriteria, efek yang diinginkan, dan sensitivitas kulit.
- 🔍 **Hasil identifikasi** — jenis kulit, masalah kulit, persentase Certainty Factor, dan **jejak penalaran** (aturan mana saja yang aktif).
- 🛍️ **Rekomendasi 3 produk teratas** — dipilih dengan Forward Chaining berdasarkan jenis kulit, kebutuhan, dan masalah kulit, plus halaman detail produk.
- 👤 **Akun pengguna** — daftar, login, profil, dan riwayat konsultasi tersimpan.

### Untuk admin

- 🗂️ **CRUD data basis pengetahuan** — kelola sheet Excel (produk, aturan, gejala, dll.) langsung dari dashboard, dengan cadangan Excel otomatis sebelum perubahan disimpan.
- ✅ **Verifikasi produk** dan pengelolaan aturan.
- 🧾 **Riwayat konsultasi** dan pengelolaan akun pengguna.
- 🔄 **Muat ulang data** dari Excel tanpa menjalankan ulang notebook.

## 🏗️ Cara Kerja

```mermaid
flowchart LR
    U["Pengguna"] -->|"jawab konsultasi"| F["Flask App<br/>(di Google Colab)"]
    X["DATA FULL.xlsx<br/>di Google Drive"] -->|"basis pengetahuan"| F
    F --> FC["Forward Chaining<br/>+ Certainty Factor"]
    FC --> R["Hasil + 3 rekomendasi<br/>+ jejak penalaran"]
    F <--> DB[("SQLite<br/>sistem_pakar.db")]
    F -->|"Cloudflare Tunnel"| W["URL publik sementara"]
```

## 📁 Isi Repo

| File | Keterangan |
| :--- | :--- |
| `UAS_FW.ipynb` | Notebook utama: seluruh aplikasi (Bagian 1–15) dalam satu cell Python. |
| `README.md` | Dokumentasi ini. |

> **Catatan:** file data `DATA FULL.xlsx` **tidak** termasuk di repo ini — notebook membacanya dari Google Drive kamu (lihat prasyarat di bawah). Database SQLite dan file secret juga dibuat di folder data Drive saat aplikasi berjalan.

## 🧰 Prasyarat

1. Akun Google untuk **Google Colab** dan **Google Drive**.
2. File **`DATA FULL.xlsx`** di Drive, secara default di folder:

   ```text
   MyDrive/FacialWashForwardChaining/DATA FULL.xlsx
   ```

   Kalau lokasinya beda, notebook akan mencarinya otomatis di seluruh Drive (asal hanya ada satu file dengan nama itu), atau ubah `PATH_EXCEL` di **Bagian 3**.

3. Sheet wajib di Excel antara lain: `Jenis Kulit`, `Faktor Resiko`, `Gejala Kulit`, `Relasi Gejala Kulit`, `Masalah Kulit`, `Gejala Identifikasi`, `Kriteria Jurnal 4`, `Solusi Perawatan Jurnal 4`, `Rule Jurnal 4`, `Basis Aturan Face Wash`, `Efek yang Diinginkan`, `Masalah Jurnal 1`, dan `Data Produk Face Wash`. Sheet `Rule Jurnal 3` dan `Bobot CF` bersifat opsional — tanpa keduanya, perhitungan CF dimatikan.

## 🚀 Cara Menjalankan di Google Colab

1. Klik badge **Open in Colab** di atas, atau buka `UAS_FW.ipynb` dari repo ini di Colab.
2. Pastikan `DATA FULL.xlsx` sudah ada di Google Drive sesuai prasyarat.
3. Jalankan cell-nya (**Runtime → Run all**). Notebook akan:
   - menginstal `flask`, `pandas`, dan `openpyxl` (Bagian 1),
   - menghubungkan Google Drive (Bagian 2) — setujui aksesnya,
   - membaca dan memvalidasi semua sheet Excel (Bagian 3–5),
   - menyiapkan database SQLite dan aplikasi Flask (Bagian 6–14J).
4. Di **Bagian 14E** kamu akan diminta membuat **password admin** (minimal 8 karakter) lewat prompt tersembunyi. Kalau dikosongkan/terlalu lemah, sistem membuat password acak dan menampilkannya di output — **catat password itu**.
5. Di **Bagian 15**, server Flask berjalan di `127.0.0.1:5000` dan dibuatkan **Cloudflare Tunnel**. URL publiknya muncul di output terakhir:

   ```text
   Website: https://<acak>.trycloudflare.com
   ```

6. Buka URL tersebut untuk memakai aplikasi. Login admin ada di `/admin/login` dengan username `admin` dan password yang kamu buat di langkah 4.

> ⏳ URL tunnel hanya hidup selama runtime Colab berjalan. Kalau runtime berhenti/terputus, jalankan ulang cell-nya untuk mendapat URL baru.

## 🧭 Rute Utama

| Rute | Fungsi |
| :--- | :--- |
| `/` | Beranda |
| `/tentang` | Tentang sistem |
| `/daftar`, `/login`, `/logout` | Akun pengguna |
| `/profil` | Profil pengguna |
| `/konsultasi` | Form konsultasi kulit |
| `/hasil/<token>` | Hasil identifikasi + jejak penalaran |
| `/rekomendasi/<token>` | Rekomendasi produk |
| `/produk/<id>` | Detail produk |
| `/admin/login` | Login admin |
| `/admin` | Dashboard admin |
| `/admin/data/<menu>` | Kelola data basis pengetahuan |
| `/admin/verifikasi` | Verifikasi produk |
| `/admin/riwayat`, `/admin/akun` | Riwayat konsultasi & akun pengguna |

## 🔐 Catatan Keamanan

- Password pengguna dan admin disimpan sebagai **hash** (Werkzeug), bukan teks biasa, dan form dilindungi token CSRF.
- Secret key Flask dibuat acak dan disimpan di folder data Drive (`.flask_secret_key`) — jangan bagikan file itu.
- URL Cloudflare Tunnel bersifat **publik** selama runtime hidup: siapa pun yang punya link bisa membuka aplikasi. Gunakan password admin yang kuat dan hentikan runtime setelah selesai demo.
- Jangan commit file Excel data, database `sistem_pakar.db`, atau kredensial apa pun ke repo ini.

## 📚 Referensi

Basis pengetahuan disusun dari beberapa jurnal sistem pakar (Forward Chaining dan Certainty Factor untuk penentuan jenis kulit dan rekomendasi face wash); daftar referensinya ada di sheet `referensi jurnal` pada file Excel data.

## 📄 Lisensi

Belum ditentukan — sesuaikan dengan kebutuhan proyek/tugas kamu.
