# ⚔️ Petualangan Belajar 2D: Game Master (v2.5.0)

Game RPG edukasi 2D berbasis web dengan arsitektur **100% Client-Side**, mesin game terpisah dari paket soal modular (`.json`), dan antarmuka piksel bertema batu, kayu, dan alam (*Stone & Wood Nature GUI*).

[![License: MIT](https://img.shields.io/badge/License-MIT-267830.svg)](./LICENSE)
[![Version](https://img.shields.io/badge/Version-v2.5.0-e89c1c.svg)](./CHANGELOG.md)
![Platform](https://img.shields.io/badge/Platform-Web%20HTML5-4a5f94.svg)


---

## 🌐 Demo Langsung
Kunjungi dan mainkan langsung tanpa instalasi (setelah GitHub Pages diaktifkan):
- **Live Game:** [ https://haziqalamsi-lang.github.io/Game-RPG-Belajar-Kelas-7/)
- **Paket Soal Contoh:** Tersedia di folder [`paket-soal/`](./paket-soal) untuk diunggah pada layar awal game.

*(Catatan: Ganti `[NAMA-REPO]` di atas dengan nama repository GitHub yang Anda buat).*

---

## 🌟 Fitur Utama
- **10 Peta Dunia & Paket Soal Modular (`.json`):** Mendukung 10 mata pelajaran SMP Kelas VII (Bahasa Indonesia, SBDP, BAM, PPKN, PJOK, IPS, Bahasa Inggris, IPA, Matematika, dan Informatika). Paket soal dipasang sekali dan tersimpan permanen di `localStorage`.
- **4 Tipe Soal Interaktif:** Pilihan Ganda, PG Kompleks (Pilih 2 Jawaban), Menjodohkan (*Matching*), dan Benar/Salah lengkap dengan pembahasan setiap jawaban.
- **Ilustrasi SVG & Papan Coretan Built-in:** Mendukung diagram soal berbasis SVG serta papan coretan kanvas langsung di dalam jendela kuis untuk menghitung.
- **Stone & Wood Nature GUI + Ikon Pixel-Art SVG:** Seluruh antarmuka dibangun dengan bingkai batu, panel kayu, pita hijau alam, dan ikon Pixel-Art SVG `16x16` (`shape-rendering="crispEdges"`) tanpa emoji sistem di tombol UI.
- **Sistem RPG & Ekonomi Dinamis:** Kustomisasi karakter, skill **Dash** (`Shift`), **Toko Pak Budi** (8 perlengkapan dengan batas 3 item dipakai bersamaan, Kotak Kejutan, buff 2x Koin & 2x EXP), serta harga item yang meningkat seiring level.
- **Tas Petualang & Gacha Berbobot:** Kapasitas Tas dapat di-upgrade; menampung Perlengkapan, **10 Pet**, dan **8 Buku Enchant** dengan tabel peluang *Rarity* (*Common* hingga *Mythic*) dan pemasangan aura secara manual.
- **Misi, Lencana & Rapor Belajar:** Pelacakan progres per topik materi, rekor combo, dan misi berhadiah tiket/kristal/koin.
- **Sintesis Audio 0 KB:** Efek suara dan musik latar (*BGM*) dihasilkan langsung oleh Web Audio API tanpa file audio eksternal.
- **Aksesibilitas & Kontrol Ganda:** Mendukung navigasi keyboard penuh (`WASD`/Panah, `Space`/`Enter`/`E`, `Shift`, `Tab`, `Escape`), opsi jeda animasi latar, `prefers-reduced-motion`, serta D-Pad sentuh untuk HP.
- **Kedaulatan Data (Backup/Restore JSON):** Ekspor dan impor progres bermain dalam format `.json` kapan saja tanpa server/database eksternal.

---

## 🛠️ Tech Stack & Arsitektur
Game ini dibangun dengan pendekatan **Zero-Dependency, Modular Data-Driven**:
- **Frontend Core:** HTML5, Vanilla JavaScript (ES6+)
- **Rendering & Grafis:** HTML5 Canvas 2D API (peta tile, sprite karakter, partikel, dan papan coretan)
- **Styling & Design System:** CSS3 Variables (Stone Frame, Wooden Frame, Green Ribbon Banner, bevel taktil 3D)
- **Icons:** Custom 16x16 Pixel-Art SVG Icons (`shape-rendering="crispEdges"`)
- **Audio Engine:** Web Audio API (`OscillatorNode` + `GainNode`)
- **Storage:** Web Storage API (`localStorage`), JSON pack loader & save export/import

---

## 🚀 Cara Menjalankan Secara Lokal
Tidak membutuhkan Node.js, server backend, atau proses build:

1. Clone repositori ini:
   ```bash
   https://haziqalamsi-lang.github.io/Game-RPG-Belajar-Kelas-7/
