# Panduan Unggah dan Aktivasi GitHub Pages

Panduan ini untuk menerbitkan Misi Angkasa ke repositori
`robintimotius/Misi-Angkasa` dan demo
<https://robintimotius.github.io/Misi-Angkasa/>.

Metode yang dipakai hanya satu: **Deploy from a branch**, branch `main`,
folder `/ (root)`. Tidak ada workflow GitHub Actions dalam paket ini karena
situsnya statis dan tidak memerlukan proses *build*. Jangan mengaktifkan dua
metode publikasi sekaligus.

## 0. Periksa Hak Cipta Sebelum Publik

> Gambar meme hewan dan tiga berkas musik dalam paket ini adalah aset pihak
> ketiga yang izin publikasinya belum terbukti. Lihat [NOTICE.md](../NOTICE.md).
> Lisensi MIT hanya mencakup kode asli Misi Angkasa dan tidak melegalkan publikasi
> aset tersebut.

Sebelum mengunggah ke repositori publik, pilih salah satu:

1. Buktikan izin atau lisensi yang mengizinkan distribusi melalui repo
   publik dan GitHub Pages, lalu catat sumbernya di `NOTICE.md`.
2. Ganti gambar dan musik dengan karya asli atau aset berlisensi jelas.
   Berkas pengganti cukup memakai nama yang sama di `assets/images/` dan
   `assets/audio/` agar kode tidak perlu diubah.
3. Pertahankan repositori sebagai privat sampai aset diganti.

## 1. Periksa Isi Paket

Yang diunggah adalah **isi folder proyek**, bukan folder pembungkusnya dan
bukan berkas ZIP. Di root repositori harus langsung terlihat:

```text
index.html
404.html
README.md
manifest.webmanifest
assets/
docs/
.nojekyll
.gitignore
.gitattributes
```

Jika hasil unggah menjadi `Misi-Angkasa/index.html`, GitHub Pages dari root
tidak akan menemukan halaman utama dan demo akan menampilkan 404.

Berkas titik seperti `.nojekyll` mudah terlewat saat unggah manual. Tampilkan
berkas tersembunyi di pengelola file:

- Windows File Explorer: **View → Show → Hidden items**.
- macOS Finder: tekan **Command + Shift + .**

## 2A. Unggah Melalui Web GitHub

1. Buka <https://github.com/robintimotius/Misi-Angkasa>.
2. Periksa isi repositori yang sudah ada. Jika ada berkas bernama sama,
   bandingkan dahulu sebelum menimpanya.
3. Klik **Add file → Upload files**.
4. Buka folder proyek, pilih **seluruh isinya** termasuk berkas titik dan
   folder `assets/` serta `docs/`, lalu seret ke area unggah.
5. Periksa daftar berkas sebelum commit. Pastikan `.nojekyll`, `index.html`,
   dan folder `assets` benar-benar muncul.
6. Isi pesan commit, misalnya `feat: rilis awal Misi Angkasa v1.0.0`.
7. Pilih commit langsung ke branch `main`, lalu klik **Commit changes**.
8. Buka halaman utama repositori dan periksa struktur berkas sekali lagi.

## 2B. Unggah Melalui Git

Cara ini lebih andal untuk berkas titik dan folder bersarang:

```bash
git clone https://github.com/robintimotius/Misi-Angkasa.git
cd Misi-Angkasa
cp -R /path/ke/folder-proyek/. .
git status
git add .
git status --short
git commit -m "feat: rilis awal Misi Angkasa v1.0.0"
git push origin main
```

Titik di akhir perintah `cp` berarti isi folder disalin, bukan foldernya.
Periksa keluaran `git status --short` sebelum commit. Jika push ditolak
karena repositori jarak jauh lebih baru, jalankan
`git pull --rebase origin main`, selesaikan konflik bila ada, periksa ulang,
lalu push kembali. Jangan memakai `git push --force`.

Gunakan autentikasi resmi GitHub melalui browser atau GitHub CLI. Jangan
menaruh token di URL remote, berkas, atau pesan commit.

