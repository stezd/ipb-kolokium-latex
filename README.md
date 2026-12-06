# ipb-kolokium-latex

> [!WARNING]
> **Templat tidak resmi.** Templat ini dibuat secara mandiri. Templat ini bukan templat resmi IPB University atau Program Studi Sarjana Ilmu Komputer IPB, dan tidak disahkan oleh keduanya. Templat resmi tetap berkas DOCX dari program studi. Bila ada perbedaan, ikuti templat DOCX dan pedoman IPB yang terbaru.

Templat LaTeX Makalah Kolokium Program Studi Sarjana Ilmu Komputer IPB. Templat ini dikonversi dari `Template Makalah Kolokium SKOM_vDes2024.docx`. Isinya masih teks panduan dan *lorem ipsum* dari templat DOCX, bukan isi makalah.

Font, sitasi, dan daftar pustaka memakai gaya yang sama dengan templat skripsi [ipb-thesis-latex](https://github.com/raihanpka/ipb-thesis-latex).

## Struktur

| Berkas | Isi |
|---|---|
| `src/main.tex` | Titik masuk; urutan bagian makalah |
| `src/config/information.tex` | Data penyaji, judul, pembimbing, jadwal, pembahas, kata kunci |
| `src/config/kolokium.sty` | Margin, font, judul bagian, caption, daftar, gaya pustaka |
| `src/sections/` | Sampul, judul dan abstrak, Pendahuluan, Tinjauan Pustaka, Metode, Daftar Pustaka |
| `src/refs/daftar-pustaka.bib` | Contoh entri dari templat DOCX (belum diverifikasi) |

## Cara memakai

1. Isi semua data di `src/config/information.tex`. Sampul, halaman judul, dan abstrak mengambil data dari berkas ini.
2. Bila hanya ada satu pembimbing, ganti `\AdaPembimbingDuatrue` dengan `\AdaPembimbingDuafalse`.
3. Ganti teks panduan di `src/sections/*.tex` dengan isi makalah.
4. Bila Tinjauan Pustaka tidak dipakai, hapus `\input{sections/tinjauan-pustaka}` di `src/main.tex`.
5. Ganti entri contoh di `src/refs/daftar-pustaka.bib`. Hapus `\nocite{*}` di `src/sections/daftar-pustaka.tex` agar hanya pustaka yang diacu yang dicetak.

## Kompilasi

Jalankan dari folder akar repositori (perlu LuaLaTeX dan Biber):

```bash
latexmk
```

Hasilnya `build/main.pdf`.

Di VS Code, tombol build dan tampilan PDF dari LaTeX Workshop bisa langsung dipakai. Ekstensi itu menjalankan latexmk dari `src/`, jadi konfigurasinya ada di `src/.latexmkrc`. Baris `% !TEX root = ../main.tex` di awal setiap berkas bagian menunjuk ke berkas root.

## Format dari templat DOCX

- A4 satu sisi; margin atas 3 cm, bawah 3 cm, kiri 4 cm, kanan 3 cm.
- Times New Roman 12 pt, spasi tunggal, inden paragraf 1 cm.
- Sampul tanpa nomor halaman dan tidak dihitung. Halaman judul adalah halaman 1 tanpa nomor. Nomor halaman berikutnya di kanan atas.
- Judul bagian 14 pt tebal di tengah; subjudul 12 pt tebal di tengah; sub-subjudul 12 pt tebal rata kiri.
- Daftar pustaka dengan inden gantung 0,5 cm.

## Lisensi

MIT, lihat [LICENSE](LICENSE). Gaya daftar pustaka dan `indonesian.lbx` diambil dari [ipb-thesis-latex](https://github.com/raihanpka/ipb-thesis-latex) (MIT). Templat DOCX, isi panduannya, dan logo IPB adalah milik IPB University. Repositori ini tidak berafiliasi resmi dengan IPB University.
