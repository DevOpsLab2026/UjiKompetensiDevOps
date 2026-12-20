# Starter Laravel (Tanpa Database Eksternal)

1. Buat proyek Laravel di **root repository**:
   ```bash
   composer create-project laravel/laravel temp-app
   mv temp-app/* temp-app/.* . 2>/dev/null || true
   rmdir temp-app
   ```
2. Salin `Dockerfile` dan `docker-compose.yml` dari folder ini ke **root repository**.
3. Pastikan test berjalan lokal dengan `php artisan test`.
4. Di file `.env` / `phpunit.xml`, tidak perlu koneksi MySQL karena aplikasi hanya melakukan perhitungan matematika.
