# Laporan Tugas: Wireframe Company Profile Arunika Studio

Nama: Azzahra Navisha
NIM: 4525210118

## Cara menjalankan
Buka `index.html` di browser. Dibuat hanya dengan HTML dan CSS. Ini wireframe low-fidelity, jadi menu dan formulir hanya berupa kotak dan tidak berfungsi.

## Struktur folder
- `index.html`: struktur wireframe desktop, mobile, dan tabel anotasi
- `style.css`: tampilan
- `screenshots/`: hasil uji

## Area wireframe
| No | Area | Fungsi | Perubahan di mobile |
|---|---|---|---|
| 1 | Header & navigasi | Identitas, navigasi, CTA | Menu menjadi ikon hamburger, CTA pindah ke hero |
| 2 | Hero | Pesan utama dan satu tombol aksi | Teks di atas, gambar di bawah, tombol lebar penuh |
| 3 | Tentang kami | Membangun kepercayaan | Foto di atas teks, 1 kolom |
| 4 | Layanan | Ringkasan 3 layanan | Kartu menjadi 1 kolom |
| 5 | Portofolio | 3 proyek unggulan | Gambar tersusun vertikal |
| 6 | Kontak | Formulir nama, email, pesan | Judul di atas formulir, isian lebar penuh |
| 7 | Footer | Alamat, tautan sosial, hak cipta | Tautan ditumpuk vertikal |

## Test case tampilan
| No | Lebar layar | Hasil diharapkan | Hasil aktual |
|---|---|---|---|
| TC1 | 1200 px | Dua frame berdampingan, tidak meluber | Sesuai |
| TC2 | 1000 px | Dua frame berdampingan, tidak meluber | Sesuai |
| TC3 | 768 px | Dua frame berdampingan, tidak meluber | **Tidak sesuai**: frame desktop menyempit (313 px) dan ada isi yang keluar dari bingkai |
| TC4 | 767 px | Frame tersusun vertikal | Sesuai |
| TC5 | 390 px | Frame tersusun vertikal, tanpa gulir horizontal | Sesuai |
| TC6 | Semua di atas | Anotasi 1–7 ada di kedua frame | Sesuai |

## Keputusan, masalah, dan solusi
| Masalah | Solusi / keterangan |
|---|---|
| Desktop dan mobile perlu dibandingkan dalam satu halaman | Dua frame disusun dengan Flexbox |
| Dua frame tidak muat di layar kecil | Media query `max-width: 767px` menyusun frame vertikal |
| Tabel anotasi bisa lebih lebar dari layar | Dibungkus `.table-wrap` dengan `overflow-x: auto` |
| Isi frame desktop meluber di sekitar 768 px | Belum diperbaiki; bisa dicoba menaikkan breakpoint, misalnya ke 1023 px |
| Label "Desktop (1200px)" bukan ukuran asli | Frame desktop mengecil mengikuti layar (sekitar 745 px pada layar 1200 px) |

## Screenshot hasil
### Desktop
<img width="1200" height="2109" alt="image" src="https://github.com/user-attachments/assets/8c8fcd1a-51cb-42bd-8bf8-fc57b9d014fe" />

### Mobile
<img width="390" height="3872" alt="image" src="https://github.com/user-attachments/assets/2e8e8117-ca3c-4f05-af00-af1df3027447" />
