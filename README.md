# Simulasi Tebak Bohong (Hiburan)

Permainan web satu halaman: kamera dan mikrofon menampilkan panel mata, bibir, kepala, nada, dan volume, lalu hasil BOHONG atau JUJUR dibuka dari kunci jawaban yang kamu tulis sendiri.

**Ini hanya hiburan.** Alat ini tidak bisa dan tidak dimaksudkan untuk mendeteksi kebohongan. Sensor hanya tampilan; hasil ditentukan oleh kunci jawaban.

## Fitur
- Titik wajah: oval wajah, alis, mata, hidung, dan mulut. Telinga tidak tersedia di model ini.
- Kalibrasi mata per orang, deteksi kedip, dan status mulut dan kepala.
- Volume (dBFS) dan perkiraan nada (Hz) dari mikrofon.
- Ronde berdurasi 6, 10, atau 15 detik, dengan ringkasan setelah selesai.
- Transkrip ucapan bahasa Indonesia (Chrome atau Edge, butuh internet).
- Pintasan Spasi untuk mulai ronde atau buka kunci.
- Input tersimpan di browser (localStorage).

## Cara pakai
1. Buka halaman dan tekan **Nyalakan kamera**. Izinkan kamera dan mikrofon.
2. Isi pernyataan (opsional) dan **kunci jawaban** yang diawali `JUJUR` atau `BOHONG`.
3. Tekan **Mulai ronde**, ucapkan pernyataanmu.
4. Setelah selesai, tekan **Buka kunci** untuk melihat hasilnya.

## Menjalankan secara lokal
```powershell
cd D:\Claude_Folder\simulasi-tebak
python -m http.server 8830
```
Lalu buka `http://127.0.0.1:8830`.

## Privasi
- Video kamera tidak direkam dan tidak dikirim ke server mana pun.
- Model wajah (MediaPipe) dimuat dari CDN jsDelivr dan Google Storage.
- Transkrip ucapan di Chrome/Edge diproses oleh layanan pengenalan suara browser (Google).

## Batasan
- Nada dan kedip adalah perkiraan dan bisa meleset di lingkungan bising.
- Pengujian otomatis hanya mencakup logika murni (`SimCore`): nada, dB, kalibrasi mata, kedip, dan kunci. Kamera, model wajah, dan transkrip perlu diuji langsung di perangkat.
