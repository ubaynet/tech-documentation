# Problem Statement

Di era digital, User memerlukan cara yang efisien, transparan, dan mudah untuk menemukan produk, memilihnya, dan menyelesaikan pembelian secara online. Kurangnya alur transaksi yang terdefinisi dengan baik, informasi produk yang tidak jelas, atau proses pembayaran yang rumit dapat menyebabkan frustrasi User, keranjang belanja ditinggalkan, dan pada akhirnya, kerugian bisnis. Oleh karena itu, tujuan utama dari "Fitur Alur Transaksi E-commerce Lengkap" ini adalah untuk menyediakan pengalaman pembelian yang mulus dan intuitif dari awal hingga akhir.


# Solution

Solusi yang diimplementasikan adalah sebuah alur transaksi e-commerce yang terintegrasi penuh, membimbing User melalui langkah-langkah yang jelas dari penelusuran produk hingga konfirmasi pesanan. Fitur ini memastikan bahwa User dapat dengan mudah menemukan item yang diinginkan, menambahkannya ke keranjang, memberikan detail pengiriman dan pembayaran, serta menyelesaikan pembelian mereka dengan keyakinan.

### How a feature will work

Fitur ini mencakup serangkaian langkah yang berurutan, dirancang untuk memandu User melalui proses pembelian 


1. Halaman Login
   - ![Alt Text](/FLOW%20/LOGIN.png "Opsional Judul Gambar")
   - Sistem memvalidasi kredensial User (username dan password).
   - Sistem mengalihkan User yang berhasil login ke halaman inventaris.
   - Sistem menampilkan pesan kesalahan jika kredensial tidak valid.
2. Halaman Inventory Product
   - ![Alt Text](/FLOW%20/Jelajah%20Produk%20dan%20Keranjang.png "Opsional Judul Gambar")
   - User dapat melihat daftar produk yang tersedia, lengkap dengan gambar, nama, deskripsi singkat, dan harga.
   - Setiap produk memiliki button "Add to Cart" (Tambahkan ke Keranjang).
   - User dapat menambah atau menghapus item dari keranjang belanja mereka.
   - Ikon keranjang belanja di header akan menampilkan jumlah item yang ada di keranjang.
3. Halaman Keranjang Belanja ( Gambar Referensi No 2 )
   - User dapat mengklik ikon keranjang belanja untuk meninjau item yang telah mereka tambahkan.
   - Di halaman ini, User dapat melihat detail item (nama, jumlah, harga satuan).
   - User dapat menghapus item dari keranjang atau melanjutkan belanja.
   - Ada Tombol "Checkout" (Lanjutkan ke Pembayaran) untuk memulai proses pembayaran.
4. Halaman Checkout
   - ![Alt Text](/FLOW%20/Proses%20Checkout.png "Opsional Judul Gambar")
   - Setelah klik "Checkout", user akan diminta untuk memasukkan informasi pribadi: Nama Depan (First Name), Nama Belakang (Last Name), dan Kode Pos (Zip/Postal Code).
   - tersedia tombol "Cancel" untuk kembali ke keranjang dan tombol "Continue" untuk melanjutkan.
5. Halaman Konfirmasi Pembelian
![Alt Text](/FLOW%20/Penyelesaian%20Pesanan.png "Opsional Judul Gambar")
   - Di Halaman ini user mengkonfirmasi pembelian.

## Design & Functional Requirement
- Design
  - Halaman Login
  ![Alt Text](/UIUX/Login.png "Opsional Judul Gambar")
    - Di Halaman Login Pengguna Mulai dengan memasukkan username dan password untuk bisa mengakses situs E-Commerce
  - Halaman Inventory
  ![Alt Text](/UIUX/HalamanInventory.png "Opsional Judul Gambar")
    - Setelah itu masuk ke halaman Inventory dimana user dapat memilih produk yang ingin di beli.
  - Halaman Keranjang
  ![Alt Text](/UIUX/HalamanKeranjang.png "Opsional Judul Gambar")
    - Setelah Proses Pemilihan produk selesai , user bisa melihat barang yang akan di Checkout di Halaman Keranjang Belanja untuk melakukan validasi.
  - Halaman Checkout: Pengisian Informasi User
  ![Alt Text](/UIUX/HalamanCheckout1.png "Opsional Judul Gambar")
    - Setelah di rasa barang yang di beli sudah sesuai, kemudian di halaman Checkout pertama, user akan di mintai keterangan berupa Nama Depan, Nama Belakang, dan Kode POS untuk pengiriman barang.
  - Halaman Checkout: Ikhtisar Pesanan
  ![Alt Text](/UIUX/HalamanCheckout2.png "Opsional Judul Gambar")
    - Di Halaman Checkout ke dua ini user di beri tahu tentang Total Pembayaran + Pajak yang harus di tanggung.
  - Halaman Konfirmasi Pembelian
  ![Alt Text](/UIUX/HalamanKonfirmasi.png "Opsional Judul Gambar")
    - Di Halaman ini menyatakan notifikasi ke user bahwa sukses melakukan order dan barang akan di kirim sesuai alamat yang di berikan.

