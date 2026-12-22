# Tugas Praktikum Pertemuan 8: Form Pendaftaran Kursus

Nama: ____________ | NIM: ____________ | Kelas: ____________

## Cara menjalankan
Buka `index.html` di browser. Dibuat hanya dengan HTML dan CSS. Belum ada server, jadi data tidak tersimpan (form yang valid hanya memuat ulang halaman).

## Struktur folder
- `index.html`: struktur form
- `style.css`: tampilan
- `screenshots/`: hasil uji

## Kontrol yang dipakai
| Kontrol | Isian |
|---|---|
| Radio | Paket belajar (Reguler / Intensif) |
| Checkbox | Materi tambahan (opsional) dan persetujuan syarat |
| Select | Jadwal kelas |
| Textarea | Motivasi ikut kursus |
| Upload | Bukti pembayaran (`accept` dan `enctype="multipart/form-data"`) |

## Tiga jenis button
| Button | Fungsi |
|---|---|
| `type="submit"` | Daftar: mengirim data form |
| `type="reset"` | Kosongkan form: mengembalikan isian ke nilai awal |
| `type="button"` | Bantuan: tombol netral tanpa aksi bawaan (baru berfungsi jika dikendalikan JavaScript) |

## Aturan validasi
| Aturan | Atribut HTML |
|---|---|
| Isian wajib diisi | `required` |
| Nama 3–50 karakter: huruf, spasi, titik, apostrof | `pattern` |
| Email berformat nama@domain.xx | `type="email"`, `pattern` |
| WhatsApp 10–13 digit diawali 08 | `pattern` |
| Motivasi minimal 20 karakter, maksimal 300 | `minlength`, `maxlength` |
| Pesan bantuan di bawah isian | CSS `:user-invalid` dan `:has()` |

## Test case validasi
Diuji otomatis di Chromium (lebar 1000 px dan 390 px). Selain isian yang diuji, data lain diisi benar, kecuali TC7.

| No | Field | Input uji | Hasil diharapkan | Hasil aktual |
|---|---|---|---|---|
| TC1 | Nama | "Bo" | Ditolak | Ditolak (format tidak sesuai) |
| TC2 | Email | "budi@contoh" | Ditolak | Ditolak (format tidak sesuai) |
| TC3 | Telepon | "12345abc" | Ditolak | Ditolak (format tidak sesuai) |
| TC4 | Motivasi | "mau belajar" (11 karakter) | Ditolak | Ditolak (kurang dari 20 karakter) |
| TC5 | Paket | Tidak dipilih | Ditolak | Ditolak (pilih salah satu) |
| TC6 | Persetujuan | Tidak dicentang | Ditolak | Ditolak (wajib dicentang) |
| TC7 | Semua | Form kosong | Ditolak | Ditolak (8 isian wajib ditandai) |
| TC8 | Upload | bukti.txt | Ditolak | **Lolos, tidak sesuai harapan** |
| TC9 | Upload | besar.png (3 MB) | Ditolak | **Lolos, tidak sesuai harapan** |
| TC10 | Semua | Data benar | Diterima | Diterima |

## Validasi yang tetap wajib di server
Validasi di browser hanya untuk kenyamanan pengguna dan mudah dilewati lewat Developer Tools atau request langsung. Karena itu server wajib memeriksa ulang:
- Semua aturan di atas: field wajib, format nama, email, telepon, dan panjang motivasi.
- Nilai paket, jadwal, dan materi harus termasuk daftar yang diizinkan.
- Tipe dan ukuran file bukti pembayaran (TC8 dan TC9 lolos di browser): periksa isi/MIME asli, ganti nama file, simpan di luar folder publik.
- Kebenaran pembayaran (nominal dan pengirim) serta ketersediaan kuota kelas, yang hanya bisa dicek server.
- Pembersihan data dari XSS dan SQL injection, token CSRF, dan penggunaan HTTPS.

## Keputusan, masalah, dan solusi
| Masalah | Solusi / keterangan |
|---|---|
| Materi JavaScript belum diajarkan | Validasi memakai atribut HTML saja |
| Pesan error perlu terlihat di screenshot | CSS `:user-invalid` dan `:has()` menampilkan teks bantuan di bawah isian |
| `accept` hanya menyaring pilihan file, ukuran tidak bisa dibatasi HTML | Belum teratasi di browser, harus dicek di server |
| Tombol `type="button"` tidak melakukan apa-apa tanpa JavaScript | Tetap dipasang untuk memenuhi 3 jenis button, fungsinya dijelaskan di tabel button |
| Layar HP sempit | Input selebar layar dan tombol ditumpuk di bawah 480 px |

## Screenshot skenario input salah
### TC1: Nama
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC1-desktop.png" width="420"> | <img src="screenshots/TC1-mobile.png" width="220"> |

### TC2: Email
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC2-desktop.png" width="420"> | <img src="screenshots/TC2-mobile.png" width="220"> |

### TC3: Telepon
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC3-desktop.png" width="420"> | <img src="screenshots/TC3-mobile.png" width="220"> |

### TC4: Motivasi
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC4-desktop.png" width="420"> | <img src="screenshots/TC4-mobile.png" width="220"> |

### TC5: Paket
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC5-desktop.png" width="420"> | <img src="screenshots/TC5-mobile.png" width="220"> |

### TC6: Persetujuan
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC6-desktop.png" width="420"> | <img src="screenshots/TC6-mobile.png" width="220"> |

### TC7: Form kosong
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC7-desktop.png" width="420"> | <img src="screenshots/TC7-mobile.png" width="220"> |

### TC8: Tipe file (lolos)
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC8-desktop.png" width="420"> | <img src="screenshots/TC8-mobile.png" width="220"> |

### TC9: Ukuran file (lolos)
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC9-desktop.png" width="420"> | <img src="screenshots/TC9-mobile.png" width="220"> |