# Buku Tamu Kampus

## Identitas
Nama dan NIM: Daffa Alfany (A12.2025.07368)
Mata kuliah: Pemrograman Web Dasar (A12.76305)
Tema: Buku Tamu

## Tujuan dan batas
Aplikasi menerima tiga input (nama, email, pesan) dan menampilkan respons.
Belum menyimpan data secara permanen dan belum mengirim email.

Alur aplikasi: data dikirim dari browser melalui POST, diterima dan diolah
oleh PHP di server, lalu server mengirim respons kembali ke browser.
`proses.php` menolak akses selain POST (405) dan isian bukan teks (400),
merapikan spasi tepi dengan trim, memvalidasi isi di server (422 bila gagal,
dengan daftar kesalahan), dan menampilkan data yang lolos melalui
htmlspecialchars. Isian belum diisikan ulang otomatis saat kembali ke form.

## Cara menjalankan
Kebutuhan: XAMPP (Apache), PHP 8.x dengan ekstensi mbstring. MySQL tidak diperlukan.
Folder: `htdocs/buku-tamu`
URL: http://localhost/buku-tamu/index.php

## Struktur berkas
| Berkas | Fungsi |
|---|---|
| `index.php` | Form tiga kolom: nama, email, pesan |
| `style.css` | Tampilan form (berdasarkan CSS rujukan modul, dengan sedikit tambahan) |
| `proses.php` | Menerima POST, memeriksa metode dan bentuk data, trim, validasi server, lalu menampilkan respons sukses atau daftar kesalahan |
| `latihan.php` | Latihan variabel, echo, dan if minggu 10 (bukti belajar) |
| `README.md` | Cara menjalankan dan catatan hasil uji |

## Aturan input (divalidasi di server, proses.php)
| Kolom | Aturan setelah trim | Contoh gagal |
|---|---|---|
| Nama | Wajib; maksimal 80 karakter | Spasi saja; 81 huruf A |
| Email | Format valid (`FILTER_VALIDATE_EMAIL`); maksimal 120 karakter | `daffa@` |
| Pesan | Wajib; maksimal 500 karakter | Kosong; 501 huruf A |

Kode status: 405 metode bukan POST, 400 isian bukan teks, 422 aturan isi gagal,
200 kiriman lolos.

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
| W9-05 | Ubah lebar viewport sekitar 360 px | Semua kolom muat tanpa gulir horizontal | Pada lebar 360 px (area isi 358 px) scrollWidth = clientWidth = 358, tidak ada gulir horizontal; semua kolom muat | L |

Bukti: `bukti/w9-01-nama-kosong.jpg`, `bukti/w9-02-email-salah.jpg`, `bukti/w9-04-fokus-kirim.jpg`, `bukti/w9-05-layar-360.jpg`.

## Hasil uji aktual minggu 10
URL latihan: http://localhost/buku-tamu/latihan.php
Versi PHP dan mbstring (dari cek-lingkungan.php): "Versi PHP: 8.5.13, mbstring: tersedia"

| ID uji | Perubahan pada latihan.php | Prediksi | Hasil aktual | Status |
|---|---|---|---|---|
| W10-01 | `$jumlah = 1`, `$status = "aktif"` | Jumlah pesan: 1; Form siap. | Tampil "Jumlah pesan: 1" dan "Form siap." | L |
| W10-02 | `$jumlah` diubah menjadi 3 | Jumlah pesan: 3; Form siap. | Tampil "Jumlah pesan: 3" dan "Form siap." | L |
| W10-03 | `$jumlah = 3`, `$status` diubah menjadi "tutup" | Jumlah pesan: 3; Form ditutup. | Tampil "Jumlah pesan: 3" dan "Form ditutup."; source respons tidak memuat kode PHP | L |

Jejak W10-03: nilai awal `$status` adalah "tutup", sehingga perbandingan
`=== "aktif"` bernilai false dan cabang else dijalankan (Form ditutup).
Angka 3 berasal dari `$jumlah` yang dikeluarkan dengan `<?= ?>`. Setelah uji,
nilai dikembalikan ke `$jumlah = 1` dan `$status = "aktif"`.

