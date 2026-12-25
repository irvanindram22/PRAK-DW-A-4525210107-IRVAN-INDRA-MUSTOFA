# Form Registrasi Anggota Perpustakaan

| Keterangan | Isi |
|---|---|
| Nama | [Nama] |
| NIM | [NIM] |
| Mata kuliah | Praktikum Desain Web |
| Pertemuan | 7 |

## Deskripsi dan penerapan

Form HTML dan CSS murni berisi nama, NIM, email, jenis kelamin, program studi, genre favorit, dan upload foto. Validasi memakai `required`, `pattern`, `type="email"`, dan `accept`.

## Fitur
 
1. **Input data anggota**
   - Nama Lengkap (wajib).
   - NIM (wajib, 8-10 digit angka).
   - Email (wajib, format email).
   - Jenis Kelamin (radio button, wajib).
   - Program Studi (dropdown, wajib).
   - Genre Favorit (checkbox, opsional, boleh lebih dari satu).
   - Upload Foto (wajib, pilihan file `.jpg` atau `.png`).
 
2. **Validasi form**
   - `required` untuk field wajib.
   - `pattern="[0-9]{8,10}"` untuk NIM.
   - `type="email"` untuk format email.
   - `accept=".jpg,.png"` untuk menyaring pilihan file.
 
3. **Responsif**
   - Lebar form mengikuti layar (`width: 92%`) dengan batas `max-width: 600px`.

## Cara menjalankan

1. Pastikan `index.html` dan folder `css` berada di folder yang sama.
2. Buka `index.html` di browser.
3. Isi form, lalu klik **Daftar**.

## Masalah dan Solusi
 
| No | Masalah | Solusi |
|---|---|---|
| 1 | NIM bisa diisi huruf atau jumlah digit yang salah | Menambahkan `pattern="[0-9]{8,10}"` dan pesan bantuan lewat `title` |
| 2 | Form terlalu lebar atau sempit di ukuran layar berbeda | Memakai `width: 92%` dan `max-width: 600px` |
| 3 | File selain gambar mudah terpilih saat upload | Menambahkan `accept=".jpg,.png"` |
| 4 | Radio dan checkbox ikut melebar 100% seperti input teks | Memberi `width: auto` khusus untuk radio dan checkbox |

## Screenshot
 
### Tampilan Desktop

## ![Tampilan Desktop](images/Desktop.png)

### Tampilan Tablet

## ![Tampilan Tablet](images/tablet.png)

### Tampilan HP

## ![Tampilan HP](images/hp.png)
