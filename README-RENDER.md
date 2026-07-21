# CineDrive v16.3 Render Edition

## Deploy otomatis dengan Blueprint

1. Ekstrak ZIP ini lalu upload seluruh isinya ke repository GitHub. Pastikan `app.py`, `Dockerfile`, dan `render.yaml` berada di root repository.
2. Di Render pilih **New → Blueprint**.
3. Hubungkan repository tersebut dan klik **Apply**.
4. Isi secret yang diminta: `BOT_TOKEN`, `CHANNEL_ID`, `TMDB_API_KEY`, `SUPABASE_URL`, dan `SUPABASE_SERVICE_ROLE_KEY`.
5. Tunggu build selesai, lalu buka URL service.

Blueprint menggunakan plan Starter dan Persistent Disk 10 GB di `/var/data`. Persistent Disk tidak tersedia pada Web Service Free.

## Deploy manual sebagai Web Service

- Language/runtime: Docker
- Region: Singapore
- Root Directory: kosong
- Health Check Path: `/health`
- Environment variables: salin dari `.env.example`
- Persistent Disk mount path: `/var/data`

Render membuat variabel `PORT` secara otomatis, jadi tidak perlu ditambahkan.

## Variabel minimal

`BOT_TOKEN`, `CHANNEL_ID`, `SECRET_KEY`, `TMDB_API_KEY`, `SUPABASE_URL`, dan `SUPABASE_SERVICE_ROLE_KEY`.

## Catatan resource

Encoding FFmpeg membutuhkan CPU, RAM, dan ruang disk yang cukup. Instance Free 512 MB tidak disarankan untuk encoding video panjang. Gunakan satu Gunicorn worker agar antrean dan scheduler tidak berjalan ganda dalam satu service.
