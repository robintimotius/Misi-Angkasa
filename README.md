<p align="center">
  <img src="docs/images/banner.png" alt="Banner Misi Angkasa" width="100%">
</p>

<h1 align="center">Misi Angkasa</h1>

<p align="center">
  Game web interaktif berbahasa Indonesia berisi empat misi kecil untuk menjelajahi galaksi.
</p>

<p align="center">
  <a href="https://robintimotius.github.io/Misi-Angkasa/"><strong>Demo GitHub Pages</strong></a>
  ·
  <a href="https://github.com/robintimotius/Misi-Angkasa">Repositori</a>
  ·
  <a href="README.en.md">English</a>
</p>

> Tautan demo aktif setelah GitHub Pages diaktifkan dari branch `main` folder root dan proses publikasinya selesai. Panduan lengkapnya ada di [docs/deployment.md](docs/deployment.md).

## Tentang

**Misi Angkasa** adalah pengalaman web interaktif karya Grey. Pemain menyelesaikan rangkaian misi ringan bertema luar angkasa: menangkap bintang, mengikuti tes astronot, menjelajahi galaksi 3D, menyiapkan peluncuran roket, lalu membuka misi rahasia untuk mendapatkan lencana Penjelajah Galaksi.

Proyek portofolio ini menggabungkan antarmuka web, animasi, interaksi permainan, visual 3D, gambar, dan audio dalam satu pengalaman yang dibuka langsung dari browser, tanpa proses *build*.

## Fitur

| Bagian | Isi |
| --- | --- |
| Misi 1 | Tangkap 6 bintang yang bergerak untuk mengisi bahan bakar roket. |
| Misi 2 | Tes astronot tanpa jawaban salah, dengan 3 tipe hasil astronot. |
| Misi 3 | Galaksi 3D berisi 5 planet misterius. Putar galaksi, ketuk planet, terbang, dan mendarat untuk menemukan semuanya. |
| Misi 4 | Tahan tombol peluncuran untuk mengisi tenaga mesin roket. |
| Misi Rahasia | Temukan lencana tersembunyi dan klaim gelar Penjelajah Galaksi. |
| Audio | Efek suara hasil sintesis WebAudio dan musik latar yang menyertai perjalanan. |
| Visual | Antarmuka luar angkasa, animasi, planet dengan tema berbeda, dan adegan galaksi 3D. |

## Tangkapan Layar

![Layar awal Misi Angkasa](docs/images/screenshot-home.png)

![Galaksi 3D lima planet pada Misi 3](docs/images/screenshot-gameplay.png)

![Hasil tes astronot pada Misi 2](docs/images/screenshot-result.png)

## Cara Bermain

1. Buka demo, lalu tekan **Launch Mission**.
2. Selesaikan Misi 1 sampai Misi 4 secara berurutan.
3. Pada Misi 3, geser layar untuk memutar galaksi dan ketuk planet untuk terbang ke sana. Temukan kelima planet.
4. Selesaikan peluncuran, lalu buka misi rahasia untuk mengklaim lencana.
5. Main lagi dan coba jawaban berbeda pada Misi 2 untuk melihat tipe astronot lainnya.

## Teknologi

- HTML5, CSS3, dan JavaScript murni, tanpa *framework* dan tanpa proses *build*.
- [Three.js](https://threejs.org/) r128 yang disertakan lokal di `assets/vendor/` untuk galaksi 3D pada Misi 3.
- WebAudio untuk efek suara dan suasana.
- [Google Fonts](https://fonts.google.com/) untuk tipografi.
- GitHub Pages untuk publikasi situs statis.

Misi 3 memerlukan browser yang mendukung WebGL. Koneksi internet diperlukan untuk memuat Google Fonts; Three.js disertakan lokal.

## Menjalankan Secara Lokal

Jalankan melalui server HTTP lokal agar gambar, audio, dan manifest termuat dengan benar:

```bash
python -m http.server 8000
```

Lalu buka <http://localhost:8000/>. Hentikan server dengan `Ctrl+C`.

## Struktur Proyek

```text
Misi-Angkasa/
├── index.html               # Halaman, gaya, dan logika utama game
├── 404.html                 # Halaman tidak ditemukan untuk GitHub Pages
├── manifest.webmanifest     # Identitas dan ikon dasar situs
├── assets/
│   ├── audio/               # Musik latar (track-01 s.d. track-03)
│   ├── icons/               # Favicon dan ikon manifest
│   ├── images/              # Gambar game dan gambar Open Graph
│   └── vendor/              # Three.js r128 (lisensi MIT)
├── docs/
│   ├── deployment.md        # Panduan unggah dan aktivasi GitHub Pages
│   └── images/              # Banner, social preview, tangkapan layar
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── NOTICE.md
├── README.md
└── README.en.md
```

## Publikasi

Situs diterbitkan langsung dari branch `main` folder root, tanpa GitHub Actions:

1. Unggah **isi folder proyek** ke root repositori, termasuk berkas titik seperti `.nojekyll`.
2. Buka **Settings → Pages → Build and deployment**.
3. Pilih **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, lalu simpan.
4. Tunggu publikasi selesai, lalu buka <https://robintimotius.github.io/Misi-Angkasa/>.

Langkah rinci, pengaturan About, *social preview*, dan penyelesaian masalah ada di [docs/deployment.md](docs/deployment.md).

## Kredit

- Konsep, kode, dan penyusunan pengalaman: **Grey** ([@robintimotius](https://github.com/robintimotius))
- Galaksi 3D: [Three.js](https://threejs.org/)
- Tipografi: [Google Fonts](https://fonts.google.com/)
- Gambar meme hewan dan musik: milik pemegang hak masing-masing. Rinciannya ada di [NOTICE.md](NOTICE.md).

## Lisensi dan Hak Cipta

> **Peringatan:** Lisensi MIT dalam repositori ini **hanya berlaku untuk kode, teks, dan desain asli karya Grey**. Lisensi tersebut **tidak mencakup** gambar meme, musik, Three.js, Google Fonts, tangkapan layar yang memuat aset tersebut, atau materi pihak ketiga lainnya.

Kode asli Grey dilisensikan di bawah [Lisensi MIT](LICENSE). Pengecualian dan status aset pihak ketiga dijelaskan di [NOTICE.md](NOTICE.md). Jangan menganggap gambar meme dan musik dalam proyek ini bebas digunakan atau didistribusikan ulang hanya karena repositori ini bersifat publik.
