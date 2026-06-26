<div align="center">

# 🌐 Google Search CLI (Gsearch)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Repo Size](https://img.shields.io/github/repo-size/useripx/06-Gsearch?style=for-the-badge&color=blue)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge)
![PyInstaller](https://img.shields.io/badge/Build-PyInstaller-orange?style=for-the-badge&logo=pyinstaller&logoColor=white)
![Semester](https://img.shields.io/badge/Semester-1-blueviolet?style=for-the-badge)

**Aplikasi Command Line Interface (CLI) untuk melakukan pencarian Google secara otomatis.**

*Dibuat oleh Yogi Ario — Proyek Semester 1*

---

</div>

## 📖 Deskripsi

**Gsearch (Google Search CLI)** adalah aplikasi pencarian Google sederhana berbasis terminal yang menggunakan library Python `googlesearch-python`. Program akan melakukan pencarian dari kata kunci yang diberikan pengguna dan menampilkan daftar tautan URL (hingga 25 hasil) secara berurutan.

## ✨ Fitur

- 🔍 **Pencarian Cepat** — Masukkan kata kunci, langsung dapatkan tautan URL hasil pencarian Google.
- 🔗 **Hasil URL Berurut** — Menampilkan daftar 25 URL teratas hasil pencarian.
- 🛡️ **Auto Admin Privilege (UAC)** — Program akan meminta akses "Run as Administrator" secara otomatis untuk menghindari error akses saat eksekusi.
- ♻️ **Loop Pencarian** — Lakukan banyak pencarian tanpa perlu me-restart aplikasi.
- 💻 **Tersedia Executable** — File `.exe` mandiri untuk kemudahan eksekusi tanpa instalasi Python.

## 📁 Struktur Proyek

```
06 Gsearch/
├── gs.py                  # Source code utama aplikasi
├── gs.spec                # File konfigurasi build PyInstaller
├── img.ico                # Icon aplikasi
├── build/                 # File temporary dan cache dari proses build
└── dist/                  
    └── gs.exe             # Aplikasi standalone hasil build (Executable)
```

## 🚀 Cara Menjalankan

### Prasyarat

Jika Anda ingin menjalankan langsung dari source code Python, pastikan library `googlesearch-python` terinstall:

```bash
pip install googlesearch-python
```

### Opsi 1: Jalankan file Python

```bash
python gs.py
```
*Catatan: Akan muncul jendela User Account Control (UAC) untuk meminta izin Administrator.*

### Opsi 2: Jalankan Executable (Tanpa Python)

Klik dua kali pada file `dist/gs.exe`.

### Opsi 3: Build Ulang Executable

Anda bisa mem-build ulang executable menggunakan PyInstaller:

```bash
pip install pyinstaller googlesearch-python
pyinstaller gs.spec
```

## 📸 Contoh Penggunaan

```
Projek Google Search v1.0
by Yogi Ario

Pencarian ini hanya menghasilkan link yang mengharuskan anda untuk memilih
Masukkan kata kunci pencarian: Belajar Python
Hasil pencarian untuk 'Belajar Python':
1. https://www.python.org/
2. https://www.w3schools.com/python/
3. https://www.petanikode.com/python-pemula/
...
25. (tautan lainnya)

Tekan 1 untuk melakukan pencarian ulang atau tekan enter untuk keluar: 
```

## 🛠️ Teknologi

| Komponen      | Detail                                 |
|---------------|----------------------------------------|
| Bahasa        | Python 3.x                             |
| Library Utama | `googlesearch-python`                  |
| Keamanan      | `ctypes` (UAC Elevation Request)       |
| Build Tool    | PyInstaller                            |
| Platform      | Windows                                |

## 👤 Author & Kontak

**Yogi Ario Pratama**

Jika Anda memiliki pertanyaan seputar kode ini atau ingin berdiskusi, silakan hubungi saya melalui WhatsApp:
📱 **[Chat via WhatsApp (wa.me/6281358113087)](https://wa.me/6281358113087)**

---

### 💖 Donasi
Dukungan Anda sangat berarti agar saya dapat terus semangat belajar dan mengembangkan proyek-proyek open-source lainnya. Jika berkenan memberikan donasi/apresiasi, Anda dapat menyalurkannya melalui:

💳 **Bank Seabank**
- No Rekening: **901497113744**
- Atas Nama: **Yogi Ario Pratama**

<div align="center">
  <br>
  <em>Terima kasih atas kunjungannya. Proyek Mata Kuliah — Semester 1 — Teknik Informatika UNP</em>
</div>
