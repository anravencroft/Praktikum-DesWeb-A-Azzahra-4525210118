# Laporan Tugas Praktikum Pertemuan 9: Dashboard Akademik

Nama: Azzahra Navisha
NIM: 4525210118

## Cara menjalankan
Buka `index.html` di browser dengan koneksi internet (Bootstrap 5.3.8 dipasang lewat CDN).

## Fungsi container, row, dan column
| Class | Fungsi pada halaman ini |
|---|---|
| `container` | Mengatur lebar konten dan menaruhnya di tengah, dipakai di header, main, dan footer |
| `row` | Baris pembungkus 4 kartu statistik; `g-3` memberi jarak antarkolom |
| `col-12 col-md-6 col-lg-3` | Lebar tiap kartu dari total 12 kolom |

## Perubahan layout
| Perangkat | Lebar uji | Class aktif | Kartu | Tabel |
|---|---|---|---|---|
| HP | 390 px | `col-12` | 1 kolom | Digeser ke samping |
| Tablet | 768 px | `col-md-6` | 2 kolom | Muat penuh |
| Laptop | 1366 px | `col-lg-3` | 4 kolom | Muat penuh |

## Utility classes dan komponen
- Utility: `bg-primary`, `bg-light`, `text-white`, `text-secondary`, `text-center`, `py-4`, `my-5`, `mb-4`, `shadow-sm`, `h-100`.
- Komponen: card, table (`table-striped`, `table-hover`, `table-responsive`), badge, button.

## Perubahan dari contoh praktikum
- Kartu statistik menjadi 4, dengan tambahan kartu Program Studi.
- Breakpoint kartu `col-12 col-md-4` diubah menjadi `col-12 col-md-6 col-lg-3` supaya berubah 1 → 2 → 4 kolom.
- Data tabel ditambah dari 5 menjadi 10 baris, dan angka di kartu disamakan dengan isi tabel.

## Masalah dan solusi
| Masalah | Solusi |
|---|---|
| Contoh memakai 3 kartu, sehingga langsung dari 1 ke 3 kolom | Menambah breakpoint `col-md-6` dan `col-lg-3` |
| Tabel 7 kolom lebih lebar dari layar HP | `table-responsive`, sehingga hanya tabel yang bergeser, bukan seluruh halaman |
| Teks sel bisa terpotong ke baris baru dan tabel jadi berantakan | `white-space: nowrap` di `css/style.css` |

## Screenshot
### HP
<img src="screenshots/hp.png" width="260">

### Tablet
<img src="screenshots/tablet.png" width="500">

### Laptop
<img src="screenshots/laptop.png" width="800">
