# Praktikum Uji Kompetensi Matakuliah DevOps: CI/CD Workflow (Branch -> PR -> Merge -> Auto-Deploy)

Selamat datang di **Praktikum Uji Kompetensi Matakuliah DevOps**! Di praktikum ini, adik-adik mahasiswa boleh menggunakan bantuan AI untuk menulis kode aplikasi dan unit test, **tetapi adik-adik mahasiswa wajib menerapkan alur kerja Git & CI/CD yang benar**.

## Pilihan Tech Stack
Adik-adik mahasiswa bebas memilih salah satu stack berbasis web berikut (tanpa database):
- **Python** (Flask / FastAPI + `pytest`)
- **Laravel** (PHP + `php artisan test`)
- **React** atau **Vue** (Vite + `vitest` / `jest` + Nginx)

> Starter `Dockerfile` dan `docker-compose.yml` tersedia di folder `examples/` untuk masing-masing stack. Pindahkan/salin file proyek ke **root repository** agar terdeteksi otomatis oleh `.github/workflows/ci-cd.yml`.

---

## Langkah Setup Awal (Wajib Sebelum Fitur 1)
1. Klik **`Use this template` → `Create a new repository`** di akun GitHub adik-adik mahasiswa (set **Public**).
2. Hubungkan **VM Debian** masing-masing ke repository ini menggunakan **Self-Hosted Runner**:
   - Buka **Settings → Actions → Runners → New self-hosted runner** (Linux).
   - SSH ke VM Debian masing-masing, masuk ke folder `/opt/actions-runner` (atau `~/actions-runner`), lalu jalankan perintah `./config.sh --url ... --token ...` yang muncul di GitHub.
   - Jalankan sebagai background service:
     ```bash
     sudo ./svc.sh install
     sudo ./svc.sh start
     ```
   - Pastikan status runner di GitHub berubah menjadi **Idle** (hijau).
3. Aktifkan **Branch Protection** pada branch `main`:
   - Buka **Settings → Branches → Add classic branch protection rule**.
   - Branch name pattern: `main`.
   - Centang **Require a pull request before merging**.
   - *(Setelah PR #1 berjalan)* Centang **Require status checks to pass before merging** dan pilih `test`.

---

## Aturan Pengerjaan 5 Fitur
1. **Dilarang `push` langsung ke `main`.**
2. Setiap fitur wajib dikerjakan pada **branch terpisah** (contoh: `feat/fitur-1`, `feat/fitur-2`, dst.).
3. Setiap fitur wajib memiliki **minimal 1 unit test** yang diuji otomatis oleh CI.
4. Alur per fitur:
   ```text
   git checkout -b feat/fitur-X
     -> buat fitur + unit test
     -> git commit & git push
     -> buat Pull Request ke main
     -> pastikan CI (test) HIJAU / tidak ada error
     -> Merge Pull Request ke main
     -> cek tab Actions (deploy) & akses http://<IP-VM>:8080
   ```
5. Aplikasi harus berjalan di port **8080** pada VM Debian masing-masing.
