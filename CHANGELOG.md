# Changelog

Format versi mengikuti [Semantic Versioning](https://semver.org/).

## [2.5.0] - 2026-12-16
### Changed
- Perombakan total GUI ke tema Stone Frame, Wooden Frame, Green Ribbon Banner, dan aksen alam.
- Penggantian ikon emoji UI dengan ikon Pixel-Art SVG 16x16 (`shape-rendering="crispEdges"`).
- Perombakan layar kustomisasi awal agar selaras dengan tema RPG kayu dan batu.
- Penyesuaian target sentuh 44px khusus perangkat mobile/layar sentuh.

## [2.4.1] - 2026-12-16
### Fixed
- Perbaikan bug hilangnya tiket/kristal saat modal Gacha ditutup di tengah animasi.
- Perbaikan async race condition saat mengunggah banyak file paket soal `.json` sekaligus.
- Penambahan navigasi keyboard (`Tab` focus trap, `Escape`, `:focus-visible`), landmark HTML semantik, dan status loading/error/empty state.

## [2.4.0] - 2026-12-15
### Added
- Penambahan 10 Pet, 8 Buku Enchant dengan animasi Gacha dan tabel peluang Rarity.
- Sistem Tas terpisah (kapasitas awal 10 slot, dapat di-upgrade; bekal konsumsi bebas slot).
- Toko Pak Budi dengan 8 perlengkapan (maksimal 3 dipakai bersamaan), Kotak Kejutan, serta buff 2x Koin dan 2x EXP.

## [2.0.0] - 2026-12-14
### Changed
- Pemisahan mesin game (`index.html`) dari data soal modular `.json` dengan penyimpanan permanen di `localStorage`.

## [1.0.0] - 2026-12-12
### Added
- Rilis awal game RPG edukasi 2D HTML5 Canvas dengan sistem kustomisasi karakter, peta eksplorasi, dan kuis interaktif.
