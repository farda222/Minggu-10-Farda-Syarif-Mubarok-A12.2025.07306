// Judul : Prediksi Input
// Tujuan : untuk mengetahui penggunaan name nama dan nama_lengkap
// Hasil : Pada Saat Nim Diganti nama_lengkap 


### W11-01 – Pengujian Input Data Normal

**Langkah Pengujian:**
Mengisi formulir dengan nama David, email davidkhh10@gmail.com, dan pesan "Halo, ini pengujian pertama.". Setelah itu, menekan tombol Kirim.

**Hasil Pengujian:**
Data nama, email, dan pesan berhasil diterima dan ditampilkan pada halaman hasil.

**Kesimpulan:** Berhasil. Sistem dapat menerima dan menampilkan data yang dikirim melalui formulir.

### W11-02 – Pengujian Penghapusan Spasi

**Langkah Pengujian:**
Mengisi kolom nama dengan teks "   David   " yang memiliki beberapa spasi di awal dan akhir. Kolom email diisi dengan davidkhh10@gmail.com dan pesan diisi dengan "Pengujian penghapusan spasi.". Setelah itu, menekan tombol Kirim.

**Hasil Pengujian:**
Nama berhasil ditampilkan sebagai "David" tanpa spasi di awal dan akhir.

**Kesimpulan:** Berhasil. Fungsi trim() dapat menghapus spasi di awal dan akhir input nama.

### W11-03 – Pengujian Akses Langsung

**Langkah Pengujian:**
Membuka alamat `http://localhost/PWD/minggu10/proses.php` secara langsung melalui browser tanpa mengirim data dari formulir.

**Hasil Pengujian:**
Halaman tidak menampilkan hasil pengiriman data dan menampilkan pesan `Gunakan form untuk mengirim data.`

**Kesimpulan:** Berhasil. File `proses.php` menolak akses langsung tanpa pengiriman data melalui formulir.

### W11-04 – Pengujian Ketidaksesuaian Nama Input

**Langkah Pengujian:**
Mengubah atribut `name="nama"` menjadi `name="nama_lengkap"` pada file `index.php`. Kemudian mengisi formulir dengan nama, email, dan pesan, lalu menekan tombol Kirim.

**Hasil Pengujian:**
Halaman menampilkan pesan `Periksa kembali isian` karena data nama tidak terbaca oleh file `proses.php`.

**Kesimpulan:** Berhasil. Nama atribut input pada formulir harus sesuai dengan nama yang dipanggil oleh PHP.

### W11-05 – Pengujian Tampilan Pesan HTML

**Langkah Pengujian:**
Mengisi formulir dengan nama `David`, email `davidkhh10@gmail.com`, dan pesan `<b>Halo</b>`. Kemudian menekan tombol Kirim.

**Hasil Pengujian:**
Pesan `<b>Halo</b>` berhasil ditampilkan sebagai teks biasa dan tidak membuat tulisan Halo menjadi tebal.

**Kesimpulan:** Berhasil. Input HTML ditampilkan sebagai teks dan tidak dieksekusi oleh browser.

W11-06 – Pengujian Pesan Beberapa Baris

Langkah Pengujian:
Mengisi formulir dengan nama David, email davidkhh10@gmail.com, dan pesan yang terdiri dari beberapa baris. Kemudian menekan tombol Kirim.

Hasil Pengujian:
Pesan berhasil ditampilkan dengan susunan beberapa baris sesuai dengan input yang dimasukkan.

Kesimpulan: Berhasil. Formulir dapat menerima dan menampilkan pesan yang terdiri dari beberapa baris.