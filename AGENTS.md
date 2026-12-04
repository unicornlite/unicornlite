# Repository Guidelines

This is a static GitHub Profile README repository (`unicornlite`). No application code, local build process, or test suite exists.

## Design Constraints (Crucial)
- **Aesthetic:** 1-bit monochrome, pixel art dithered (halftone/Bayer), retro text adventure / visual novel, suasana gelap dan misterius.
- **Colors:** HITAM-PUTIH SAJA. Tanpa aksen warna apa pun, termasuk merah/maroon. Grayscale dipakai hanya sebagai dithering, bukan sebagai warna.
- **Accents:** Tidak ada aksen warna. Sorotan hanya lewat kontras hitam-putih dan dithering.
- **Badges:** Jangan buat badge sosmed (LinkedIn, X, Portfolio, Email). Tidak ada URL valid untuk itu.

## Architecture & Workflows
- **Contribution Graph:** Powered by `abozanona/pacman-contribution-graph` (Bomberman mode) via `.github/workflows/generate-bomberman.yml`. SVGs are pushed to the `output` branch. Since the action's native output contains colors, it is forced to monochrome using a `sed` CSS filter injection (`grayscale(100%)`) inside the workflow before pushing.
- **Static Assets:** Custom SVGs (headers, footers, markdown heading replacements) live in `assets/`. They use raw SVG and CSS animations for glitches/CRT scanlines.
- **Editing:** Edit `README.md` and `assets/*.svg` directly.

## Agent skills

### Issue tracker
Isu di-track via GitHub Issues (`gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels
Menggunakan label standar (`needs-triage`, `needs-info`, dll). See `docs/agents/triage-labels.md`.

### Domain docs
Single-context (satu GLOSSARY.md). See `docs/agents/domain.md`.