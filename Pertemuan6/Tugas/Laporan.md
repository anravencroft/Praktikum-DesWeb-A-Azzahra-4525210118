# Laporan Tugas Praktikum Pertemuan 6: Dashboard Mahasiswa

Nama: Azzahra Navisha
NIM: 4525210118

## Cara menjalankan
Buka `index.html` di browser. Dibuat dengan HTML dan CSS. Font diambil dari Google Fonts, jadi tanpa internet dipakai font cadangan. Tombol, menu, dan pencarian belum berfungsi.

## Struktur folder
- `index.html`: struktur dashboard dan dokumentasi design system
- `css/style.css`: tampilan
- `images/`: foto profil

## Design system
| Bagian | Ketentuan |
|---|---|
| Warna | Primary `#2F4BD0`, accent `#F59E0B`, serta warna status |
| Tipografi | Sora (judul), Public Sans (isi), skala 1.25 |
| Spacing | 4, 8, 16, 24, 32, 48 px |
| Radius | 8 px (elemen dalam), 16 px (kartu) |
| Komponen | Button, form, status badge, card, tabel |

## Test case responsif
Diuji otomatis di Chromium.

| No | Lebar layar | Hasil diharapkan | Hasil aktual |
|---|---|---|---|
| TC1 | 1350 px | Sidebar 256 px, 4 kartu statistik, konten 2 kolom | Sesuai |
| TC2 | 1000 px | Sidebar 200 px, 2 kartu per baris, konten 1 kolom | Sesuai |
| TC3 | 700 px | Menu di atas, tabel menjadi daftar kartu | Sesuai |
| TC4 | 390 px | Tanpa gulir horizontal | Sesuai |
| TC5 | 320 px | Tanpa gulir horizontal | Sesuai |

## Keputusan, masalah, dan solusi
| Masalah | Solusi / keterangan |
|---|---|
| Sidebar memakan tempat di layar kecil | Menjadi menu horizontal yang bisa digeser (≤700 px) |
| Tabel sulit dibaca di mobile | Setiap baris menjadi kartu dengan label dari `data-label` |
| Warna dan ukuran perlu konsisten | Disimpan sebagai variabel CSS di `:root` |
| Pencarian dan filter semester | Belum berfungsi, memerlukan JavaScript |

## Hasil PC
### Sebelum
<img width="600" alt="Tampilan PC sebelum" src="https://github.com/user-attachments/assets/e4ec5912-962e-4655-8115-372e6f70f132" />

### Sesudah
<img width="600" alt="Tampilan PC sesudah" src="https://github.com/user-attachments/assets/c0a8ad03-2c18-4d96-8469-abec6d1c69f3" />

## Hasil Mobile
### Sebelum
<img width="260" alt="Tampilan mobile sebelum" src="https://github.com/user-attachments/assets/8cbb2afb-1167-4a04-9f90-7ef9bcfb345d" />

### Sesudah
<img width="260" alt="Tampilan mobile sesudah" src="https://github.com/user-attachments/assets/0f7bf261-8590-468a-a039-269bd3eef245" />
