# Laporan Tugas Praktikum 2

Halaman web satu halaman yang berisi profil Universitas Pancasila, dibuat dengan HTML dan CSS.

Nama: Azzahra Navisha
NIM: 4525210118

## Struktur folder
```
├── Tugas1-P2.html
├── css/
│   └── style.css
└── images/
    ├── foto_up.jpg
    └── logo_up.jpg
```

## Cara menjalankan
1. Susun file sesuai struktur folder di atas.
2. Buka `Tugas1-P2.html` di browser.

## Isi halaman
| Bagian | Isi | Elemen utama |
|---|---|---|
| Header (`#beranda`) | Judul dan menu navigasi | `header`, `h1`, `nav`, `a` |
| Tentang Kampus (`#profil`) | Foto gedung, logo, dan deskripsi kampus | `section`, `img`, `p`, `strong` |
| Keahlian (`#keahlian`) | Teknik Informatika, Ilmu Hukum, Akuntansi, Farmasi | `ol`, `li` |
| Alur Pendaftaran (`#pendaftaran`) | 8 langkah pendaftaran mahasiswa baru | `dl`, `dt`, `dd` |
| Kontak (`#kontak`) | Email, website, dan tautan kembali ke atas | `ul`, `li`, `a` |

## Fitur
- Menu navigasi melompat ke bagian halaman lewat anchor (`href="#id"`).
- Tautan website dibuka di tab baru (`target="_blank"`).
- Tautan `mailto:` untuk mengirim email.
- Atribut `alt` dan `title` pada gambar.

## Penjelasan CSS
| Selector | Fungsi |
|---|---|
| `body` | Font Arial, margin 30px, latar biru muda |
| `h1`, `h2` | Warna navy; `h1` memakai font Courier dan rata tengah |
| `nav`, `nav a` | Latar putih, menu di tengah tanpa garis bawah |
| `nav a:hover` | Warna tautan berubah saat disorot kursor |
| `#kontak` | Latar biru dengan teks dan tautan putih |

## Screenshot hasil
### HP (390 px)
<img width="430" height="1888" alt="image" src="https://github.com/user-attachments/assets/3dbd80a5-5f98-4cb3-8b49-594160306457" />

### Tablet (768 px)
<img width="768" height="1305" alt="image" src="https://github.com/user-attachments/assets/a3ae3eec-6059-4dff-bbf0-7d4c5f296ca1" />

### Laptop (1366 px)
<img width="1366" height="1197" alt="image" src="https://github.com/user-attachments/assets/b89d7934-fb04-4797-b8fc-4b803757b0c6" />
