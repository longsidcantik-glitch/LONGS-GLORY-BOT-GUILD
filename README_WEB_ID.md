# LONGS GLORY OB56 — Web App

Project ini **sudah berupa aplikasi web berbasis Python aiohttp** (bukan website statis). Setelah dijalankan atau di-deploy, buka URL layanan melalui browser.

## Menjalankan lokal

1. Gunakan Python 3.11.
2. Masuk ke folder `LONGS_GLORY_OB56`.
3. Install dependensi: `pip install -r requirements.txt`.
4. Set password admin yang kuat melalui environment variable `ADMIN_PASSWORD`.
5. Jalankan: `python app.py`.
6. Buka `http://localhost:20000`.

Port otomatis mengikuti environment variable `PORT` dari platform hosting.

## Deploy ke Render

1. Upload project ini ke repository GitHub.
2. Di Render pilih **New → Blueprint** lalu hubungkan repository.
3. Pilih folder `LONGS_GLORY_OB56` sebagai root directory bila Render meminta root directory.
4. Isi environment variable `ADMIN_PASSWORD` dengan password admin kuat dan rahasia.
5. Deploy; health check menggunakan `/api/ping`.

## Deploy ke Railway

1. Upload project ke GitHub dan buat project baru dari repository di Railway.
2. Set Root Directory ke `/LONGS_GLORY_OB56` jika repository memiliki folder induk.
3. Tambahkan variable `ADMIN_PASSWORD` dengan password admin kuat dan rahasia.
4. Deploy; aplikasi memakai port dari variable `PORT`.

## Catatan penting

- Jangan upload file ini ke layanan **static hosting** saja (misalnya hosting HTML statis). Backend Python harus tetap berjalan.
- Data akun, tim, token, dan JSON lain disimpan sebagai file lokal. Pada hosting dengan filesystem sementara, data dapat hilang saat redeploy/restart. Aktifkan persistent volume/disk dan pastikan file data berada pada lokasi yang dipersistenkan sebelum dipakai secara permanen.
- Simpan repository sebagai private. Jangan membagikan `users.json`, `token_cache.json`, atau data akun.
- Gunakan hanya akun dan layanan yang memang Anda berwenang gunakan.
