# Celestial Being

**Celestial Being** adalah aplikasi web keamanan berbasis kontainer (**Docker**) yang berfungsi sebagai brankas digital terenkripsi (**AES-256-GCM**) untuk menyimpan *password* dan kunci rahasia perusahaan, sekaligus memeriksa celah keamanan pada konfigurasi aplikasi sebelum dirilis.

Proyek ini dirancang menggunakan metode **Spec-Driven Development** di **AWS Kiro IDE** dengan fokus pada kesederhanaan penggunaan, kecepatan eksekusi, dan perlindungan data menyeluruh.

### 🎯 Tujuan
Aplikasi web ini dibuat untuk mencegah kebocoran *password* dan data rahasia perusahaan, serta memastikan aplikasi sudah benar-benar aman dari celah peretasan sebelum mulai digunakan.

### 💡 Kegunaan
1. **Kebal Terhadap Pencurian Data:** Semua *password* dan kunci akses (*API Key*) dikunci menggunakan pengacakan khusus (**AES-256-GCM**). Jika penyimpanan data berhasil dibobol, penyerang hanya akan menemukan tulisan acak yang tidak dapat dibaca.
2. **Mendeteksi Keteledoran Sebelum Terlambat:** Bertindak sebagai pemeriksa kelayakan otomatis yang mendeteksi jika ada staf yang lupa menyembunyikan *password* di dalam kode atau salah mengatur keamanan kontainer sebelum aplikasi dipublikasikan.
3. **Kunci Sementara & Tombol Darurat:** Kunci akses dapat diatur agar otomatis hangus setelah batas waktu tertentu (misalnya 15 menit) dan dilengkapi tombol darurat (*Kill-Switch*) untuk memutus akses seketika jika terjadi aktivitas mencurigakan.

### ⚙️ Cara Kerja
1. **Periksa Keamanan dalam Sekali Klik:** Pengguna cukup menyalin isi konfigurasi aplikasi (`Dockerfile` atau `.env`) ke kotak yang tersedia lalu menekan tombol **Periksa**. Dalam hitungan detik, sistem langsung memberi status **Aman** atau **Ditolak** beserta letak kesalahannya—jauh lebih cepat dan akurat dibandingkan pengecekan manual.
2. **Simpan Kunci Seperti Mengisi Formulir:** Pengguna cukup mengetik nama kunci, *password*, dan batas waktu aktifnya, lalu menekan tombol **Simpan**. Sistem otomatis mengacak dan mengunci data tersebut di balik layar.
3. **Ambil Kunci Otomatis Tanpa File Terbuka:** Aplikasi lain dapat meminta kunci rahasia tersebut secara otomatis melalui jalur API khusus saat dibutuhkan, sehingga tidak ada lagi catatan *password* terbuka yang tersimpan di dalam server.

### 🏗️ Arsitektur Sistem
```text
[ Pengguna / Browser (Port 3000) ]
                │
                ▼
┌───────────────────────────────────────────┐
│   Frontend Web (React + Vite + TS)        │
└─────────┬───────────────────────┬─────────┘
          │                       │
          ▼                       ▼
┌───────────────────┐   ┌───────────────────┐
│   Vault API       │   │  Scanner Engine   │
│ (NodeJS + TS)     │   │ (Python FastAPI)  │
│  • Port 4000      │   │  • Port 8000      │
│  • AES-256-GCM    │   │  • Dockerfile     │
│  • TTL / Revoke   │   │  • Secret Regex   │
└─────────┬─────────┘   └───────────────────┘
          │
          ▼
┌───────────────────┐
│  In-Memory Storage│
│  (Encrypted Data) │
└───────────────────┘
```

---

## Getting Started

### Prasyarat
* **Docker** & **Docker Compose** sudah terinstal di sistem.
* **AWS Kiro IDE** (untuk membaca dan mengeksekusi spesifikasi di `.kiro/specs/`).

### Setup & Instalasi
1. Masuk ke direktori utama proyek **Lburst**:
   ```bash
   cd lburst
   ```
2. Siapkan variabel lingkungan untuk kunci enkripsi utama (*Master Key* 32 karakter) dan jalankan seluruh kontainer:
   ```bash
   docker-compose up --build -d
   ```
