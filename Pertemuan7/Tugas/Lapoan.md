# Laporan Tugas Praktikum Pertemuan 7: Form Registrasi Event

Nama: Azzahra Navisha 
NIM: 4525210118

## Cara menjalankan
Buka `index.html` di browser. Dibuat hanya dengan HTML dan CSS. Belum ada server, jadi data tidak tersimpan (form yang valid hanya memuat ulang halaman).

## Struktur folder
- `index.html`: struktur form
- `style.css`: tampilan
- `screenshots/`: hasil uji

## Aturan validasi
| Aturan | Atribut HTML |
|---|---|
| Wajib diisi (kecuali sesi) | `required` |
| Nama 3–50 karakter: huruf, spasi, titik, apostrof | `pattern` |
| Email berformat nama@domain.xx | `type="email"`, `pattern` |
| Telepon 10–13 digit diawali 08 | `pattern` |
| Alasan 10–200 karakter | `minlength`, `maxlength` |

## Test case validasi
Diuji otomatis di Chromium (lebar 1000 px dan 390 px). Selain isian yang diuji, data lain diisi benar, kecuali TC6.

| No | Field | Input uji | Hasil diharapkan | Hasil aktual |
|---|---|---|---|---|
| TC1 | Nama | "Bo" | Ditolak | Ditolak (format tidak sesuai) |
| TC2 | Email | "budi@contoh" | Ditolak | Ditolak (format tidak sesuai) |
| TC3 | Telepon | "12345abc" | Ditolak | Ditolak (format tidak sesuai) |
| TC4 | Alasan | "mau" | Ditolak | Ditolak (minimal 10 karakter) |
| TC5 | Tiket | Tidak dipilih | Ditolak | Ditolak (pilih salah satu) |
| TC6 | Semua | Form kosong | Ditolak | Ditolak (semua isian wajib ditandai) |
| TC7 | Upload | tugas.txt | Ditolak | **Lolos, tidak sesuai harapan** |
| TC8 | Upload | besar.png (3 MB) | Ditolak | **Lolos, tidak sesuai harapan** |
| TC9 | Semua | Data benar | Diterima | Diterima |

## Validasi yang tetap wajib di server
Semua aturan di atas, ditambah tipe dan ukuran file (TC7 dan TC8), wajib diperiksa di server, karena validasi di browser bisa dilewati dengan mengubah HTML lewat DevTools, atau mengirim request langsung.

- Cek ulang field wajib, panjang teks, format email dan telepon.
- Nilai tiket, sesi, dan sumber harus termasuk daftar yang diizinkan; sesi boleh kosong atau lebih dari satu.
- File: periksa isi/MIME asli (bukan hanya ekstensi) dan ukurannya, ganti nama file, simpan di luar folder publik, pindai malware.
- Hanya server yang bisa memastikan email belum terdaftar, kuota tiket masih ada, dan status mahasiswa benar.
- Lindungi dari XSS dan SQL injection (escape output, prepared statement), pasang token CSRF, dan gunakan HTTPS.

## Keputusan, masalah, dan solusi
| Masalah | Solusi / keterangan |
|---|---|
| Materi JavaScript belum diajarkan | `script.js` dihapus, validasi memakai atribut HTML |
| Pesan error perlu terlihat di screenshot | CSS `:user-invalid` dan `:has()` menampilkan teks bantuan di bawah isian |
| `accept` hanya menyaring pilihan file, ukuran tidak bisa dibatasi HTML | Belum teratasi di browser, harus dicek di server |
| Sulit mewajibkan minimal satu checkbox tanpa JavaScript | Sesi dibuat opsional, ditambah checkbox persetujuan yang wajib |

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

### TC4: Alasan
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC4-desktop.png" width="420"> | <img src="screenshots/TC4-mobile.png" width="220"> |

### TC5: Tiket
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC5-desktop.png" width="420"> | <img src="screenshots/TC5-mobile.png" width="220"> |

### TC6: Form kosong
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC6-desktop.png" width="420"> | <img src="screenshots/TC6-mobile.png" width="220"> |

### TC7: Tipe file (lolos)
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC7-desktop.png" width="420"> | <img src="screenshots/TC7-mobile.png" width="220"> |

### TC8: Ukuran file (lolos)
| Desktop | Mobile |
|---|---|
| <img src="screenshots/TC8-desktop.png" width="420"> | <img src="screenshots/TC8-mobile.png" width="220"> |
