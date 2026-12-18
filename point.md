# point.md — catatan diskusi Rainvest

## Aplikasi Rainvest (index.html + sw.js)
- Bar atas (status bar) yang tadinya ungu (#d8a0d3) diubah jadi pink (#e8559a).
  - `<meta name="theme-color" id="tc">` -> #e8559a
  - variabel `--bar` (mode terang) -> #e8559a; mode gelap tetap #1b1b1d
- Cache service worker dinaikkan: rainvest-v12 -> rainvest-v13 (supaya HP ambil file baru).
- Jika terpasang sebagai PWA: cek `theme_color` di manifest.webmanifest, samakan ke #e8559a, lalu pasang ulang/segarkan PWA.
