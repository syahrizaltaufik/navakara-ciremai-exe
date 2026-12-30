# Navakara Nusantara – Edisi Ciremai (Windows .exe)

Pembungkus Electron untuk game. Isi game ada di `app/index.html`.

## Cara membuat .exe (tanpa pasang apa pun di PC)
1. Unggah semua isi folder ini ke repo GitHub (mis. `navakara-ciremai-exe`).
2. Buka tab **Actions** → workflow **Build EXE** (jalan otomatis saat push, atau klik *Run workflow*).
3. Setelah selesai (sekitar 3–5 menit), buka run-nya lalu unduh artifact **Navakara-Ciremai-Windows**.
   - `Navakara-Ciremai-Setup.exe` = installer
   - `Navakara-Ciremai-Portable.exe` = satu file, langsung klik

## Memperbarui game
Ganti `app/index.html` dengan versi terbaru lalu push. .exe baru terbentuk otomatis.

## Membangun di PC sendiri
Butuh Node.js 20+: `npm install` lalu `npm run dist` (hasil di folder `dist`).
Uji tanpa build: `npm start`.

## Catatan
- F11 = layar penuh, F5 = muat ulang.
- Windows SmartScreen mungkin memperingatkan karena aplikasi belum ditandatangani. Pilih *More info → Run anyway*.
