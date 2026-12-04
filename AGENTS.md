# Repository Guidelines

This is a static GitHub Profile README repository (`unicornlite`). No application code, local build process, or test suite exists.

## Design Constraints (Crucial)
- **Aesthetic:** 1-bit manga, silent (tanpa teks), geometri 3D, motif mata, retro text adventure / visual novel, suasana gelap dan misterius.
- **Colors:** HITAM-PUTIH SAJA. Hanya `#000000` dan `#FFFFFF`. Tanpa aksen warna apa pun, termasuk merah/maroon. Tekstur hanya lewat halftone, hatch, speed lines, dan grid.
- **Accents:** Tidak ada aksen warna. Sorotan hanya lewat kontras hitam-putih dan dithering.
- **Badges:** Jangan buat badge sosmed (LinkedIn, X, Portfolio, Email). Tidak ada URL valid untuk itu.

## Architecture & Workflows
- **Static Assets:** 4 SVG manga di `assets/` (`cover.svg`, `page_01.svg`, `page_02.svg`, `page_03.svg`). Animasi murni CSS `@keyframes` di dalam SVG, tanpa JavaScript.
- **Editing:** Edit `README.md` dan `assets/*.svg` langsung.
- **Contribution graph:** Tidak dipakai lagi. Workflow generate-bomberman.yml dihapus 4 Des 2026; branch `output` dibiarkan sebagai arsip.

## Agent skills

### Issue tracker
Isu di-track via GitHub Issues (`gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels
Menggunakan label standar (`needs-triage`, `needs-info`, dll). See `docs/agents/triage-labels.md`.

### Domain docs
Single-context (satu GLOSSARY.md). See `docs/agents/domain.md`.
