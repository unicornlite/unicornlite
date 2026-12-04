# Product Requirements Document (PRD)
**Project Name:** 1-Bit 3D Silent Manga Profile README
**Target User:** `unicornlite`
**Document Status:** Final (direvisi 4 Des 2026, menggantikan PRD surveillance/eye)

---

## 1. Project Overview
- **Objective:** GitHub Profile README yang berfokus pada visual/art. Manga 1-bit, tanpa teks sama sekali (silent), geometri 3D, motif mata.
- **Vibe/Atmosphere:** Gelap, misterius, 1-bit dithered (halftone/Bayer), manga, retro text adventure / visual novel.

## 2. Design & Visual Specifications
- **Color Palette (HITAM-PUTIH SAJA):**
  - Hanya `#000000` dan `#FFFFFF` (terverifikasi: 680 kemunculan putih + 510 hitam, nol warna abu-abu datar). Tanpa aksen warna apa pun, termasuk merah/maroon.
  - Tekstur hanya lewat pola halftone (titik), hatch, garis kecepatan (speed lines), dan grid perspektif.
  - Efek animasi (jika ada) memakai CSS `@keyframes` di dalam SVG, tanpa JavaScript.
- **Imagery:**
  - 4 SVG di `assets/`: `cover.svg` (800x1080), `page_01.svg`, `page_02.svg`, `page_03.svg` (800x1120).
  - Cover: lempeng 3D + mata di tengah, speed lines, halftone, barcode.
  - Page 01: monitor bermata, kubus 3D, bingkai bermata, mata besar.
  - Page 02: kristal bermata, monolit, 6 panel ikon (mata, EKG, reticle, level bar), pintu + sosok.
  - Page 03: kartu 3D, monitor EKG, pintu bermata besar.
  - Semua panel hitam-putih, tema mata + geometri 3D.

## 3. Content Architecture (Top to Bottom)
1. **Cover** (`cover.svg`).
2. **Page 01** (`page_01.svg`).
3. **Page 02** (`page_02.svg`).
4. **Page 03** (`page_03.svg`).
- **Tidak ada teks sama sekali di README** (silent manga). Identitas, DOES, tech stack, dan statistik tidak ditampilkan sebagai teks - sesuai keputusan user 4 Des 2026 (baris teks WHO/DOES/STACK/STATS sudah dihapus, lalu template manga ini dipasang apa adanya).

## 4. Content Rules (Mengikat)
- **Jangan masukkan produk apa pun**, jangan sebut namanya, jangan beri link live, link showcase, atau link repo mana pun.
- **Jangan tulis nama asli, status mahasiswa, atau pendidikan.** Jangan pakai kata "joki"; pakai "pembuatan" / "jasa pembuatan" bila teks diperlukan.
- **Jangan buat badge sosmed** (LinkedIn, X, Portfolio, Email). Tidak ada URL valid untuk itu.

## 5. Technical Requirements
- **Format:** `README.md` menggunakan GitHub Flavored Markdown (GFM).
- **Layouting:** 4 gambar SVG portrait (lebar 820) di dalam satu `<div align="center">`, dipisah `<br /><br />`.
- **Custom Assets:** 4 file `.svg` di `assets/`, hitam-putih murni, animasi CSS di dalam SVG.
- **Automation:** Tidak ada. Workflow generate-bomberman.yml DIHAPUS 4 Des 2026 karena contribution graph sudah tidak ditampilkan di README (branch `output` dibiarkan apa adanya sebagai arsip).
