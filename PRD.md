# Product Requirements Document (PRD)
**Project Name:** 1-Bit Celestial Star-Atlas Silent Manga Profile README (*Solar System*)
**Target User:** `unicornlite`
**Document Status:** Final

---

## 1. Project Overview
- **Objective:** GitHub Profile README berfokus visual/art bergaya peta bintang astronomi 1-bit tanpa teks (silent), menampilkan seluruh Tata Surya kita dari Matahari hingga *Pale Blue Dot* dengan animasi CSS penuh.
- **Vibe/Atmosphere:** Gelap, hening, 1-bit dithered (Bayer/halftone), peta observatorium astronomi, tanpa figur manusia dan tanpa elemen teks.

## 2. Design & Visual Specifications
- **Color Palette (HITAM-PUTIH SAJA):**
  - Hanya `#000000` dan `#FFFFFF`. Tanpa aksen warna atau abu-abu datar.
  - Tekstur hanya lewat pola Bayer dithering (`b1`–`b7`), hatch, dan garis orbit/reticle.
  - Animasi menggunakan pure CSS `@keyframes` (halus tanpa `steps()`, kelipatan periode `stroke-dashoffset` eksak, dan `@media (prefers-reduced-motion: reduce)`), tanpa JavaScript.
- **Imagery (5 SVG di `assets/`):**
  - `cover.svg` (`800x1080`): Orrery heliosentris penuh berisi Matahari, seluruh 8 planet mengorbit sesuai kecepatan relatif Kepler, Sabuk Asteroid, dan komet melintas.
  - `page_01.svg` (`800x1120`): Tepi Matahari mendidih dengan transit Merkurius, 4 porthole teleskop planet kebumian (Merkurius berkawah, Venus beratmosfer tebal dengan rotasi *retrograde*, Bumi dan Bulan, Mars dengan Phobos dan Deimos), serta sabuk asteroid paralaks.
  - `page_02.svg` (`800x1120`): Jupiter dengan pita awan, Great Red Spot, dan bulan Galilean; Saturnus dengan cincin es-batu utuh penuh dan Titan; Uranus miring 98 derajat dengan cincin vertikal; Neptunus dengan angin supersonik kencang.
  - `page_03.svg` (`800x1120`): Sistem biner Pluto-Charon, Voyager 1 mengirim sinyal radio menjauh, dan halaman akhir *Pale Blue Dot*.
  - `footer.svg` (`800x240`): Banner footer horizontal menampilkan tepi Matahari diikuti susunan lengkap ke-8 planet dan Sabuk Asteroid.

## 3. Content Architecture (Top to Bottom)
1. **Cover** (`cover.svg`).
2. **Page 01** (`page_01.svg`).
3. **Page 02** (`page_02.svg`).
4. **Page 03** (`page_03.svg`).
5. **Footer** (`footer.svg`).
- **Tidak ada teks sama sekali di dalam aset SVG** (silent).

## 4. Content Rules (Mengikat)
- **Jangan masukkan produk apa pun**, jangan sebut namanya, jangan beri link live, link showcase, atau link repo mana pun.
- **Jangan tulis nama asli, status mahasiswa, atau pendidikan.** Jangan pakai kata "joki"; pakai "pembuatan" / "jasa pembuatan" bila teks diperlukan.
- **Jangan buat badge sosmed** (LinkedIn, X, Portfolio, Email). Tidak ada URL valid untuk itu.

## 5. Technical Requirements
- **Format:** `README.md` menggunakan GitHub Flavored Markdown (GFM).
- **Layouting:** 5 gambar SVG (`cover`, `page_01`–`page_03`, `footer`, lebar 820) di dalam `<div align="center">`, dipisah `<br /><br />`.
- **Custom Assets:** 5 file `.svg` di `assets/`, hitam-putih murni, animasi CSS di dalam SVG tanpa JavaScript.