Diagnosis ringan: titik koma pada `$jumlah = 1;` dihapus sementara.
Hasil yang terlihat: `Parse error: syntax error, unexpected variable "$status" in D:\xampp\htdocs\buku-tamu\latihan.php on line 3`, lalu titik koma dipulihkan dan halaman kembali normal (Jumlah pesan: 1; Form siap.).

| Uji alamat penerima | Harapan | Hasil aktual | Status |
|---|---|---|---|
| Isi form (Daffa, daffa@example.com, Halo kampus) lalu Kirim | Browser pindah ke proses.php dan menampilkan "Halaman penerima sudah terbuka" | URL menjadi /buku-tamu/proses.php, tampil "Halaman penerima sudah terbuka" dan "Data form belum dibaca pada tahap ini." | L |
| Klik "Kembali ke form" | Form index.php terbuka lagi | Kembali ke /buku-tamu/index.php, form tampil | L |

## Hasil uji aktual minggu 11
Nilai kunci yang dibaca PHP: `$_POST["nama"]`, `$_POST["email"]`, `$_POST["pesan"]`
(sama dengan atribut name pada index.php).

### Tahap 1: proses.php versi satu kolom (hanya nama)

| ID uji | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W11-01 | Kirim nama `Daffa`, kolom lain valid | Nama: Daffa | Tampil "Nama: Daffa" | L |
| W11-02 | Kirim nama `  Daffa  ` (spasi di depan dan belakang) | Spasi tepi hilang; Nama: Daffa | Nama dikirim "   Daffa   ", respons "Nama: Daffa" (spasi tepi hilang) | L |
| W11-03 | Buka proses.php langsung dari address bar | GET ditolak, pesan "Gunakan form untuk mengirim data.", status 405 | Tampil "Gunakan form untuk mengirim data.", status 405 | L |
| W11-04 | Ubah name `nama` menjadi `nama_lengkap` di index.php lalu kirim | Nilai nama kosong ("Nama: ") pada versi belajar | Respons "Nama: " (kosong) karena kunci yang dikirim nama_lengkap | L |

Jejak W11-02: nilai `$nama` sesudah trim = "Daffa".
Setelah W11-04, name dipulihkan menjadi `nama` dan kiriman diuji ulang:
respons kembali "Nama: Daffa".

### Tahap 2: proses.php versi tiga kolom

| ID uji | Input / tindakan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W11-05 | Daffa; daffa@example.com; pesan `Halo kampus` | Nama, email, pesan tampil sesuai isian | Judul "Data berhasil diterima", Nama: Daffa, Email: daffa@example.com, Pesan: Halo kampus, status 200 | L |
| W11-06 | Pesan `<b>Halo</b>` | Tag terlihat sebagai teks, tidak menjadi tebal | Tampil teks `<b>Halo</b>` apa adanya, tidak tebal; source respons berisi `&lt;b&gt;Halo&lt;/b&gt;` | L |
| W11-07 | Pesan dua baris | Baris baru tetap terlihat pada respons | Pesan "Halo kampus" + Enter + "Sampai jumpa" tampil dua baris (white-space: pre-wrap) | L |
| W11-08 | Buka ulang proses.php lewat address bar | GET tetap ditolak (405) | Tampil "Gunakan form untuk mengirim data.", status 405 | L |

Pemeriksaan Network (DevTools): metode permintaan proses.php = POST, status 200;
kunci yang dikirim = nama, email, pesan (sesuai atribut name di form).

Bukti: `bukti/w11-05-respons-normal.jpg`, `bukti/w11-06-pesan-html-literal.jpg`.

## Hasil uji aktual minggu 12
Pengujian server dilakukan dengan menambahkan `novalidate` sementara pada tag form
dan melepas `maxlength` sementara untuk uji panjang. Setelah selesai, `novalidate`
dihapus dan `maxlength` (80/120/500) serta `required` dipulihkan.

Prediksi sebelum menulis kode:
- Daffa, daffa@example.com, Halo kampus: sukses tanpa kesalahan.
- Nama tiga spasi, email `daffa@`, pesan Halo: dua kesalahan.
- Nama dan email valid, pesan 501 huruf A: satu kesalahan panjang pesan.