## 3. Aktifkan GitHub Pages

Setelah berkas berada di branch `main`:

1. Buka repositori, lalu masuk ke **Settings → Pages**.
2. Pada **Build and deployment**, atur **Source** menjadi
   **Deploy from a branch**.
3. Pilih branch **`main`** dan folder **`/ (root)`**.
4. Klik **Save**.
5. Tunggu sampai GitHub menyatakan situs diterbitkan. Statusnya terlihat di
   halaman Settings → Pages.

## 4. Verifikasi Demo

Buka <https://robintimotius.github.io/Misi-Angkasa/> dan periksa:

1. Halaman utama game tampil, bukan README dan bukan 404 GitHub.
2. Keempat misi dan misi rahasia dapat diselesaikan.
3. Galaksi 3D tampil dan kelima planet dapat dibuka.
4. Semua gambar tampil dan audio berbunyi setelah interaksi.
5. Favicon tampil.
6. URL salah seperti
   <https://robintimotius.github.io/Misi-Angkasa/halaman-tidak-ada>
   menampilkan halaman 404 khusus dengan tombol kembali ke game.
7. Tampilan desktop dan seluler sama-sama rapi.

Baru setelah verifikasi ini lulus, demo boleh disebut aktif.

## 5. Pengaturan About dan Social Preview

Pada halaman utama repositori, klik ikon roda gigi di bagian **About**:

- **Description:** `Game mini interaktif berbahasa Indonesia bertema luar angkasa: tangkap bintang, tes astronot, galaksi 3D, peluncuran roket, dan misi rahasia.`
- **Website:** `https://robintimotius.github.io/Misi-Angkasa/`
  (isi setelah Pages terverifikasi aktif)
- **Topics:** `html`, `css`, `javascript`, `three-js`, `webgl`,
  `browser-game`, `interactive-game`, `space-game`, `indonesia`,
  `github-pages`

Tangkapan layar `docs/images/misi-angkasa.webp` tidak otomatis menjadi
pratinjau repositori. Jika ingin memasang pratinjau yang sama, gunakan
**Settings → Social preview → Edit → Upload an image...**. Konversi ke PNG
atau JPG bila format WebP tidak didukung.

## 6. Rilis v1.0.0 (Opsional)

Setelah Pages terverifikasi, buat tag dan GitHub Release `v1.0.0` dari commit
yang sama dengan yang terpublikasi. Catatan rilis dapat merujuk ke
[CHANGELOG.md](../CHANGELOG.md).

## Penyelesaian Masalah

| Masalah | Penyebab paling mungkin | Solusi |
| --- | --- | --- |
| Demo menampilkan 404 GitHub | `index.html` tersarang di `Misi-Angkasa/index.html` | Pindahkan isi folder ke root repositori |
| Yang tampil README, bukan game | `index.html` tidak ada di root sumber publikasi | Pastikan sumber Pages `main` + `/ (root)` dan `index.html` di root |
| Gambar atau audio 404 | Path salah atau huruf besar-kecil nama berkas berbeda | Samakan persis path relatif `assets/...` dengan nama berkas |
| Berkas titik hilang | Berkas tersembunyi tidak ikut dipilih saat unggah web | Tampilkan hidden items, unggah ulang, atau gunakan Git |
| Perubahan tidak terlihat | Publikasi belum selesai atau cache browser | Tunggu status Pages selesai, lalu hard refresh |
| Galaksi 3D kosong | WebGL tidak tersedia atau berkas Three.js lokal gagal dimuat | Periksa konsol browser dan keberadaan `assets/vendor/three.r128.min.js` |
| Audio tidak langsung berbunyi | Browser memblokir autoplay dan audio dimuat saat dibutuhkan | Tekan tombol mulai; ini perilaku yang benar dan hemat data |
| Pratinjau tautan tidak bergambar | Gambar Open Graph belum terpublikasi atau cache platform | Buka URL gambar langsung dan tunggu cache diperbarui |
