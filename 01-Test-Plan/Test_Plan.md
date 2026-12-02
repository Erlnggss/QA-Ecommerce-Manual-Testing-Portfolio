# TEST PLAN
## Pengujian Aplikasi E-Commerce SauceDemo

### 1. Informasi Proyek

| Keterangan | Detail |
|---|---|
| Nama Proyek | Pengujian Aplikasi E-Commerce |
| Aplikasi yang Diuji | SauceDemo (Swag Labs) |
| Jenis Aplikasi | Aplikasi Web |
| Jenis Pengujian | Manual Testing |
| Metode Pengujian | Black Box Testing |
| Tingkat Pengujian | System Testing |
| Peran | Junior QA Engineer |

### 2. Tujuan Pengujian

Tujuan pengujian ini adalah memastikan fitur utama aplikasi SauceDemo berjalan sesuai dengan hasil yang diharapkan.

Pengujian berfokus pada validasi fungsi Login, Inventory, dan Sorting untuk mengidentifikasi ketidaksesuaian antara hasil aktual dan hasil yang diharapkan.

### 3. Cakupan Pengujian

#### In Scope

- Login menggunakan kredensial valid.
- Login menggunakan kredensial tidak valid.
- Validasi Login dengan kolom kosong.
- Login menggunakan akun terkunci.
- Tampilan halaman Inventory.
- Kelengkapan daftar produk.
- Kesesuaian nama dan harga produk.
- Tampilan gambar produk.
- Halaman detail produk.
- Pengurutan produk berdasarkan nama.
- Pengurutan produk berdasarkan harga.

#### Out of Scope

- Shopping Cart.
- Checkout.
- Order Completion.
- Backend API Testing.
- Database Testing.
- Load Testing.
- Security Penetration Testing.
- Payment Gateway Integration Testing.

### 4. Pendekatan Pengujian

Pengujian dilakukan secara manual menggunakan metode Black Box Testing.

Pendekatan pengujian meliputi:

- Functional Testing untuk memverifikasi fungsi aplikasi.
- Positive Testing untuk menguji masukan yang valid.
- Negative Testing untuk menguji masukan yang tidak valid.
- Pemeriksaan hasil aktual dengan hasil yang diharapkan.

Test Scenario dan Test Case disusun berdasarkan tiga modul utama, yaitu Login, Inventory, dan Sorting.

### 5. Lingkungan Pengujian

| Keterangan | Detail |
|---|---|
| Aplikasi | SauceDemo |
| URL | https://www.saucedemo.com/ |
| Platform | Web Browser |
| Browser | Microsoft Edge |
| Sistem Operasi | Windows |
| Jenis Pengujian | Manual Testing |

### 6. Kriteria Memulai Pengujian

Pengujian dapat dimulai apabila:

- Aplikasi dapat diakses.
- Lingkungan pengujian tersedia.
- Skenario dan kasus pengujian telah disiapkan.
- Kredensial pengujian tersedia.
- Fitur yang menjadi cakupan pengujian dapat diakses.

### 7. Kriteria Menyelesaikan Pengujian

Pengujian dapat dinyatakan selesai apabila:

- Seluruh Test Case yang direncanakan telah dijalankan.
- Hasil aktual telah dicatat.
- Status setiap Test Case telah ditentukan.
- Bukti pengujian telah disimpan.
- Ringkasan hasil pengujian telah dibuat.
- Temuan bug telah didokumentasikan apabila ditemukan.

### 8. Identifikasi Risiko

| Risiko | Dampak | Penanganan |
|---|---|---|
| Aplikasi tidak dapat diakses | Pengujian tertunda | Coba akses kembali dan catat kendala |
| Akun pengujian bermasalah | Pengujian Login terganggu | Periksa kredensial pengujian |
| Hasil pengujian tidak terdokumentasi | Bukti pengujian tidak lengkap | Simpan screenshot saat pengujian |
| Perubahan aplikasi selama pengujian | Hasil dapat berbeda | Lakukan pengujian ulang jika diperlukan |
| Skenario pengujian tidak mencakup seluruh fungsi dalam cakupan | Potensi bug tidak terdeteksi | Tinjau kembali Test Scenario dan Test Case |

### 9. Hasil yang Dihasilkan

Dokumen yang dihasilkan dari proyek pengujian ini:

- Test Plan.
- Test Scenarios.
- Test Cases.
- Requirement Traceability Matrix.
- Test Execution Report.
- Bug Reports.
- Test Summary Report.
- Test Evidence.

### 10. Kesimpulan

Rencana pengujian ini menjadi pedoman pelaksanaan pengujian aplikasi SauceDemo dengan cakupan modul Login, Inventory, dan Sorting.

Pengujian dilakukan secara manual menggunakan metode Black Box Testing untuk memverifikasi fungsi aplikasi berdasarkan hasil yang diharapkan.

**Project Status: Completed**
