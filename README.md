# Modul Elektronika

Kumpulan modul elektronika dalam bahasa Indonesia untuk pemula. Setiap modul menjelaskan satu topik dengan alasan, gambar, dan contoh angka (bukan sekadar hafalan rumus), dilengkapi penurunan matematis dan percobaan sederhana yang bisa dicoba di breadboard.

## Daftar Modul

Modul saling berkaitan, jadi disarankan dibaca berurutan dari 01 ke 03.

| No | Modul | Isi Singkat | PDF | Sumber |
|----|-------|-------------|-----|--------|
| 01 | Galat Pengukuran Tegangan dan Arus Listrik | Mengapa alat ukur selalu menimbulkan galat (efek pembebanan, resolusi, derau) dan cara memitigasinya | [PDF](01-galat-pengukuran/galat-pengukuran.pdf) | [.tex](01-galat-pengukuran/galat-pengukuran.tex) |
| 02 | Jembatan Wheatstone | Mengukur hambatan dengan metode nol, jembatan seimbang dan tidak seimbang, penerapannya pada sensor | [PDF](02-jembatan-wheatstone/jembatan-wheatstone.pdf) | [.tex](02-jembatan-wheatstone/jembatan-wheatstone.tex) |
| 03 | Transformasi Y-Δ (Wye-Delta) | Mengganti sebagian rangkaian dengan bentuk ekivalen, termasuk untuk menyelesaikan jembatan Wheatstone tidak seimbang | [PDF](03-transformasi-wye-delta/transformasi-wye-delta.pdf) | [.tex](03-transformasi-wye-delta/transformasi-wye-delta.tex) |

## Urutan Baca

1. **Modul 01** membahas bahwa setiap pengukuran punya galat dan bagaimana mengendalikannya. Salah satu caranya, metode nol, menjadi pengantar modul berikutnya.
2. **Modul 02** memakai metode nol pada jembatan Wheatstone.
3. **Modul 03** menyelesaikan jembatan Wheatstone yang tidak seimbang secara lengkap dengan transformasi Y-Δ.

## Isi Tiap Modul

Setiap modul memiliki kerangka yang sama:

- **Pendahuluan** dan daftar istilah
- **Penjelasan konsep** beserta contoh angka
- **Penurunan matematis** rumus
- **Kegunaan** dan latar belakang singkat
- **Batasan** yang perlu diingat
- **Percobaan sederhana** lengkap dengan tabel data dan pertanyaan analisis
- **Penutup**

## Alat untuk Percobaan

Alat yang umum dipakai di semua modul: breadboard, kabel jumper, multimeter digital, sumber DC 5 V (catu daya atau pin 5V Arduino Uno), dan resistor ¼ W dengan berbagai nilai. Daftar lengkap dan nilai resistor tiap percobaan ada di bagian **Percobaan Sederhana** pada masing-masing modul.

## Struktur Repositori

```
modul-elektronika/
├── README.md
├── .gitignore
├── common/
│   └── preamble.tex              # pengaturan bersama semua modul
├── 01-galat-pengukuran/
│   ├── galat-pengukuran.tex
│   └── galat-pengukuran.pdf
├── 02-jembatan-wheatstone/
│   ├── jembatan-wheatstone.tex
│   └── jembatan-wheatstone.pdf
└── 03-transformasi-wye-delta/
    ├── transformasi-wye-delta.tex
    └── transformasi-wye-delta.pdf
```

Semua gambar rangkaian dibuat langsung dengan TikZ di dalam file `.tex`, sehingga tidak ada file gambar eksternal. Pengaturan yang sama di semua modul (paket, margin, header, footer, dan singkatan satuan) disimpan di `common/preamble.tex`.

## Cara Compile

Pasang distribusi LaTeX (TeX Live, MiKTeX, atau MacTeX), termasuk paket `babel` dengan dukungan bahasa Indonesia (`bahasa`) dan `tikz`. Masuk ke folder modul yang ingin di-compile, lalu jalankan **dua kali** agar daftar isi dan referensi silang terbentuk dengan benar:

```bash
cd 03-transformasi-wye-delta
pdflatex transformasi-wye-delta.tex
pdflatex transformasi-wye-delta.tex
```

Atau dengan `latexmk`:

```bash
latexmk -pdf transformasi-wye-delta.tex
```

Compile harus dilakukan **dari dalam folder modul**, supaya `\input{../common/preamble}` terbaca dengan benar. Tanpa instalasi lokal, repositori ini juga bisa diunggah utuh ke [Overleaf](https://www.overleaf.com/), lalu pilih file `.tex` dari folder modul sebagai *main document*.

## Berkontribusi

Koreksi, saran, dan perbaikan sangat diterima. Silakan buka *issue* atau kirim *pull request*. Bila mengubah file `.tex`, compile ulang dan sertakan PDF-nya dalam commit yang sama supaya keduanya tidak selisih.

## Penulis

Akhtar Kael, Fakultas Ilmu Komputer, Universitas Brawijaya.
