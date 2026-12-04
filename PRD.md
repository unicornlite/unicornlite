# Product Requirements Document (PRD)
**Project Name:** Monochrome 1-Bit Profile README
**Target User:** `unicornlite`
**Document Status:** Final (direvisi 4 Des 2026, menggantikan PRD lama)

---

## 1. Project Overview
- **Objective:** GitHub Profile README yang berfokus pada visual/art. Menonjolkan identitas sebagai pembuat website, tugas, dan tools, dengan estetika *surveillance / mata*, 1-bit dithered, retro text adventure / visual novel.
- **Vibe/Atmosphere:** Gelap, misterius, 1-bit/pixelated, mata yang mengawasi.

## 2. Design & Visual Specifications
- **Color Palette (HITAM-PUTIH SAJA):**
  - Warna datar (flat) hanya `#000000` dan `#FFFFFF`. Tanpa aksen warna apa pun, termasuk merah/maroon.
  - Tekstur dithering hanya lewat pola titik 1px, hatch diagonal, dan scanlines di dalam `<defs>` tiap SVG.
  - Efek animasi (flicker, VHS roll, glow, sweep) boleh memakai opacity di atas hitam/putih, karena itu lapisan efek, bukan warna.
- **Imagery:**
  - 8 SVG animasi custom di `assets/`: `banner.svg`, `divider.svg`, `cctv_grid.svg`, `watcher.svg`, `corridor.svg`, `signal.svg`, `heartbeat.svg`, `footer.svg`.
  - Animasi murni CSS `@keyframes` di dalam SVG, tanpa JavaScript.
  - Semua panel hitam-putih, tema mata/CCTV: banner mata + REC, grid CCTV 01/02/03, deretan mata, koridor gelap, radar + stack, EKG, mata menyipit + EOF.

## 3. Content Architecture (Top to Bottom)
1. **Banner** (`banner.svg`) — mata besar + `UNICORNLITE` + REC.
2. **WHO** — teks: `unicornlite` saja. Tanpa embel-embel lain.
3. **Divider** (`divider.svg`) — mata kecil + garis sinyal.
4. **CCTV** (`cctv_grid.svg`) — 3 feed: mata, siluet, mata vertikal.
5. **DOES** — teks: `Jasa pembuatan website, tugas, dan tools digital`.
6. **Divider** (`divider.svg`).
7. **Watcher / Corridor / Signal** (`watcher.svg`, `corridor.svg`, `signal.svg`) — deretan mata, koridor + mata di pintu, radar + pill stack.
8. **STACK** — teks, bahasa pemrograman saja: TypeScript, JavaScript, Python, Dart, Rust, PHP, C++, HTML, CSS. Pill di `signal.svg` memakai label singkat yang sama (HTML, CSS, JS, TS, PYTHON, DART, RUST, PHP, C++).
9. **Divider** (`divider.svg`).
10. **Pulse** (`heartbeat.svg`) — reticle + EKG + level bar.
11. **STATS** — GitHub Streak (monokrom) + contribution graph (bomberman).
12. **Footer** (`footer.svg`) — mata menyipit + `end of file . . . the eye is still watching`.

## 4. Content Rules (Mengikat)
- **Hanya 4 isi ini:** identitas, DOES, tech stack, statistik. Jangan tambah yang lain.
- **Tech stack hanya bahasa pemrograman.** Jangan tampilkan framework, tools, atau infra (React, Astro, Supabase, Next.js, dan sejenisnya).
- **Jangan masukkan produk apa pun**, jangan sebut namanya, jangan beri link live, link showcase, atau link repo mana pun.
- **Jangan tulis nama asli, status mahasiswa, atau pendidikan.** Jangan pakai kata "joki"; pakai "pembuatan" / "jasa pembuatan".
- **Jangan buat badge sosmed** (LinkedIn, X, Portfolio, Email). Tidak ada URL valid untuk itu.

## 5. Technical Requirements
- **Format:** `README.md` menggunakan GitHub Flavored Markdown (GFM).
- **Layouting:** Gambar SVG full-width di dalam `<div align="center">`, teks section (`> WHO:`, `> DOES:`, `> STACK:`, `> STATS:`) di luar div, mengikuti pola README UAS (gambar lalu teks di bawahnya, bukan ditumpuk semua).
- **Custom Assets:** 8 file `.svg` statis + animasi CSS, hitam-putih, di `assets/`.
- **External Services:**
  - `github-readme-streak-stats` untuk streak (parameter monokrom: background hitam, semua teks putih).
  - `abozanona/pacman-contribution-graph` (mode bomberman) untuk contribution graph.
- **Automation (GitHub Actions):**
  - `.github/workflows/generate-bomberman.yml` men-generate SVG graph ke branch `output` (jalan tiap push ke `main` + cron harian). Output asli berwarna, dipaksa monokrom lewat filter `grayscale(100%)` di workflow sebelum push.
