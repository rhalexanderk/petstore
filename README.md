# 🧪 API Testing - Petstore Project

## 📋 Deskripsi
Proyek ini berisi serangkaian **pengujian API** untuk layanan **Swagger Petstore** menggunakan **Postman Collection** dan dijalankan secara otomatis menggunakan **Newman CLI**.  
Tujuan pengujian ini adalah untuk memastikan endpoint `Pet`, `Store`, dan `User` berfungsi sesuai dengan spesifikasi yang diharapkan.

---

## ⚙️ Requirements

| Komponen | Versi Minimum | Keterangan |
|-----------|----------------|-------------|
| Node.js | v18.x atau lebih baru | Diperlukan untuk menjalankan Newman |
| Newman | v5.x atau lebih baru | CLI runner untuk Postman Collection |
| Newman Reporter HTML | v1.x | Plugin untuk menghasilkan laporan HTML |
| Postman | (Opsional) v10.x | Digunakan untuk membuat dan mengelola Collection |
| Sistem Operasi | Windows / macOS / Linux | Sesuai kebutuhan pengguna |

---

## 📦 Instalasi

1. **Pastikan Node.js sudah terpasang:**
   ```bash
   node -v
   npm -v
   ```

2. **Instal Newman dan reporter HTML secara global:**
   ```bash
   npm install -g newman newman-reporter-html
   ```

3. (Opsional) Jika ingin menjalankan secara lokal dalam project folder:
   ```bash
   npm install newman newman-reporter-html --save-dev
   ```

---

## ▶️ Cara Menjalankan Test

1. Simpan file berikut di direktori yang sama:
   - `petstore_collection.json`
   - `petstore_environment.json`

2. Jalankan perintah berikut untuk mengeksekusi test dengan jeda 2 detik antar request:
   ```bash
   npx newman run petstore_collection.json \
     -e petstore_environment.json \
     -r cli,html \
     --reporter-html-export petstore_report.html \
     --delay-request 2000
   ```

3. Setelah eksekusi selesai, buka hasil laporan di browser:
   ```
   petstore_report.html
   ```

---

## 🧾 Struktur Folder

```
D:\API Testing\Petstore\
│
├── petstore_collection.json
├── petstore_environment.json
├── petstore_report.html
└── README.md
```

---