3. Akses layanan melalui browser:
   * **Dashboard Web:** `http://localhost:3000`
   * **Vault API Status:** `http://localhost:4000/api/health`
   * **Scanner Engine Docs:** `http://localhost:8000/docs`

---

## Dependencies

* **Frontend (`frontend/`):**
  * **ReactJS & TypeScript:** Antarmuka dashboard interaktif dan *type-safe*.
  * **Vite:** *Build tool* modern yang ringan dan cepat.
  * **Tailwind CSS:** Styling antarmuka pengguna yang bersih dan responsif.
  * **Axios:** HTTP client untuk komunikasi dengan API.
* **Vault API (`vault-api/`):**
  * **Node.js & TypeScript:** Runtime server utama untuk manajemen brankas dan siklus kunci.
  * **Express:** Framework REST API ringan.
  * **Node Crypto (`crypto`):** Modul bawaan untuk enkripsi **AES-256-GCM**.
  * **CORS:** Middleware untuk konfigurasi CORS yang aman.
* **Scanner Engine (`scanner-engine/`):**
  * **Python 3.12:** Mesin analisis konfigurasi dan teks keamanan.
  * **FastAPI & Uvicorn:** Framework REST API berkecepatan tinggi.
  * **Python `re` (Regex):** Pencocokan pola untuk mendeteksi kredensial bocor dan celah `Dockerfile`.
  * **Pydantic:** Data validation dan parsing.
* **Infrastruktur:**
  * **Docker & Docker Compose:** Orkestrasi kontainer terisolasi dengan eksekusi *non-root*.

---

## Development

Proyek ini dikembangkan menggunakan metodologi **Spec-Driven Development** di **AWS Kiro IDE**.

### Struktur Direktori
```text
lburst/
├── .kiro/
│   └── specs/               # Dokumen spesifikasi sistem (requirements.md, design.md, tasks.md)
├── frontend/                # Aplikasi Web React + Vite + TypeScript
├── vault-api/               # Layanan Brankas & Enkripsi NodeJS + TypeScript
├── scanner-engine/          # Layanan Pemindai Keamanan Python FastAPI
├── docker-compose.yml       # Orkestrasi kontainer dalam jaringan internal
└── README.md                # Dokumentasi utama proyek
```

### Ringkasan Endpoint API

| Metode | Endpoint | Layanan | Fungsi |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/secrets` | Vault API | Menyimpan kunci baru terenkripsi AES-256-GCM dengan batas waktu (TTL). |
| `GET` | `/api/secrets` | Vault API | Mengambil daftar metadata kunci (tanpa nilai plaintext). |
| `GET` | `/api/secrets/:name` | Vault API | Mengambil dan mendekripsi kunci secara *real-time* selama masa aktif berlaku. |
| `DELETE` | `/api/secrets/:name/revoke` | Vault API | Mematikan akses kunci seketika (*Kill-Switch*). |
| `DELETE` | `/api/secrets/:name` | Vault API | Menghapus kunci secara permanen dari storage. |
| `POST` | `/api/scan` | Scanner Engine | Memindai isi `Dockerfile` / `.env` dan mengembalikan status `PASS` atau `REJECTED`. |

### Tampilan Aplikasi (Screenshots)

**Dashboard Utama** (Brankas & Pemeriksa Keamanan)  
![Dashboard Utama](screenshots/01-dashboard.png)

**Hasil Pemindaian Celah Keamanan**  
![Scanner Result](screenshots/02-scanner-result.png)

**Bukti Enkripsi Data di Database SQLite**  
![Database Terenkripsi](screenshots/03-database-encrypted.png)

**Status Layanan Kontainer di Docker**  
![Docker Status](screenshots/04-docker-status.png)

---

## License

**Proprietary & All Rights Reserved © 2026 Lburst.**

*Kode sumber lengkap proyek ini disimpan dalam repositori tertutup (**Private**) untuk melindungi kekayaan intelektual. Demonstrasi langsung aplikasi, pengujian enkripsi database, serta arsitektur spesifikasi di AWS Kiro IDE tersedia pada sesi wawancara teknis.*
