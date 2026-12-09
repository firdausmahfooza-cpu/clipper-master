# Clipp Master Mix (`clipp-master-mix`)

Workspace produksi konten dan video AI serba ada berbasis lokal untuk penggunaan pribadi. Menggabungkan alur kerja **Opus Clip** (ekstraksi klip 9:16, skor viralitas, safe-zone overlay, dynamic captions) dan **Social Visual / SOVI** (Brand Vault, Creative Studio, Planner 30 Hari, Ads Brief Lab, Performance Audit) dengan persistensi lokal **SQLite** dan engine **Gemini API** (`@google/genai`).

## Arsitektur & Fitur Utama
- **Tanpa Login / Tanpa SaaS Bloat:** Membuka `localhost` langsung masuk ke ruang kerja aktif.
- **Global Brand DNA Injection:** Profil brand aktif di Top Bar otomatis disuntikkan ke seluruh prompt Clipper, Creative Studio, Planner, Ads Lab, dan Audit.
- **One-Click Clip-to-Campaign:** Tombol **Kirim ke Campaign & Studio** di Video Clipper meneruskan konteks klip langsung ke Creative Studio, Kalender 30 Hari, atau Ads Brief Architect.
- **Mode Fallback Media Otomatis:** Jika `ffmpeg` atau `yt-dlp` belum terpasang di mesin lokal, aplikasi tetap berjalan penuh dengan Simulator 9:16 HTML5, unduh `.SRT`, dan salin **CapCut Editing Blueprint**.

## Menjalankan Secara Lokal

1. Instal seluruh dependensi root, server, dan client:
```bash
npm run install:all
```

2. Jalankan backend Express + frontend Vite secara bersamaan:
```bash
npm run dev
```

3. Buka di browser:
- Frontend UI: `http://localhost:5173`
- Backend API: `http://localhost:3001/api/health`

4. Masuk ke menu **Settings & System Check** di sidebar untuk memasukkan **Gemini API Key** Anda (tersimpan lokal di `.env`) serta mengecek status `FFmpeg` dan `yt-dlp`.

## Verifikasi TypeScript & Build Produksi
```bash
npm run typecheck
npm run build
```

## Opsional: Memasang FFmpeg dan yt-dlp (untuk Render MP4 & Unduh YouTube Lokal)

### Windows (via Winget)
```powershell
winget install Gyan.FFmpeg
winget install yt-dlp.yt-dlp
```
Setelah instalasi, buka ulang terminal lalu klik **Cek Ulang Sistem** pada halaman **Settings & System Check**.

### macOS (via Homebrew)
```bash
brew install ffmpeg yt-dlp
```
