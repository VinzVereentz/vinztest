# Panduan Deploy Frontend di Vercel — Vinz Fast Top-Up (Hanya Vercel)

Panduan singkat untuk men-deploy bagian frontend (React) saja ke Vercel.

1. Daftar / login di https://vercel.com
2. Klik "Add New" → "Project" → pilih "Import Git Repository" → hubungkan akun GitHub dan pilih repository `VinzVereentz/vinztest`.
3. Saat konfigurasi project di Vercel:
   - Root Directory: `frontend`
   - Framework Preset: Create React App (Vercel biasanya mendeteksi otomatis)
   - Build Command: `yarn build` (atau `npm run build` jika pakai npm)
   - Output Directory: `build`

4. Environment Variables (penting):
   - `REACT_APP_BACKEND_URL` — URL backend (contoh: `https://vinz-backend.onrender.com`). TIDAK pakai slash di akhir.
   - (Opsional) `REACT_APP_WA_NUMBER` — nomor WhatsApp untuk tombol (format internasional tanpa +, contoh: `628179997034`)
   - (Opsional) `REACT_APP_ADMIN_FEE` — biaya admin jika ada (angka)
   - (Opsional) `REACT_APP_QRIS_IMG` — URL publik gambar QRIS jika tidak menyimpan gambar di repo

   Tambahkan ini di Settings → Environment Variables sebelum melakukan deploy agar build meng-embed nilai-nilai tersebut.

5. Klik "Deploy". Vercel otomatis membangun dan menerbitkan situs. Setiap push ke branch yang dipantau akan otomatis trigger deploy.

6. Setelah deploy selesai, buka URL publik (misal: `https://vinz-fast-topup.vercel.app`) dan uji:
   - Buka halaman, buat pesanan → pastikan QRIS muncul
   - Tombol WhatsApp mengarah ke `https://wa.me/REACT_APP_WA_NUMBER`
   - Jika memakai gambar QRIS via repo, pastikan file tersebut sudah ter-commit di `frontend/public` dan path yang dipakai benar

Tips & Troubleshooting
- Jika build gagal: lihat log build di Vercel → periksa dependencies, pastikan `yarn build` berjalan lokal tanpa error.
- Jika frontend gagal terhubung ke backend: pastikan `REACT_APP_BACKEND_URL` benar dan backend menerima request dari origin Vercel (CORS).
- Untuk testing lokal: jalankan `REACT_APP_BACKEND_URL=https://... yarn start` atau set di `.env.local`.
- Untuk keamanan: jangan commit file `.env` yang berisi secret. Pakai Environment Variables di Vercel.

Butuh saya tambahkan file ini ke repo sebagai /app/DEPLOY_VERCEL.md?