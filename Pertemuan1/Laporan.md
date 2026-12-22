# Laporan Tugas 1: Halaman Profil Mahasiswa

Nama: Azzahra Navisha
NIM: 4525210118

## Cara menjalankan
Buka `Tugas1.html` di browser. Dibuat hanya dengan HTML, tanpa CSS, JavaScript, atau server.

## Struktur folder
- `Tugas1.html`: struktur dan isi halaman profil
- `readme.md`: laporan tugas
- `screenshots/`: hasil uji

## Elemen HTML yang digunakan
| Kebutuhan | Elemen / atribut |
|---|---|
| Bahasa halaman Indonesia | `lang="id"` |
| Karakter tampil dengan benar | `<meta charset="UTF-8">` |
| Lebar menyesuaikan perangkat | `<meta name="viewport">` |
| Judul tab | `<title>` |
| Hierarki judul | `<h1>`, `<h2>`, `<h3>` |
| Paragraf dan baris baru | `<p>`, `<br>` |
| Penekanan teks | `<strong>`, `<em>`, `<b>` |
| Karakter khusus | `&lt;`, `&gt;`, `&copy;` |

## Test case tampilan
Diuji otomatis di Chromium (lebar 1000 px dan 390 px).

| No | Bagian | Hal yang diuji | Hasil diharapkan | Hasil aktual |
|---|---|---|---|---|
| TC1 | Judul tab | `<title>` | "Profil Mahasiswa" | Sesuai |
| TC2 | Heading | Urutan `h1`–`h3` | Berurutan tanpa lompat tingkat | Sesuai |
| TC3 | Informasi Singkat | `<br>` | Tiga data di baris terpisah | Sesuai |
| TC4 | Karakter Khusus | `&lt;p&gt;` dan `&lt;h1&gt;` | Tampil sebagai teks `<p>` dan `<h1>` | Sesuai |
| TC5 | Hak cipta | `&copy;` | Tampil simbol © | Sesuai |
| TC6 | Layout | Lebar 1000 px dan 390 px | Tidak ada gulir horizontal | Sesuai |

## Keputusan, masalah, dan solusi
| Masalah | Solusi / keterangan |
|---|---|
| Tag `<p>` dan `<h1>` akan dibaca browser sebagai elemen | Ditulis dengan entitas `&lt;` dan `&gt;` |
| Data singkat perlu baris terpisah dalam satu paragraf | Menggunakan `<br>` |
| Halaman belum memakai CSS | Tampilan masih gaya bawaan browser; target "rapi dan responsif" bisa dilanjutkan dengan CSS |

## Screenshot hasil
| Desktop | Mobile |
|---|---|
| <img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/ffa91f05-db33-4055-a0dd-9907c63116f5" /> | <img width="390" height="700" alt="image" src="https://github.com/user-attachments/assets/9496da17-747d-449f-85db-8aeeb52e0ba1" /> |
