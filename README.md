# Transliterasi Aksara Lontara — Frutiger Aero Edition

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

Aplikasi web satu file (*single-file*) untuk melakukan transliterasi teks **Latin** ke **Aksara Lontara** (mendukung **Mode Normal / Bugis** dan **Mode Makassar**) dengan tampilan bernuansa **Frutiger Aero** yang responsif untuk perangkat seluler maupun desktop.

---

## ✨ Fitur Utama

- **Transliterasi Real-time & Tombol Eksekusi**: Hasil Aksara Lontara langsung diperbarui saat mengetik maupun saat menekan tombol **Transliterasi**.
- **Mode Makassar (`e → é` & Vokal Pantulan)**:
  - Tombol toggle **Mode Makassar** (`OFF` / `ON`) lengkap dengan banner status aktif di atas kotak input.
  - **Intersepsi Input Multi-Lapis** (`keydown`, `beforeinput`, `compositionend`, dan *diff-based* `input`) sehingga mengetik `e`/`E` otomatis menghasilkan `é`/`É` baik di keyboard desktop maupun keyboard virtual ponsel.
  - **Vokal Pantulan (*Echo Vowel*) Tanpa *e-pepet***: Saat aktif, tanda *e-pepet* (`ᨛ`) otomatis dihilangkan dan konsonan akhir/klaster memantulkan vokal suku kata sebelumnya (`ᨗ`, `ᨘ`, `ᨙ`, `ᨚ`, atau vokal inheren `a`).
  - Mengubah mode langsung menerjemahkan ulang teks yang sedang ada di kotak input.
- **Diakritik Baku (`e` vs `é`) pada Mode Normal**:
  - `e` = *e pepet* (`ᨛ`) — contoh: `tellu` → `ᨈᨛᨒᨘ`
  - `é` = *e taling* (`ᨙ`) — contoh: `balé` → `ᨅᨒᨙ`, `malampé` → `ᨆᨒᨇᨙ`, `élo` → `ᨕᨙᨒᨚ`
  - Dilengkapi normalisasi Unicode **NFC** sehingga huruf `É` maupun kombinasi `e` + aksen akut otomatis dikenali sebagai `é`.
- **Tombol `Sisipkan é`, `Hapus`, & Contoh Cepat Dinamis**: Menyisipkan `é` tepat di posisi kursor, membersihkan teks dengan sekali klik, serta menampilkan chip contoh kata yang otomatis menyesuaikan mode aktif (**Normal** / **Makassar**).
- **Pembersihan Konsonan Mati**: Huruf Latin yang tidak memiliki pasangan vokal atau tidak cocok dengan aturan Lontara (misalnya `n` pada `lontara` atau `t` pada `kancut`) otomatis dihilangkan.
- **Tombol Salin & Notifikasi Toast**: Tombol **Salin** berada rapi di pojok kanan atas area output dengan *padding* aman (`pt-14`) agar diakritik tidak tertutup, dilengkapi umpan balik `"Tersalin!"` dan notifikasi *toast* bergaya Aero.
- **Tema Frutiger Aero Responsif**:
  - Panel *glassmorphism* ala Windows Vista/7 dengan kilau *title bar* dan tombol gel skeuomorfik.
  - Latar langit biru cerah, efek *sun flare*, perbukitan hijau SVG, dan animasi gelembung air mengambang.
  - Menggunakan Google Font **Noto Sans Buginese** dengan `line-height: 1.9` agar diakritik Lontara tidak terpotong di layar HP maupun desktop.

---

## 🚀 Cara Menggunakan

1. **Clone repositori ini**:
   ```bash
   git clone https://github.com/rdwnnr/latin-lontara.git
   ```
2. **Buka aplikasi**:
   Masuk ke folder proyek lalu buka file `index.html` langsung di browser pilihan Anda (tidak memerlukan server lokal atau instalasi *dependency*).
3. **Pilih mode pengetikan**:
   - Biarkan **Mode Makassar** dalam posisi **`OFF`** untuk penulisan umum/Bugis (membedakan `e` pepet dan `é` taling).
   - Klik **Mode Makassar** hingga **`ON`** untuk penulisan Makassar (otomatis `e → é` dan vokal pantulan tanpa `ᨛ`).

---

## 📖 Panduan Singkat Penulisan

### 1. Mode Normal (Bugis / Umum)

| Input Latin | Aksara Lontara | Keterangan |
| :--- | :--- | :--- |
| `tellu` | `ᨈᨛᨒᨘ` | Menggunakan `e` (*pepet*) |
| `balé` | `ᨅᨒᨙ` | Menggunakan `é` (*taling*) |
| `malampé` | `ᨆᨒᨇᨙ` | Klaster `mp` + `é` (*taling*) |
| `élo` | `ᨕᨙᨒᨚ` | Vokal awal `é` (*taling*) |
| `lontara` | `ᨒᨚᨈᨑ` | Konsonan mati `n` dilewati |
| `kancut` | `ᨀᨏᨘ` | Konsonan akhir `t` dilewati |

### 2. Mode Makassar (`ON` — Vokal Pantulan Tanpa `ᨛ`)

| Input Latin | Aksara Lontara | Keterangan |
| :--- | :--- | :--- |
| `halal` | `ᨖᨒᨒ` | Pantulan vokal inheren `a`, tanpa `ᨛ` |
| `mobil` | `ᨆᨚᨅᨗᨒᨗ` | Akhiran `l` memantulkan vokal `i` (`ᨗ`) |
| `pasir` | `ᨄᨔᨗᨑᨗ` | Akhiran `r` memantulkan vokal `i` (`ᨗ`) |
| `bérés` | `ᨅᨙᨑᨙᨔᨙ` | Ketik `e` otomatis jadi `é` & memantulkan `é` (`ᨙ`) |
| `mangkasara` | `ᨆᨃᨔᨑ` | Klaster `ngk` → `ᨃ` |
| `lontara` | `ᨒᨚᨈᨑ` | Konsonan mati `n` dilewati |

---

## 🛠️ Teknologi yang Digunakan

- **HTML5 & Vanilla JavaScript** — Mesin transliterasi berbasis aturan berurutan (`left`, `hasLeft`, `right`), normalisasi Unicode **NFC**, intersepsi input multi-lapis, serta logika vokal pantulan Mode Makassar.
- **Tailwind CSS (CDN)** — Tata letak responsif *mobile-first* (1 kolom di HP, 3 kolom di desktop).
- **Google Fonts** — `Noto Sans Buginese` dan `Plus Jakarta Sans`.

---

## 👤 Pembuat

Dibuat oleh **[@rdwnnr](https://github.com/rdwnnr)**

---

## 📄 Lisensi

Proyek ini dirilis dengan lisensi **MIT** — bebas digunakan, dimodifikasi, dan dibagikan untuk keperluan belajar maupun pengembangan lebih lanjut.
