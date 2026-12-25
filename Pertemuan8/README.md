# Laporan Praktikum Pertemuan 8

## Formulir Pendaftaran Relawan Sahabat Satwa

### Identitas

| Keterangan | Isi |
|---|---|
| Nama | Irvan Indra Mustofa |
| NIM | 4525210107 |
| Program studi | Teknik Informatika |
| Mata kuliah | Praktikum Desain Web |
| Kelas | A |
| Pertemuan | 8, |

### Deskripsi

Halaman pendaftaran relawan untuk kegiatan penyelamatan satwa, dibuat dengan HTML5 dan CSS3. Isinya informasi pribadi, pilihan divisi dan keahlian, motivasi, serta persetujuan komitmen.

### Cara menjalankan

Buka `index.html` di browser. Tidak perlu proses build.

### Elemen form dan validasi

| Field | Elemen HTML | Aturan |
|---|---|---|
| Nama lengkap | `input type="text"` | `required`, 3 sampai 80 karakter |
| Nomor telepon | `input type="tel"` | `required`, `08` diikuti 8 sampai 11 digit |
| Domisili | `select` | `required`, opsi awal tidak dapat dipilih |
| Divisi relawan | `input type="radio"` | Wajib pilih satu |
| Keahlian | `input type="checkbox"` | Opsional, boleh lebih dari satu |
| Motivasi | `textarea` | `required`, 20 sampai 500 karakter |
| Persetujuan | `input type="checkbox"` | `required` |

Tombol **Reset Form** mengosongkan kembali seluruh isian.

### Skenario uji input tidak valid

Isi field lain dengan data valid, lalu klik **Kirim Pendaftaran**.

| No | Field | Input uji | Hasil yang diharapkan | 
|---|---|---|---|---|
| 1 | Nama | Kosong | Ditolak (`required`) | [isi] |
| 2 | Nama | `Al` | Ditolak (`minlength`) | [isi] |
| 3 | Nomor telepon | `08123abc` | Ditolak (`pattern`) | 
| 4 | Domisili | Tidak dipilih | Ditolak (`required`) | 
| 5 | Motivasi | `Saya ingin ikut` | Ditolak (`minlength`) |

### Validasi di server

Validasi HTML5 dapat dilewati, sehingga server tetap harus memeriksa field wajib, panjang, format, dan pilihan yang diizinkan. Form ini belum menyimpan data.

### Kendala dan solusi

| Kendala | Solusi |
|---|---|
| Form panjang dan sulit diikuti | Membaginya menjadi tiga bagian bernomor |
| Nomor telepon bisa berisi huruf | Menambahkan `pattern="08[0-9]{8,11}"` |
| Motivasi bisa terlalu pendek | Menambahkan `minlength="20"` |
| Lebar form di layar kecil | Memakai `width: 92%` dan `max-width: 600px` |

### Screenshot

## Screenshot
 
### Tampilan Desktop

## ![Tampilan Desktop](images/dekstop1.png)
## ![Tampilan Desktop](images/dekstop2.png)

### Tampilan Tablet

## ![Tampilan Tablet](images/tablet.png)

### Tampilan HP

## ![Tampilan HP](images/hp1.png)
## ![Tampilan HP](images/hp2.png)

### Kesimpulan

Proyek ini menerapkan berbagai jenis input HTML, validasi HTML5, dan tata letak responsif pada formulir pendaftaran relawan.