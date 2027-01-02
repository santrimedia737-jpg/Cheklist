# Checklist TokoBasmalah

Aplikasi checklist harian, opname rak, jadwal, dan laporan Toko Basmalah.
Situs statis (tanpa build): `index.html` + berkas PWA. Data tersimpan di Firebase Firestore.

## Isi repositori (semua di akar / root, sejajar dengan index.html)

| Berkas | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi |
| `manifest.json` | Pengaturan PWA (nama, ikon, warna) |
| `sw.js` | Service worker (agar bisa dipasang & tahan sinyal buruk) |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Ikon aplikasi (logo Toko Basmalah) |
| `vercel.json` | Header untuk `sw.js` dan `manifest.json` |
| `firestore.rules` | Aturan keamanan Firestore (tempel di Firebase Console) |

## Update ke GitHub lalu Vercel

```bash
# pertama kali (sekali saja)
git init
git branch -M main
git remote add origin https://github.com/NAMA-AKUN/NAMA-REPO.git

# setiap kali ada pembaruan
git add .
git commit -m "Update aplikasi checklist"
git push -u origin main
```

Vercel otomatis deploy setiap ada push ke `main` (jika repositori sudah terhubung).
Pengaturan Vercel: Framework Preset = **Other**, Build Command = kosong, Output Directory = kosong (akar).

## Setelah deploy
1. Buka link Vercel di HP, muat ulang. Jika sebelumnya pernah dibuka, hapus data situs di Chrome.
2. Menu titik tiga > **Instal aplikasi**.
3. Jika simpan data gagal "Missing or insufficient permissions": Firebase Console > Firestore Database > Rules, tempel isi `firestore.rules`, klik **Publish**.
