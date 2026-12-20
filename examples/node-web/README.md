# Starter React / Vue (Vite)

1. Inisialisasi proyek Vite di **root repository** (pilih `React` atau `Vue`):
   ```bash
   npm create vite@latest . -- --template react
   # atau untuk Vue:
   # npm create vite@latest . -- --template vue
   ```
2. Install dependencies & tambahkan Vitest untuk unit test:
   ```bash
   npm install
   npm install -D vitest
   ```
3. Pastikan di `package.json` terdapat script `"test": "vitest run"` dan `"build": "vite build"`.
4. Salin `Dockerfile` dan `docker-compose.yml` dari folder ini ke **root repository**.
