# Buku Tamu Kampus

## Identitas
Nama dan NIM: Daffa Alfany (A12.2025.07368)
Mata kuliah: Pemrograman Web Dasar (A12.76305)
Tema: Buku Tamu

## Tujuan dan batas
Aplikasi menerima tiga input (nama, email, pesan) dan menampilkan respons.
Belum menyimpan data secara permanen dan belum mengirim email.

Status per minggu 11: `proses.php` menerima nama, email, dan pesan melalui
POST, menolak akses selain POST (405) dan isian bukan teks (400), merapikan
spasi tepi dengan trim, lalu menampilkan ketiganya dengan htmlspecialchars.
Validasi isi (wajib, format, panjang) belum ada; ditambahkan minggu 12.

## Cara menjalankan
Kebutuhan: XAMPP (Apache), PHP 8.x dengan ekstensi mbstring. MySQL tidak diperlukan.
Folder: `htdocs/buku-tamu`
URL: http://localhost/buku-tamu/index.php

## Struktur berkas
| Berkas | Fungsi |
|---|---|
| `index.php` | Form tiga kolom: nama, email, pesan |
| `style.css` | Tampilan form (berdasarkan CSS rujukan modul, dengan sedikit tambahan) |
| `proses.php` | Menerima POST, memeriksa metode dan bentuk data, trim, lalu menampilkan respons |
| `latihan.php` | Latihan variabel, echo, dan if minggu 10 (bukti belajar) |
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
| W11-06 | Pesan `<b>Halo</b>` | Tag terlihat sebagai teks, tidak menjadi tebal | Tampil teks <b>Halo</b> apa adanya, tidak tebal; source respons berisi &lt;b&gt;Halo&lt;/b&gt; | L |
| W11-07 | Pesan dua baris | Baris baru tetap terlihat pada respons | Pesan "Halo kampus" + Enter + "Sampai jumpa" tampil dua baris (white-space: pre-wrap) | L |
| W11-08 | Buka ulang proses.php lewat address bar | GET tetap ditolak (405) | Tampil "Gunakan form untuk mengirim data.", status 405 | L |

Pemeriksaan Network (DevTools): metode permintaan proses.php = POST, status 200;
kunci yang dikirim = nama, email, pesan (sesuai atribut name di form).

Bukti: `bukti/w11-05-respons-normal.jpg`, `bukti/w11-06-pesan-html-literal.jpg`.

## Perbaikan
(Catat jika ada kendala: gejala, dugaan penyebab, pemeriksaan, perubahan, hasil uji ulang.)

## Luaran akhir
Tautan repository: (diisi akhir minggu 12)
Tautan video: (diisi akhir minggu 12)
