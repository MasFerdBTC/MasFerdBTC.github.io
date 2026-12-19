# MASFERDBITCOIN — GENESIS ARCHIVE

Portal utama ekosistem **MASFERDBITCOIN** — antarmuka arsip digital independen bertema terminal untuk mengakses berbagai modul pembelajaran, simulasi, data, dan riset Bitcoin. Dibangun dalam satu file HTML mandiri tanpa dependensi backend eksternal (*zero external API / offline-ready*).

> **"DON'T TRUST. VERIFY."**

---

## Ekosistem Bitcoin (Urutan Prioritas)

| Prioritas | Modul | Deskripsi | Tautan |
| :--- | :--- | :--- | :--- |
| `#01` **CORE** | **Bitcoin Hub** | Panduan utama & fondasi Bitcoin | [masferdbtc.github.io/bitcoin](https://masferdbtc.github.io/bitcoin/) |
| `#02` **INTERAKTIF** | **Simulasi Bitcoin** | Eksperimen & simulasi protokol | [masferdbtc.github.io/simulasi](https://masferdbtc.github.io/simulasi/) |
| `#03` | **Data Intelligence** | Pusat data Bitcoin | [masferdbtc.github.io/data](https://masferdbtc.github.io/data/) |
| `#04` | **Bitcoin Lab** | Pusat intelijen & riset | [masferdbtc.github.io/lab](https://masferdbtc.github.io/lab/) |
| `#05` | **Bitcoin Terminal** | Pelacakan Bitcoin | [masferdbtc.github.io/terminal](https://masferdbtc.github.io/terminal/) |
| `#06` | **Bitcoin Blog** | Artikel & memahami Bitcoin | [masferdbitcoin.blogspot.com](https://masferdbitcoin.blogspot.com/) |
| `#07` | **Matrix Game** | Pengalaman interaktif Matrix | [masferdbtc.github.io/game](https://masferdbtc.github.io/game/) |

---

## Fitur Utama

- **Tata Letak Prioritas Responsif (2–3–2)**: Hierarki kartu navigasi yang menonjolkan **Bitcoin Hub** dan **Simulasi Bitcoin** sebagai akses utama, beradaptasi rapi di desktop, tablet, dan ponsel.
- **Arsip Satoshi Nakamoto (47 Catatan)**: Kumpulan pesan/parafrasa terkurasi dengan efek *decode/typing*, tombol navigasi (`Sebelumnya`, `Berikutnya`, `Acak`, `Salin`), serta **filter 7 kategori**:
  - `THE PHILOSOPHY`
  - `THE VISION`
  - `THE MONETARY SYSTEM`
  - `THE PROTOCOL`
  - `THE SECURITY`
  - `THE PRIVACY`
  - `THE NETWORK`
- **Genesis Core Modal (Block 0)**: Informasi detail Blok Genesis Bitcoin termasuk *height*, *block hash* (dengan tombol salin), pesan *coinbase* *The Times 03/Jan/2009*, *reward*, dan catatan historis.
- **Audio Engine Sintetis (Web Audio API)**: 9 profil musik prosedural tanpa file audio eksternal (`Cyberpunk`, `Synthwave`, `Genesis Ambient`, `Industrial Matrix`, `Deep Space`, `Lo-Fi After Hours`, `Orchestral Genesis`, `Glitch Techno`, dan `Jazz Noir`) lengkap dengan kontrol volume dan penyimpanan preferensi di `localStorage`.
- **Global Theme Engine (7 Tema)**: Mengubah warna aksen seluruh antarmuka dan efek Matrix secara instan (`SAGE`, `CYAN`, `BLUE`, `PURPLE`, `ORANGE`, `RED`, `WHITE`) dengan persistensi `localStorage`.
- **Visual & Ambient**: Animasi *boot sequence* (dengan tombol `SKIP INTRO`), hujan karakter Matrix (dapat diaktifkan/nonaktifkan), *star field*, *scanlines*, jam waktu nyata `WIB (UTC+7)`, dan dukungan `prefers-reduced-motion`.
- **Easter Egg**: Tombol *Unknown Signal* dan dukungan **Konami Code** (`↑ ↑ ↓ ↓ ← → ← → B A`).

---

## Pintasan Keyboard

| Pintasan | Fungsi |
| :--- | :--- |
| `←` / `→` | Pindah ke arsip sebelumnya / berikutnya |
| `C` | Salin kutipan arsip saat ini |
| `G` | Buka modal **Genesis Core** |
| `Ctrl + K` | Buka **Command Console** |
| `Esc` | Tutup modal aktif |

---

## Command Console (`Ctrl + K`)

- **Arsip & Sistem**: `help`, `next`, `prev`, `random`, `copy`, `genesis`, `music`, `stop`, `status`, `matrix`, `secret`, `about`, `clear`
- **Pintasan Ekosistem**: `bitcoin`, `simulasi`, `data`, `lab`, `terminal`, `blog`, `game`
- **Ganti Tema Cepat**: `theme <green|cyan|blue|purple|orange|red|white>`

---

## Struktur & Teknologi

- **Stack**: HTML5, CSS3 (Grid, Flexbox, CSS Custom Properties), Vanilla JavaScript, Canvas 2D, Web Audio API.
- **Single-File Architecture**: Seluruh kode UI, gaya, animasi, audio, dan data arsip berada dalam satu file `index.html`.
- **Koneksi Jaringan**: Tidak memanggil API eksternal (`NETWORK DATA: NOT CONNECTED`). Penyimpanan lokal (`localStorage`) hanya digunakan untuk tema, profil audio, dan volume.

---

## Cara Menjalankan / Deploy

1. **Lokal**: Buka langsung file `index.html` di browser modern.
2. **GitHub Pages**: Push `index.html` dan `README.md` ke branch utama repository, lalu aktifkan **Settings → Pages → Deploy from a branch**.

---

## Lisensi & Catatan

Proyek independen untuk edukasi dan arsip pengetahuan Bitcoin. Sebagian catatan dalam arsip Satoshi Nakamoto merupakan terjemahan atau parafrasa berdasarkan konteks pemikiran (bukan seluruhnya kutipan verbatim).
