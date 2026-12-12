# Buku Tamu Kampus

## Identitas
Nama dan NIM: Daffa Alfany (A12.2025.07368)
Mata kuliah: Pemrograman Web Dasar (A12.76305)
Tema: Buku Tamu

## Tujuan dan batas
Aplikasi menerima tiga input (nama, email, pesan) dan menampilkan respons.
Belum menyimpan data secara permanen dan belum mengirim email.

Status per minggu 9: form HTML sudah dibuat. Penerima `proses.php` belum
dibuat, jadi kiriman form yang valid masih bisa menghasilkan 404.
Penerima dibuat mulai minggu 10.

## Cara menjalankan
Kebutuhan: XAMPP (Apache), PHP 8.x. MySQL tidak diperlukan.
Folder: `htdocs/buku-tamu`
URL: http://localhost/buku-tamu/index.php

## Struktur berkas
| Berkas | Fungsi |
|---|---|
| `index.php` | Form tiga kolom: nama, email, pesan |
| `style.css` | Tampilan form (berdasarkan CSS rujukan modul, dengan sedikit tambahan) |
| `README.md` | Cara menjalankan dan catatan hasil uji |

## Atribut form (minggu 9)
| Kolom | label for / id | name | Aturan browser |
|---|---|---|---|
| Nama | nama | nama | `type="text"`, `required`, `maxlength="80"` |
| Email | email | email | `type="email"`, `required`, `maxlength="120"` |
| Pesan | pesan | pesan | `textarea`, `required`, `maxlength="500"` |

Form: `action="proses.php"`, `method="post"`.

## Hasil uji aktual minggu 9
Data uji: nama Daffa, email daffa@example.com, pesan Halo kampus.
Browser yang dipakai: Google Chrome 158 (Windows 11), XAMPP Apache 2.4.71, PHP 8.5.13. Diuji 12 Desember 2026.

| ID uji | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W9-01 | Nama kosong; email dan pesan valid; tekan Kirim | Browser menahan submit dan memberi petunjuk pada nama | Browser menahan submit, tetap di index.php, muncul peringatan "Please fill out this field." pada kolom Nama | L |
| W9-02 | Nama dan pesan diisi; email `daffa`; tekan Kirim | Browser menahan submit karena format email | Browser menahan submit, muncul "Please include an '@' in the email address. 'daffa' is missing an '@'.", kolom email bergaris merah | L |
| W9-03 | Klik label Nama, Email, lalu Pesan | Fokus pindah ke kolom masing-masing | Klik label Nama, Email, Pesan memindahkan fokus ke kolom nama, email, dan pesan | L |
| W9-04 | Tekan Tab dari awal sampai tombol Kirim | Urutan fokus nama → email → pesan → Kirim, garis fokus terlihat | Urutan Tab: nama → email → pesan → tombol Kirim; tombol Kirim mendapat garis fokus oranye (solid #b65700) | L |
| W9-05 | Ubah lebar viewport sekitar 360 px | Semua kolom muat tanpa gulir horizontal | Pada area 356 px (bingkai 360 px) scrollWidth = clientWidth = 356, tidak ada gulir horizontal; kolom selebar 300 px | L |

Bukti: `bukti/w9-01-nama-kosong.jpg`, `bukti/w9-02-email-salah.jpg`, `bukti/w9-04-fokus-kirim.jpg`, `bukti/w9-05-layar-360.jpg`.

## Perbaikan
(Catat jika ada kendala: gejala, dugaan penyebab, pemeriksaan, perubahan, hasil uji ulang.)

## Luaran akhir
Tautan repository: (diisi akhir minggu 12)
Tautan video: (diisi akhir minggu 12)
