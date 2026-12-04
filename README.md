# TokoNusa - Prototipe Container dan Docker

Prototipe marketplace UMKM Sulawesi untuk tugas Cloud Computing. Terdiri dari frontend Node.js/Express, backend API Node.js/Express, dan PostgreSQL.

## Persiapan
- Docker Desktop sudah terinstal dan statusnya Running.
- Git (opsional, untuk repositori).

## Menjalankan dari awal
1. Salin `.env.example` menjadi `.env`.
2. Ubah `POSTGRES_PASSWORD` pada `.env` dengan password lokal yang kuat.
3. Buka terminal pada folder project.
4. Jalankan:
   ```bash
   docker compose up --build -d
   ```
5. Buka http://localhost:3000
6. Periksa container:
   ```bash
   docker compose ps
   ```
7. Lihat log:
   ```bash
   docker compose logs -f
   ```

## Menghentikan aplikasi
```bash
docker compose down
```
Data database tetap tersimpan di named volume `postgres_data`.

Untuk menghapus container sekaligus seluruh data database (hati-hati):
```bash
docker compose down -v
```

## Endpoint
- `http://localhost:3000` - tampilan marketplace
- `http://localhost:3000/api/products` - daftar produk dari backend dan PostgreSQL
- `http://localhost:3000/health` - status frontend

## Catatan keamanan
- File `.env` tidak boleh diunggah ke GitHub.
- Gunakan `.env.example` tanpa password asli untuk contoh konfigurasi.
- Dockerfile menggunakan image Node versi yang dipatok, multi-stage build, dan user non-root.
- Untuk produksi, gunakan secret manager, TLS, pembatasan jaringan, backup database, dan pemindaian image.

## Pengujian awal
```bash
docker compose ps
docker compose images
docker compose logs backend
```

Catat hasil ukuran image, waktu build, dan hasil pemindaian Trivy untuk laporan. Jangan mengarang hasil pengukuran; jalankan dan dokumentasikan hasil aktual di laptop.
