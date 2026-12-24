# Laporan Tugas Praktikum Pertemuan 10: Website Selaras Coffee

Nama: Azzahra Navisha
NIM: 4525210118

## Cara menjalankan
Buka `index.html` di browser (perlu internet karena Bootstrap diambil dari CDN). Halaman kontak ada di `kontak.html`. Belum ada server, jadi data form tidak tersimpan.

## Struktur folder
- `index.html`: beranda, promo, produk, dan modal ketentuan pemesanan
- `kontak.html`: form kontak
- `css/style.css`: tampilan tambahan
- `screenshots/`: hasil uji

## Komponen yang dipakai
| Komponen | Fungsi |
|---|---|
| Navbar | Menu Beranda, Produk, Kontak; diringkas menjadi tombol di layar kecil |
| Grid | Kartu produk 3 kolom di desktop, 1 kolom di HP |
| Alert | Promo Desember, bisa ditutup |
| Card | Tiga produk dengan harga |
| Modal | Ketentuan pemesanan |
| Form | Nama, Email, Pesan (textarea) |

## Jenis button
| Button | Fungsi |
|---|---|
| `type="submit"` | Kirim: mengirim data form |
| `type="button"` | Pesan Sekarang dan Detail membuka modal; tombol tutup menutup alert atau modal |

## Aturan validasi
| Aturan | Atribut HTML |
|---|---|
| Nama, Email, Pesan wajib diisi | `required` |
| Email harus berformat email | `type="email"` |

## Test case validasi
Diuji otomatis di Chromium pada lebar 1280 px (desktop) dan 390 px (mobile), dengan hasil yang sama.

| No | Field | Input uji | Hasil diharapkan | Hasil aktual |
|---|---|---|---|---|
| TC1 | Nama | Kosong | Ditolak | Ditolak (wajib diisi) |
| TC2 | Email | "budi.contoh.com" | Ditolak | Ditolak (tidak ada @) |
| TC3 | Email | "budi@contoh" | Ditolak | **Lolos, tidak sesuai harapan** |
| TC4 | Pesan | Kosong | Ditolak | Ditolak (wajib diisi) |
| TC5 | Semua | Form kosong | Ditolak | Ditolak (3 isian tidak valid) |
| TC6 | Nama, Pesan | Spasi saja | Ditolak | **Lolos, tidak sesuai harapan** |
| TC7 | Semua | Data benar | Diterima | Diterima |

## Validasi yang tetap wajib di server
Validasi browser mudah dilewati, jadi server wajib:
- Memeriksa ulang field wajib dan format email.
- Menolak isian yang hanya berisi spasi (TC6) dan membatasi panjang teks.
- Membersihkan data dari XSS dan SQL injection, memakai token CSRF dan HTTPS.

## Keputusan, masalah, dan solusi
| Masalah | Solusi / keterangan |
|---|---|
| Form digabung dengan beranda | Dipindah ke `kontak.html` |
| `action="#"` belum menyimpan data | Sementara; diganti URL backend nanti |
| Email tanpa titik domain lolos (TC3) | Belum diperbaiki; bisa ditambah `pattern` |
| Isian spasi lolos (TC6) | Belum diperbaiki; `pattern` atau pengecekan server |
| Navbar dan footer ada di dua file | Perubahan harus dilakukan di keduanya |

## Screenshot tampilan
### Beranda
Navbar, hero dengan tombol Pesan Sekarang, promo, dan awal daftar produk. Di HP, isi hero tersusun ke bawah.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/bbf973bd-4724-4d36-a3f6-f9f1781c90b7" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/2eb219fb-15b0-40d0-8b62-9446017941c3" /> |

### Beranda seluruh halaman
Tiga kartu produk berjajar di desktop dan bertumpuk di HP, lalu footer.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="1164" alt="image" src="https://github.com/user-attachments/assets/cb5f9e9b-8bc7-4172-a244-a10a212026f8" /> | <img width="390" height="2236" alt="image" src="https://github.com/user-attachments/assets/5e40c7ad-48ea-4dc2-bb3d-555ef3a42829" /> |

### Modal ketentuan
Muncul setelah Pesan Sekarang ditekan, berisi tiga ketentuan serta tombol Batal dan Saya Mengerti.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/afee1b2e-c588-4565-a447-9c25d2890e7e" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/e8fbab81-826a-4ad5-9349-57422fed214d" /> |

### Halaman kontak
Form berada di tengah pada desktop dan selebar layar di HP.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/a6ee8a95-bac6-4df1-9950-8d414ed86d23" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/2682c8b3-d16a-45fb-ab61-02d4038a170d" /> |

### Menu mobile
Tombol menu dibuka sehingga tautan Beranda, Produk, dan Kontak terlihat.

<img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/c449fc32-2ead-4e5b-a63f-1d05fb3b97c4" />

## Screenshot skenario uji
### TC1: Nama kosong
Field Nama dikosongkan, dua isian lain diisi. Browser menahan pengiriman dan menampilkan pesan wajib isi di bawah Nama.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/8e730de4-860b-4d26-a3eb-1b79d484b90c" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/caff7674-b98b-4db3-b314-c4d8daedef44" /> |

### TC2: Email tanpa @
Email diisi "budi.contoh.com". Browser menolak dan menjelaskan bahwa tanda @ tidak ada.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/b82d4a9c-ff5a-4cee-9dd0-76bb900e2821" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/6b676872-e26d-449b-a56a-622f9e826d91" /> |

### TC3: Email tanpa domain lengkap (lolos)
Email diisi "budi@contoh". Gambar diambil sebelum tombol Kirim ditekan. Tidak muncul pesan error dan data terkirim, karena `type="email"` tidak mewajibkan titik pada domain.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/4f5f5fb6-34e0-4e26-a3ef-cdcda6652804" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/ce4455db-c8aa-4773-b970-bcb4d33848f2" /> |

### TC4: Pesan kosong
Nama dan email benar, Pesan kosong. Pesan wajib isi muncul pada textarea.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/c888c6d2-997b-45fe-8a52-058eed9ea971" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/c2594838-3638-45a3-8660-fb2abcaeff32" /> |

### TC5: Form kosong
Semua isian kosong. Ketiga isian tidak valid, tetapi browser hanya menampilkan pesan pada isian pertama (Nama).

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/7080ce7e-8681-4723-804c-97e1e0fae9c6" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/d07b2fa3-d8cf-443e-a955-080b3501f6d6" /> |

### TC6: Hanya spasi (lolos)
Nama dan Pesan diisi spasi saja. Gambar diambil sebelum tombol Kirim ditekan. Data tetap terkirim karena `required` menganggap spasi sebagai isi.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/2957002b-d5d0-486e-b2e4-4192afac879e" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/a5139cca-f59a-4d2f-a9b0-9c96f2baf215" /> |

### TC7: Data benar
Semua isian benar (gambar sebelum dikirim). Form diterima dan dikirim.

| Desktop | Mobile |
|---|---|
| <img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/d003e947-bf28-4407-ad24-d4fc26426bc1" /> | <img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/25d5e51b-3ff2-45a6-9109-a4236042b932" /> |