| ID uji | Input / tindakan | Harapan server | Hasil aktual | Status |
|---|---|---|---|---|
| W12-01 | Daffa; daffa@example.com; Halo kampus | Sukses, tiga nilai tampil, status 200 | "Data berhasil diterima", tiga nilai tampil, status 200 | L |
| W12-02 | Nama hanya spasi; lainnya valid | Nama ditolak; 422 | "Periksa kembali isian" dengan "Nama wajib diisi, maksimal 80 karakter.", status 422 | L |
| W12-03 | Email `daffa@`; lainnya valid | Email ditolak; 422 | "Email belum valid atau terlalu panjang.", status 422 | L |
| W12-04 | Pesan kosong/spasi; lainnya valid | Pesan ditolak; 422 | "Pesan wajib diisi, maksimal 500 karakter.", status 422 | L |
| W12-05a | Nama 80 huruf A | Lolos panjang; 200 | Nama 80 huruf A: "Data berhasil diterima", status 200 | L |
| W12-05b | Nama 81 huruf A | Ditolak; 422 | Nama 81 huruf A: "Nama wajib diisi, maksimal 80 karakter.", status 422 | L |
| W12-06a | Pesan 500 huruf A | Lolos panjang; 200 | Pesan 500 huruf A: "Data berhasil diterima", status 200 | L |
| W12-06b | Pesan 501 huruf A | Ditolak; 422 | Pesan 501 huruf A: "Pesan wajib diisi, maksimal 500 karakter.", status 422 | L |
| W12-07a | Email 120 karakter (60 a + @ + 55 b + .com) | Lolos panjang; 200 | Email 120 karakter: "Data berhasil diterima", status 200 | L |
| W12-07b | Email 121 karakter (domain 56 b) | Ditolak; 422 | Email 121 karakter: "Email belum valid atau terlalu panjang.", status 422 | L |
| W12-08 | Pesan `<b>Halo</b>` | Tag tampil literal, tidak tebal | Tampil teks `<b>Halo</b>` apa adanya, tidak ada tag b terbentuk, status 200 | L |
| W12-09 | GET langsung ke proses.php | Metode ditolak; 405 | "Gunakan form untuk mengirim data.", status 405 | L |
| 12.6 | Nama tiga spasi; email `daffa@`; pesan Halo | Dua pesan kesalahan; 422 | Dua pesan: nama wajib diisi dan email belum valid, status 422 | L |
| 12.6 (opsional) | `name="nama[]"` sementara | Berhenti, "Semua isian harus berupa teks."; 400 | "Semua isian harus berupa teks.", status 400; lalu name="nama" dipulihkan | L |

Bukti tangkapan layar: `bukti/w11-05-respons-normal.jpg` (respons sukses),
`bukti/w12-gabungan-dua-kesalahan.jpg` (daftar dua kesalahan, status 422),
`bukti/w11-06-pesan-html-literal.jpg` (pesan `<b>Halo</b>` literal).
Data batas dibuat dengan `data-uji.php` (alat bantu lokal, tidak di-commit).

Pemulihan setelah uji: `novalidate` dihapus, `maxlength` dan `required`
dipulihkan, `name="nama"` dipulihkan, lalu diuji ulang: nama kosong kembali ditahan browser ("Please fill out this
field.") dan kiriman normal Daffa kembali "Data berhasil diterima" dengan status 200.

## Perbaikan
Kendala yang ditemui selama pengerjaan:

1. Gejala: Git menampilkan peringatan "LF will be replaced by CRLF" saat stage.
   Dugaan penyebab: berkas ditulis dengan akhir baris LF, sedangkan Git di Windows
   memakai `core.autocrlf`. Pemeriksaan: isi berkas tidak berubah (diff kosong).
   Perubahan: berkas berikutnya disimpan dengan akhir baris CRLF.
   Hasil uji ulang: peringatan tidak muncul lagi pada commit berikutnya.
2. Gejala (sengaja, W10 diagnosis): Parse error di latihan.php baris 3.
   Penyebab: titik koma setelah `$jumlah = 3` dihapus. Perubahan: titik koma dipulihkan.
   Hasil uji ulang: halaman kembali menampilkan "Jumlah pesan: 1" dan "Form siap."

## Luaran akhir
- Tautan repository: https://github.com/Alfany06/buku-tamu
- Tautan video demo (2:42, Google Drive): https://drive.google.com/file/d/1rmZ5a7VowJe0XFsNLyoj-00r41ZHZWy3/view?usp=sharing
