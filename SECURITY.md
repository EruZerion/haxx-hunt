# Security Policy

## Melaporkan kerentanan

**Jangan** membuka issue publik untuk masalah keamanan.

Kirim laporan ke **arfanjordan911@gmail.com** dengan informasi:
- Deskripsi singkat kerentanan
- Langkah reproduksi (perintah, request, atau kode)
- Dampak yang mungkin terjadi
- Saran perbaikan (opsional)

Kami berusaha merespons dalam **7 hari** dan akan mengabari perkembangan perbaikannya.

## Cakupan

- Kode di repo ini (Worker API, UI statis, skrip).
- Konfigurasi deploy dan rahasia yang seharusnya tidak ada di repo.

## Praktik keamanan

- Rahasia (API key, token) disimpan di environment/secrets platform, bukan di repo.
- Jangan sertakan data pribadi pengguna pada issue atau log publik.
