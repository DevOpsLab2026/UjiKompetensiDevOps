# Praktikum Uji Kompetensi Matakuliah DevOps: CI/CD Laravel (Branch -> PR -> Merge -> Auto-Deploy)

Selamat datang di **Praktikum Uji Kompetensi Matakuliah DevOps**! Di praktikum ini, adik-adik mahasiswa boleh menggunakan bantuan AI untuk menulis kode fitur dan unit test pada aplikasi **Laravel** ini, **tetapi wajib menerapkan alur kerja Git & CI/CD yang benar**.

> Repository ini sudah disiapkan khusus untuk masing-masing mahasiswa (bersifat **Private**) dan sudah berisi proyek **Laravel** siap pakai lengkap dengan `Dockerfile`, `docker-compose.yml`, dan `.github/workflows/ci-cd.yml` (port `8080`, tanpa database).

---

## Langkah Setup Awal (Wajib Sebelum Fitur 1)
1. **Accept Collaborator Invitation & Siapkan PAT:**
   - Terima undangan *collaborator* repository yang dikirim ke akun GitHub / email adik-adik mahasiswa.
   - Pastikan sudah membuat **Personal Access Token (PAT)** di GitHub (**Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**, centang scope **`repo`** dan **`workflow`**) sebagai pengganti password saat `git push`.
2. **Hubungkan VM Debian ke Repository ini (Self-Hosted Runner):**
   - Buka **Settings → Actions → Runners → New self-hosted runner** (Linux) pada repository ini.
   - SSH ke VM Debian masing-masing (`ssh <NIM>@<IP-VM>`, password `<NIM>`), lalu jalankan:
     ```bash
     cd /opt/actions-runner
     ./config.sh --url https://github.com/<OWNER>/<NAMA-REPO> --token <TOKEN_DARI_GITHUB>
     sudo ./svc.sh install
     sudo ./svc.sh start
     ```
   - Pastikan status runner di GitHub berubah menjadi **Idle** (hijau).
3. **Clone Repository ke Laptop:**
   ```bash
   git clone https://github.com/<OWNER>/<NAMA-REPO>.git
   cd <NAMA-REPO>
   ```

---

## Aturan Pengerjaan 5 Fitur
1. **Dilarang `push` langsung ke `main`!** Seluruh perubahan wajib melalui **Pull Request** (riwayat *branch*, *PR*, dan *Actions* menjadi komponen penilaian utama).
2. Setiap fitur wajib dikerjakan pada **branch terpisah** (contoh: `feat/fitur-1`, `feat/fitur-2`, dst.).
3. Setiap fitur wajib memiliki **minimal 1 unit/feature test** di folder `tests/` yang diuji otomatis oleh `php artisan test`.
4. Alur per fitur (ulangi 5 kali untuk 5 fitur):
   ```text
   git checkout main && git pull origin main
   git checkout -b feat/fitur-X
     -> buat fitur Laravel + test
     -> git add . && git commit -m "feat: ..." && git push -u origin feat/fitur-X
     -> buat Pull Request ke main
     -> pastikan CI (test) HIJAU / tidak ada error
     -> Merge Pull Request ke main
     -> cek tab Actions (deploy) & akses http://<IP-VM>:8080
   ```
5. Aplikasi harus berjalan di port **8080** pada VM Debian masing-masing.
