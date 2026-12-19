# 🌊 Transliterasi Aksara Lontara — Frutiger Aero Edition

Aplikasi web sederhana dan responsif untuk mentransliterasi teks **Latin ke Aksara Lontara** (Bugis–Makassar) dengan tampilan bernuansa **Frutiger Aero** (efek *glassmorphism*, tombol *gel skeuomorphic*, gelembung air animasi, dan perbukitan hijau).

Dibuat dalam **satu file HTML mandiri** (*single-file web app*) sehingga mudah dijalankan langsung di browser maupun di-host menggunakan GitHub Pages.

---

## ✨ Fitur Utama

- **Transliterasi Real-time & Tombol Eksekusi**: Hasil Aksara Lontara langsung diperbarui saat mengetik maupun saat menekan tombol **Transliterasi**.
- **Aturan Vokal `e` vs `é` (Diakritik Baku)**:
  - `e` = *e pepet* (**ᨛ**), contoh: `tellu` → `ᨈᨛᨒᨘ`
  - `é` = *e taling* (**ᨙ**), contoh: `balé` → `ᨅᨒᨙ`, `élo` → `ᨕᨙᨒᨚ`
  - Normalisasi Unicode (`NFC`) aktif agar input huruf kapital `É` atau *combining accent* tetap terbaca akurat.
- **Peniadaan Konsonan Mati Tanpa Vokal**: Huruf Latin tunggal yang tidak memiliki pasangan vokal atau tidak cocok dengan aturan JSON (seperti `n` di tengah *lontara* atau `t` di akhir *kancut*) otomatis dihilangkan agar tidak mencampur huruf Latin di hasil Lontara.
- **Tombol `Sisipkan é`**: Memudahkan pengetikan huruf `é` langsung di posisi kursor tanpa harus mencari di keyboard.
- **Tombol `Salin` di Dalam Kotak Hasil**: Dilengkapi umpan balik visual status *"Tersalin!"* dan padding aman agar teks Lontara tidak bertabrakan dengan tombol.
- **Responsif (HP & Desktop)**: Tampilan 1 kolom vertikal di perangkat mobile dan 3 kolom di layar desktop.
- **Tipografi Presisi**: Menggunakan Google Font **Noto Sans Buginese** untuk memastikan karakter dan diakritik Lontara tampil jelas dan tidak terpotong.

---

## 🚀 Demo & Cara Penggunaan

1. **Clone repositori ini**:
   ```bash
   git clone https://github.com/rdwnnr/transliterasi-lontara.git
   ```
2. **Buka file `index.html`** langsung di browser favorit Anda (Chrome, Firefox, Edge, Safari).
3. Ketik teks Latin pada kotak **Teks Latin**, gunakan tombol **Sisipkan é** bila perlu, lalu salin hasil dari kotak **Hasil Transliterasi Lontara** dengan tombol **Salin**.

> **Tips GitHub Pages:** Anda dapat mengaktifkan GitHub Pages di menu **Settings → Pages** pada repositori ini dengan memilih branch `main` dan folder `/ (root)` agar aplikasi bisa diakses secara online melalui `https://rdwnnr.github.io/transliterasi-lontara/`.

---

## 🛠️ Teknologi yang Digunakan

- **HTML5 & JavaScript (Vanilla)** — Logika mesin transliterasi berbasis aturan JSON (`RULES`).
- **Tailwind CSS (CDN)** — Tata letak responsif untuk perangkat HP dan desktop.
- **Custom CSS** — Tema *Frutiger Aero* (*Aero Glass*, *gel buttons*, *sun flare*, animasi gelembung 3D).
- **Google Fonts** — `Noto Sans Buginese` & `Plus Jakarta Sans`.

---

## 📝 Contoh Hasil Transliterasi

| Input Latin | Output Lontara | Keterangan |
| :--- | :--- | :--- |
| `tellu` | `ᨈᨛᨒᨘ` | Menggunakan `e` pepet (`ᨛ`) |
| `balé` | `ᨅᨒᨙ` | Menggunakan `é` taling (`ᨙ`) |
| `malampé` | `ᨆᨒᨇᨙ` | Gabungan `mp` + `é` taling |
| `élo` | `ᨕᨙᨒᨚ` | Vokal awal `é` taling |
| `lontara` | `ᨒᨚᨈᨑ` | Huruf mati `n` otomatis dihilangkan |
| `kancut` | `ᨀᨏᨘ` | Akhiran mati `t` otomatis dihilangkan |

---

## 📂 Struktur File

```text
├── index.html   # Aplikasi web lengkap (HTML, CSS Frutiger Aero, JS Engine & RULES)
└── README.md    # Dokumentasi proyek
```

---

## 👤 Pembuat

Dibuat oleh **[@rdwnnr](https://github.com/rdwnnr)**

---

## 📄 Lisensi

Proyek ini dirilis dengan lisensi **MIT**. Silakan gunakan, modifikasi, dan kembangkan lebih lanjut sesuai kebutuhan Anda.
