# Dashboard Perpustakaan - Bootstrap 5

## Biodata

| Keterangan | Isi |
|---|---|
| Nama | [Irvan Indra Mustofa] |
| NIM | [4525210107] |
| Program Studi | [Teknik Informatika] |
| Mata Kuliah | Desain Web |
| Kelas | [A] |
| Pertemuan | 9 |

## Deskripsi

Dashboard untuk menampilkan ringkasan dan daftar buku perpustakaan, dibuat dengan HTML5, CSS3, dan Bootstrap 5.3.3 melalui CDN. Seluruh data hanya contoh.

## Fitur dan Bagian Halaman

1. **Header**: nama sistem (SIPUS Cendekia) dan tahun akademik.
2. **Sidebar**: navigasi yang tampil mulai breakpoint `lg`.
3. **Empat kartu statistik**: Total Buku, Buku Dipinjam, Anggota Aktif, dan Pustakawan.
4. **Tabel data buku**: 10 baris berisi nomor, kode, judul, penulis, kategori, status, dan aksi.
5. **Badge status**: Tersedia, Dipinjam, dan Rusak.
6. **Tombol**: Filter, Tambah Buku, dan Detail.
7. **Footer**: identitas praktikum.

## Penerapan Ketentuan

| Ketentuan | Penerapan |
|---|---|
| Bootstrap 5 CDN | CSS di `<head>`, JavaScript Bundle sebelum `</body>` |
| Grid 1, 2, 4 kolom | `col-12 col-md-6 col-lg-3` |
| Tabel minimal 10 baris | 10 data buku |
| Tabel Bootstrap | `table-striped`, `table-hover`, `table-responsive` |
| Utility classes | `d-none`, `d-lg-block`, `g-3`, `mb-0`, `align-middle`, `h-100` |

## Penjelasan Grid System

- **Container**: pembungkus konten. Proyek ini memakai `container-fluid`.
- **Row**: mengelompokkan kolom secara horizontal, dengan jarak antar kolom `g-3`.
- **Column**: membagi lebar row.
  - `col-12`: satu kartu per baris di layar kecil.
  - `col-md-6`: dua kartu per baris mulai 768px.
  - `col-lg-3`: empat kartu per baris mulai 992px.


## Cara Menjalankan

Buka `index.html` di browser dengan koneksi internet agar Bootstrap dapat dimuat.

## Masalah dan Solusi

| Masalah | Solusi |
|---|---|
| Kartu terlalu sempit di layar HP | Memakai `col-12 col-md-6 col-lg-3` |
| Tabel lebih lebar dari layar HP | Membungkus tabel dengan `table-responsive` |
| Sidebar memakan ruang di layar kecil | Menyembunyikannya dengan `d-none d-lg-block` |
| Tampilan bawaan Bootstrap terlalu umum | Menambahkan `css/style.css` setelah CDN |

## Batasan Proyek

Tombol belum berfungsi dan belum ada backend maupun database.

### Screenshot
 
### Tampilan Desktop

## ![Tampilan Desktop](images/dekstop1.png)
## ![Tampilan Desktop](images/dekstop2.png)

### Tampilan Tablet

## ![Tampilan Tablet](images/tablet.png)

### Tampilan HP

## ![Tampilan HP](images/hp1.png)
## ![Tampilan HP](images/hp22.png)
## ![Tampilan HP](images/hp33.png)