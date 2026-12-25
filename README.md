# DNZMAIL

Prototype React + TypeScript bertema putih.

## Jalankan di Windows
1. Install Node.js LTS: https://nodejs.org/
2. Ekstrak ZIP dan buka folder `DNZMAIL` di VS Code.
3. Terminal > New Terminal, jalankan:
   `npm install`
   `npm run dev`
4. Buka URL localhost yang ditampilkan Vite.

## Build dan hosting
Jalankan `npm run build`. Folder output adalah `dist`. Hubungkan repository GitHub ke Vercel sebagai proyek Vite (Build: `npm run build`, Output: `dist`).

## Batasan keamanan dan fitur
- Import TXT hanya mengekstrak alamat Outlook/Hotmail/Live.
- Password dan token sengaja tidak dibaca, ditampilkan, disimpan, atau dikirim.
- Inbox/Trash belum aktif; memerlukan Microsoft OAuth resmi dan Microsoft Graph untuk akun yang pengguna miliki atau berizin mengakses.
- Ini frontend prototype; daftar disimpan di memori halaman dan hilang saat reload.
- File impor tetap lokal di browser; website cloud tidak otomatis menyinkronkan file antarperangkat.
- Jangan pernah menaruh client secret atau refresh token di frontend atau repository publik.