<br>

- Functional Requirements
    - Login dan Autentikasi
      - Sistem harus memvalidasi kredensial User (username dan password).
      - Sistem harus mengalihkan User yang berhasil login ke halaman inventaris.
      - Sistem harus menampilkan pesan kesalahan jika kredensial tidak valid.
    - Manajemen Produk
      - Sistem harus menampilkan daftar produk dengan gambar, nama, deskripsi, dan harga.
      - Sistem harus memungkinkan User untuk menambah dan menghapus produk dari keranjang belanja.
    - Manajemen Keranjang Belanja
      - Sistem harus menampilkan detail item di keranjang (nama, kuantitas, harga).
      - Sistem harus memungkinkan User untuk menghapus item dari keranjang.
    - Checkout
      - Sistem harus meminta informasi pribadi User (nama depan, nama belakang, kode pos).
      - Sistem harus memvalidasi bahwa semua bidang wajib diisi sebelum melanjutkan.
      - Sistem harus menampilkan ikhtisar pesanan, termasuk total belanja, pajak
      - Sistem harus memproses pesanan dan menampilkan halaman konfirmasi setelah pembayaran berhasil.
    - Notifikasi
      - Sistem harus menampilkan pesan konfirmasi pesanan yang jelas.


## Bussiness Logic
- ##### Manajemen Stok
- Ketika produk ditambahkan ke keranjang, stok tidak langsung dikurangi.
- Stok produk akan dikurangi dari inventaris hanya setelah pesanan berhasil diselesaikan/dibayar.
- Jika stok kurang dari jumlah yang diminta saat checkout, sistem menolak transaksi dan memberikan notifikasi yang sesuai.

- ##### Harga
- Harga item individual diambil dari data produk.
- Total harga keranjang dihitung dari jumlah dan harga setiap item.
- Pajak dihitung berdasarkan total harga item
- Total akhir adalah jumlah total item + pajak

- ##### Validasi Input Pengguna

- Semua bidang wajib di formulir checkout (nama depan, nama belakang, kode pos) harus diisi. Sistem akan mencegah kelanjutan jika ada bidang kosong.
- Format input (misalnya, kode pos harus numerik, meskipun di saucedemo tidak ada validasi format spesifik selain tidak boleh kosong) harus divalidasi.

- ##### Status Pesanan
- Pesanan akan memiliki status (misalnya, "Pending", "Processing", "Completed"). Setelah pembayaran berhasil, status berubah menjadi "Completed".
<br>
- CRUD definition
   - Create
     - Keranjang Belanja: Ketika pengguna menambahkan item, data keranjang untuk pengguna tersebut akan dibuat atau di-update.
     - Pesanan: Ketika pengguna mengklik Finish di checkout, sebuah entitas Order baru akan dibuat di sistem backend.
   - Read
     - Produk: Pengguna melihat daftar produk dari database.
     - Item Keranjang: Pengguna melihat item yang ada di keranjang mereka.
     - Detail Pesanan: Pengguna meninjau detail pesanan di halaman ikhtisar.
   - Update
     - Kuantitas Item Keranjang: Pengguna dapat memperbarui kuantitas item dalam keranjang mereka.
     - Stok Produk: Inventaris stok di-update (dikurangi) setelah pesanan berhasil.
   - Delete
     - Item Keranjang: Pengguna dapat "menghapus" item dari keranjang belanja mereka.
     - Keranjang Belanja: Keranjang belanja akan dikosongkan setelah pesanan selesai.

- Potential edge cases
  - Pengguna memasukkan karakter yang tidak valid (misalnya, huruf di bidang Kode Pos) atau membiarkan bidang wajib kosong pada formulir checkout.
    - Solusi : Gunakan atribut HTML5 (type="number" untuk angka, required untuk bidang wajib) pada input field di Halaman Checkout: Informasi Pengguna.
  - User mencoba membeli produk yang sudah habis stoknya saat mereka di halaman checkout
    - Solusi : menampilkan status Out of Stock (Habis) pada produk yang tidak tersedia dan nonaktifkan tombol "Add to Cart".

# Resources
- Situs Demo: Sauce Labs Demo E-commerce Site 
  ```https://www.saucedemo.com```
- Alat Rekaman Video: [EXTENSION CHROME JAM DEV](Jam.dev)
- Panduan Templat: NimbleHQ Feature Documentation Template


