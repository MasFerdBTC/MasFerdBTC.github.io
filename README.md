# MASFERDBITCOIN — GENESIS ARCHIVE

Portal utama ekosistem **MASFERDBITCOIN** — antarmuka arsip digital independen bertema terminal untuk mengakses seluruh modul analitik, *explorer*, simulasi, data historis, edukasi, dan hiburan Bitcoin. Dibangun dalam satu file HTML mandiri tanpa dependensi backend eksternal (*zero external API / offline-ready*).

> **"DON'T TRUST. VERIFY."**

---

## Ekosistem Bitcoin (Urutan Prioritas Terverifikasi)

| Prioritas | Modul | Ringkasan Fitur & Kegunaan | Tautan |
| :--- | :--- | :--- | :--- |
| `#01` **FLAGSHIP** | **Bitcoin Hub** | *Command center* 36 panel live: harga spot (USD/IDR), indikator teknikal (`SMA-7`, `EMA-12`, `BB-20`), on-chain & mining, PoW Genesis Lab, audio synth, CLI (`⌘K`), serta ekspor CSV/JSON/PDF | [masferdbtc.github.io/bitcoin](https://masferdbtc.github.io/bitcoin/) |
| `#02` **MAINNET** | **Bitcoin Terminal** | *Block explorer* jaringan mainnet live: pelacakan `Block Height`, `TXID`, alamat Bitcoin, *Halving Radar*, tabel blok terbaru, serta analitik kepadatan & *fee rate* mempool | [masferdbtc.github.io/terminal](https://masferdbtc.github.io/terminal/) |
| `#03` **SANDBOX** | **Simulasi Lab** | 12 modul simulasi lokal tanpa risiko aset nyata: `Wallet`, `UTXO Lab`, `TX Builder`, `Mempool`, `Mining`, `Blockchain`, `TX Analyzer`, `Security`, `Network`, dan `History` | [masferdbtc.github.io/simulasi](https://masferdbtc.github.io/simulasi/) |
| `#04` | **Data Observatory** | Analisis data historis 1–3 tahun (harga harian BTC/USDT, volume, distribusi return) serta fundamental jaringan (*hashrate*, *difficulty*, estimasi suplai, subsidi blok) | [masferdbtc.github.io/data](https://masferdbtc.github.io/data/) |
| `#05` | **Bitcoin Lab** | Terminal intelijen: pemantauan pasar, *Whale Watch* (`≥10 BTC`), distribusi *mining pool* 7 hari, Lightning Network, dan konverter BTC | [masferdbtc.github.io/lab](https://masferdbtc.github.io/lab/) |
| `#06` **EDUKASI** | **Bitcoin Blog** | Portal literasi dasar Bitcoin berbahasa Indonesia dari nol: panduan pemula, FAQ, kamus Bitcoin, dan arsip sejarah | [masferdbitcoin.blogspot.com](https://masferdbitcoin.blogspot.com/) |
| `#07` **HIBURAN** | **Matrix Game** | Game *arcade survival* bertema Matrix dengan *wave*, *combo*, EMP, *upgrade* kemampuan, arsip progres, dan 12 tema *Matrix Rain Packs* | [masferdbtc.github.io/game](https://masferdbtc.github.io/game/) |

---

## Fitur Utama Portal

- **Hierarki Kartu Responsif (2–3–2)**: Menonjolkan **Bitcoin Hub** dan **Bitcoin Terminal** sebagai modul utama dengan gaya *dark glassmorphism* berkontras tinggi yang beradaptasi di desktop, tablet, dan ponsel.
- **Arsip Satoshi Nakamoto (47 Catatan)**: Pesan/parafrasa terkurasi dengan efek *decode/typing*, tombol navigasi (`Sebelumnya`, `Berikutnya`, `Acak`, `Salin`), serta **filter 7 kategori** (`PHILOSOPHY`, `VISION`, `MONETARY`, `PROTOCOL`, `SECURITY`, `PRIVACY`, `NETWORK`).
- **Genesis Core Modal (Block 0)**: Detail Blok Genesis Bitcoin termasuk *height*, *block hash* (dengan tombol salin), pesan *coinbase* *The Times 03/Jan/2009*, *reward*, dan catatan historis.
- **Audio Engine Sintetis (Web Audio API)**: 9 profil musik prosedural tanpa file eksternal (`Cyberpunk`, `Synthwave`, `Genesis Ambient`, `Industrial Matrix`, `Deep Space`, `Lo-Fi After Hours`, `Orchestral Genesis`, `Glitch Techno`, `Jazz Noir`) dengan kontrol volume dan persistensi `localStorage`.
- **Global Theme Engine (7 Tema)**: Ganti warna aksen seluruh antarmuka dan efek Matrix secara instan (`SAGE`, `CYAN`, `BLUE`, `PURPLE`, `ORANGE`, `RED`, `WHITE`) dengan penyimpanan `localStorage`.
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
- **Pintasan Ekosistem**: `bitcoin`, `terminal`, `simulasi`, `data`, `lab`, `blog`, `game`
- **Ganti Tema Cepat**: `theme <green|cyan|blue|purple|orange|red|white>`

---

## Struktur & Teknologi

- **Stack**: HTML5, CSS3 (Grid, Flexbox, Backdrop Blur, Custom Properties), Vanilla JavaScript, Canvas 2D, Web Audio API.
- **Single-File Architecture**: Seluruh kode UI, gaya, animasi, audio, dan data arsip berada dalam satu file `index.html`.
- **Koneksi Jaringan**: Portal utama tidak memanggil API eksternal (`NETWORK DATA: NOT CONNECTED`). `localStorage` hanya menyimpan preferensi tema, profil audio, dan volume.

---

## Cara Menjalankan / Deploy

1. **Lokal**: Buka langsung file `index.html` di browser modern.
2. **GitHub Pages**: Push `index.html` dan `README.md` ke branch utama repository, lalu aktifkan **Settings → Pages → Deploy from a branch**.

---

## Lisensi & Catatan

Proyek independen untuk edukasi, riset, dan arsip pengetahuan Bitcoin. Sebagian catatan dalam arsip Satoshi Nakamoto merupakan terjemahan atau parafrasa berdasarkan konteks pemikiran (bukan seluruhnya kutipan verbatim).
