# Hand Effects — Web Edition

Versi web awal dari `hand_effects.py`, ditujukan untuk Chrome Android.

## Menjalankan
1. Ekstrak folder project.
2. Upload `index.html` ke hosting statis yang menyediakan HTTPS (misalnya GitHub Pages, Netlify, atau Vercel).
3. Buka URL HTTPS melalui Chrome Android.
4. Tekan **Mulai Kamera** dan izinkan akses kamera.

Untuk uji lokal di komputer:
- Jalankan `python -m http.server 8000`
- Buka `http://localhost:8000` di browser komputer.

Catatan:
- Akses kamera pada Android membutuhkan HTTPS (localhost adalah pengecualian untuk pengujian lokal di perangkat yang sama).
- MediaPipe Tasks Vision dan model `.task` dimuat dari CDN/internet saat halaman dibuka.
- Efek visual utama sudah diporting ke Canvas. Pemisahan badan/latar belakang (Selfie Segmentation) dari versi Python belum dimasukkan pada versi web awal.
- Kinerja tergantung perangkat dan browser. Jika lambat, tutup tab lain dan gunakan pencahayaan cukup.
