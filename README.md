# CineDrive v11 Render Edition

Versi CineDrive yang telah disiapkan untuk deployment menggunakan **Render Web Service** dengan Docker, health check, port otomatis, dan penyimpanan persisten di `/var/data`.

## File utama

- `app.py` — aplikasi CineDrive.
- `Dockerfile` — image Docker untuk Render.
- `render.yaml` — Blueprint Render.
- `.env.example` — daftar environment variable.
- `requirements.txt` — dependensi Python.
- `supabase_setup.sql` — tabel Supabase untuk sinkronisasi/cluster.

## Deploy dengan Blueprint

1. Upload seluruh isi folder ini ke repository GitHub.
2. Di Render pilih **New + → Blueprint**.
3. Hubungkan repository tersebut.
4. Render membaca `render.yaml` dan membuat Web Service serta Persistent Disk.
5. Isi secret yang diminta: `BOT_TOKEN`, `CHANNEL_ID`, `TMDB_API_KEY`, dan `TELEGRAM_API_BASE`.
6. Untuk mode cluster, isi `SUPABASE_URL` dan `SUPABASE_SERVICE_ROLE_KEY`, lalu jalankan `supabase_setup.sql` di Supabase SQL Editor.
7. Klik **Apply** dan tunggu status deployment menjadi **Live**.

## Environment variable wajib

```env
BOT_TOKEN=token_bot_telegram
CHANNEL_ID=-100xxxxxxxxxx
SECRET_KEY=kunci-panel-yang-panjang
TMDB_API_KEY=tmdb_api_key
TELEGRAM_API_BASE=https://alamat-local-bot-api-anda
```

Untuk penyimpanan persisten:

```env
DATA_DIR=/var/data
TOPIC_STORE_PATH=/var/data/telegram-topics.json
SERIES_STORE_PATH=/var/data/telegram-series.json
SCAN_STORE_PATH=/var/data/telegram-scan-results.json
BACKUP_DIR=/var/data/backups
```

## Catatan Render

- Blueprint memakai plan `starter` karena Persistent Disk tidak tersedia pada layanan gratis.
- Mount path disk harus `/var/data`.
- Jangan menyimpan token asli di `.env.example` atau repository publik.
- Endpoint health check: `/health`.
- Gunicorn menggunakan satu worker agar antrean lokal dan proses background tidak berjalan ganda.
- Encoding video membutuhkan RAM, CPU, disk, dan waktu proses yang cukup. Paket kecil dapat berhenti jika kehabisan memori.

## Deploy tanpa Blueprint

Buat **Web Service**, pilih runtime Docker, lalu atur:

- Health Check Path: `/health`
- Disk Mount Path: `/var/data`
- Disk Size: minimal 10 GB
- Environment variables: salin dari `.env.example`

Docker menjalankan aplikasi dengan:

```bash
gunicorn --bind 0.0.0.0:$PORT --workers 1 --threads 4 --timeout 7200 app:app
```
