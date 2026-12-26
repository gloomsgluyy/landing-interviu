# Execution Log — Landing Page InterviU

## 2026-12-26 — Ganti 21 hotlink Unsplash dengan berkas lokal

**Ruang lingkup:** hanya `src` pada 21 `<img>` yang diganti. Layout, CSS, animasi, `class`,
`id`, dan atribut `data-8b-*` tidak disentuh. `alt`, `width`, `height`, `loading`, dan
`style` (`object-position`) dipertahankan apa adanya.

### Berkas yang diedit

| Berkas | Slot | Hasil |
|---|---|---|
| `index.html` | 21 | `src` hotlink Unsplash -> `assets/<nama-baku>.jpg` |
| `index_gsap.html` | 21 | `src` hotlink Unsplash -> `assets/<nama-baku>.jpg` |

Pemetaan slot -> berkas mengikuti urutan kemunculan di halaman, yang sama dengan kolom
"No" di §3 `LANDING_IMAGE_ASSETS.md`. Sebelum setiap `src` diganti, atribut
`width`/`height` tiap slot dicocokkan dengan kolom "Atribut HTML (w x h)" di §3.

### Slot yang selesai

21 dari 21 selesai. Tidak ada slot yang tertahan.

```
01-help-pilihan-kata.jpg      02-help-isi-jawaban.jpg      03-visit-1-unggah.jpg
04-visit-2-pahami.jpg         05-visit-3-latih.jpg         06-visit-4-tinjau.jpg
07-play-1-kutipan-nyata.jpg   08-play-2-skor-program.jpg   09-play-3-penjelasan-indonesia.jpg
10-play-4-pengucapan.jpg      11-team-1-perencana.jpg     12-team-2-pewawancara.jpg
13-team-3-penilai-isi.jpg     14-team-4-penilai-bahasa.jpg 15-places-1-inggris.jpg
16-places-2-deutsch.jpg       17-places-3-nihongo.jpg     18-places-4-sesi-contoh.jpg
19-stories-1-laptop-ponsel.jpg 20-stories-2-kamera-tripod.jpg 21-stories-3-mikrofon.jpg
```

### Format berkas (§2 aturan 5)

Berkas asli di `assets/` adalah AVIF asli (magic `ftypavif`) dengan ekstensi `.avif`.
Karena §3 menetapkan nama final `NN-section-slot.jpg` dan §2 aturan 5 melarang data
WebP/AVIF disimpan dengan ekstensi `.jpg`, ke-21 berkas dikonversi ke JPEG sungguhan
(Pillow 11 + `pillow-avif-plugin`, quality 90, subsampling 0, progressive) dan disimpan
dengan nama persis seperti §3. Resolusi dipertahankan apa adanya (tidak di-upscale).

Berkas master `.avif` sengaja **tidak** dihapus: dipakai sebagai sumber konversi dan
masih berguna bila perlu re-encode. Hapus bila tidak diperlukan.

### Hasil verifikasi lisensi (§6)

**Belum selesai — terhalang akses jaringan.** `images.unsplash.com` dapat dijangkau
(HTTP 200), tetapi setiap halaman foto di `unsplash.com` mengembalikan 401 Unauthorized
(endpoint `napi` 403), sehingga kalimat "Free to use under the Unsplash License" pada
halaman foto tidak dapat dibaca dan nama fotografer tidak dapat diambil. Tidak ada
fotografer yang dicocokkan secara diam-diam. `CREDITS.md` diisi dengan data yang bisa
diverifikasi (nama berkas + photo id) dan sisanya ditandai menunggu verifikasi manual.

Catatan: berkas yang dipakai adalah salinan lokal dari foto yang sama dengan hotlink
Unsplash sebelumnya, jadi status lisensinya sama dengan foto aslinya.

### Verifikasi lain yang dilakukan

- Kedua berkas HTML: dibalik substitusinya dan dibandingkan byte-per-byte dengan
  versi asli — panjang identik, dan seluruh byte di luar atribut `src` tidak berubah.
- `images.unsplash.com` tidak ada lagi di `src` mana pun.
- Chrome headless (CDP): 21 slot termuat dengan `naturalWidth` sesuai ukuran berkas
  (1170/1332/1331/1172/1173/1196/795/687/1074/1974 px), tidak ada gambar pecah;
  tinggi/lebar kotak sesuai rasio CSS (lingkaran 380x380, lengkung 380x475, arch team
  190x232, stories 384x452).
- Lebar 1440 px dan 375 px diperiksa; layout tidak melompat.
- `index_gsap.html` diperiksa terpisah: 21 slot termuat, tidak ada gambar pecah.
- Catatan DOM: halaman membuat 4 salinan runtime dari daftar `places` (kode template
  mengklon 4 item `places` untuk mode gulir, lihat `index.html` baris 1320). Salinan itu
  mewarisi `src` lokal yang sama dan `alt`-nya dikosongkan oleh template (baris 1314,
  `aria-hidden` + `inert`) — perilaku asli template, bukan perubahan dari penggantian ini.

### Catatan rasio (§3 "Unduh (w x h)")

Ukuran unduh §3 (lebar 1600 px) tidak bisa diikuti: berkas lokal yang disediakan sudah
beresolusi lebih kecil (1170x780, 1332x749, 687x1031, dst.) dan orientasinya berbeda dari
potongan yang disyaratkan §3 pada enam slot — 01, 09, 13, 14, 15, dan 17. CSS
memakai `object-fit: cover` pada semua wadah, jadi gambar tetap terpotong sesuai jendela
tanpa gambar pecah; subjek tetap terlihat pada semua slot (terdicek di layar). Framing
slot 01 (dua perempuan) lebih banyak menampilkan area jendela dan meja dibanding potongan
potret asli Unsplash. Untuk framing yang identik dengan desain, slot-slot itu perlu
diunduh ulang pada ukuran §3 (butuh akses ke halaman foto + verifikasi lisensi §6).
