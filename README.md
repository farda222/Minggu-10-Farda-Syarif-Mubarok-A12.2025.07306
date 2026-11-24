# Praktikum PWD - Minggu 10

## Identitas
- Nama dan NIM: Farda Syarif Mubarok (A12.2025.07306)
- Mata kuliah: Pemrograman Web Dasar
- Proyek: Buku Tamu Kampus

## Isi folder
- `index.php` - form nama, email, dan pesan.
- `style.css` - tampilan form dan respons.
- `latihan.php` - latihan variabel, `echo`, dan percabangan `if`.
- `proses.php` - menerima data melalui POST dan menampilkan respons.
- `cek-lingkungan.php` - memeriksa versi PHP dan ketersediaan `mbstring`.

## Cara menjalankan di Windows dengan XAMPP
1. Ekstrak folder `minggu10` ke `C:\xampp\htdocs\`.
2. Buka XAMPP Control Panel, lalu klik **Start** pada Apache. MySQL tidak diperlukan.
3. Buka form: `http://localhost/minggu10/index.php`.
4. Buka latihan PHP: `http://localhost/minggu10/latihan.php`.
5. Periksa lingkungan: `http://localhost/minggu10/cek-lingkungan.php`.

Jika Apache memakai port selain 80, sesuaikan URL, misalnya `http://localhost:8080/minggu10/index.php`.

## Data contoh
- Nama: `Rani`
- Email: `rani@example.com`
- Pesan: `Halo kampus`

## Praktik subbab 10.2
Ubah nilai pada bagian atas `latihan.php`, simpan, lalu muat ulang halaman untuk setiap percobaan.

| ID | Perubahan sementara | Hasil yang diharapkan |
|---|---|---|
| W10-01 | `$jumlah = 1`, `$status = "aktif"` | Jumlah pesan: 1; Form siap. |
| W10-02 | Ubah `$jumlah = 3` | Jumlah pesan: 3; Form siap. |
| W10-03 | Dengan jumlah 3, ubah `$status = "tutup"` | Jumlah pesan: 3; Form ditutup. |

Setelah ketiga percobaan, pulihkan nilai awal menjadi `$jumlah = 1` dan `$status = "aktif"`. File di ZIP ini sudah memakai nilai awal tersebut.

## Pengujian form dan penerima
1. Isi form dengan data contoh, lalu tekan **Kirim**. Respons harus menampilkan nama, email, dan pesan.
2. Coba pesan `<b>Halo</b>`. Tag harus tampil sebagai teks, bukan membuat tulisan tebal.
3. Coba pesan yang terdiri dari dua baris. Baris baru harus tetap terlihat.
4. Buka `proses.php` langsung dari address bar. Permintaan GET harus ditolak dengan status HTTP 405 dan pesan `Gunakan form untuk mengirim data.`.
5. Buka `cek-lingkungan.php`. Catat versi PHP dan apakah `mbstring` tersedia.

## Batas proyek
Data hanya ditampilkan pada halaman respons. Proyek ini belum memakai database, belum menyimpan data secara permanen, dan tidak mengirim email.

## Hasil pengujian aktual
Isi bagian ini setelah menjalankan proyek di XAMPP. Catat ID uji, masukan, hasil yang terlihat, dan status aktual. Jangan tandai berhasil sebelum benar-benar diuji.

| ID uji | Masukan/tindakan | Hasil aktual | Status |
|---|---|---|---|
| W10-01 | Jumlah 1, status aktif | Isi setelah diuji | Belum diuji |
| W10-02 | Jumlah 3, status aktif | Isi setelah diuji | Belum diuji |
| W10-03 | Jumlah 3, status tutup | Isi setelah diuji | Belum diuji |
| POST-01 | Rani, rani@example.com, Halo kampus | Isi setelah diuji | Belum diuji |
| POST-02 | Pesan `<b>Halo</b>` | Isi setelah diuji | Belum diuji |
| GET-01 | Buka proses.php langsung | Isi setelah diuji | Belum diuji |
| ENV-01 | Buka cek-lingkungan.php | Isi setelah diuji | Belum diuji |

## Mengunggah ke GitHub
Jalankan perintah berikut dari terminal yang sudah berada di folder repository tugas minggu 10. Jika repository sudah memiliki remote, jangan menambahkan remote baru.

```bash
git status
git add index.php style.css latihan.php proses.php cek-lingkungan.php README.md
git commit -m "feat: kerjakan praktikum PWD minggu 10"
git push
```
