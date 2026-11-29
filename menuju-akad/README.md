# Menuju Akad

Checklist dokumen nikah di KUA untuk calon pengantin, disusun per tahap seperti quest:
Rumah → RT/RW → Kelurahan (N1) → Rekomendasi KUA asal → SIMKAH → KUA → Akad.

- Versi: **26.01** (calon pengantin yang belum pernah menikah)
- Dasar aturan: PMA No. 20/2019 jo. PMA No. 30/2024, UU No. 1/1974 jo. UU No. 16/2019
- PWA: bisa dipasang ke layar utama dan berjalan offline
- Semua data (termasuk NIK dan foto bukti) tersimpan di perangkat pengguna, tidak ada server

> Bukan aplikasi resmi dan tidak berafiliasi dengan Kementerian Agama RI.

## Struktur

```
index.html              aplikasi (satu file, data wilayah tertanam)
manifest.webmanifest    metadata PWA
sw.js                   service worker (cache offline)
privacy.html            kebijakan privasi
icons/                  ikon aplikasi (any + maskable)
fonts/                  font self-hosted (OFL)
.nojekyll               matikan pemrosesan Jekyll di GitHub Pages
```

## Deploy ke GitHub Pages

```bash
cd menuju-akad
git init -b main
git add .
git commit -m "Rilis Menuju Akad 26.01"
git remote add origin git@github.com:bazigan/menuju-akad.git
git push -u origin main
```

Lalu di GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save**.
Situs aktif di `https://bazigan.github.io/menuju-akad/` dalam 1–2 menit.

## Rilis versi berikutnya

1. Ubah `VERSION` di `index.html` dan `sw.js` (misal `26.02`).
2. Commit dan push. Service worker akan mengganti cache lama otomatis.

## Jadikan APK / AAB (Google Play)

1. Buka https://www.pwabuilder.com, masukkan URL GitHub Pages di atas.
2. Pilih **Package for stores → Android**. Unduh paketnya (AAB untuk Play Store, APK untuk uji pasang langsung).
3. Simpan **signing key** yang dihasilkan baik-baik; kunci ini dipakai untuk semua update berikutnya.
4. Unggah file `assetlinks.json` dari paket ke `.well-known/assetlinks.json` di repo ini agar aplikasi tampil layar penuh tanpa address bar.

## Lisensi pihak ketiga

Lihat `THIRD_PARTY_NOTICES.md`.
