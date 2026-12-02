# Test Execution – SauceDemo

## 1. Informasi Pengujian

| Keterangan | Detail |
|---|---|
| Aplikasi | SauceDemo (Swag Labs) |
| Website | https://www.saucedemo.com/ |
| Jenis Pengujian | Manual Testing |
| Metode Pengujian | Black Box Testing |
| Tingkat Pengujian | System Testing |
| Lingkungan Pengujian | Web Browser |
| Sistem Operasi | Windows |
| Browser | Microsoft Edge |
| Tanggal Pengujian | Isi dengan tanggal pengujian sebenarnya |
| Pelaksana Pengujian | Isi dengan nama Anda |

## 2. Hasil Pelaksanaan Pengujian

### Modul Login

| ID Test Case | Hasil Pengujian | Status | Bukti Pengujian |
|---|---|---|---|
| TC-LOGIN-001 | Login menggunakan kredensial valid berhasil | PASS | [EV-LOGIN-001](../07-Evidence/Login/EV-LOGIN-001.png) |
| TC-LOGIN-002 | Login dengan password salah ditolak | PASS | [EV-LOGIN-002](../07-Evidence/Login/EV-LOGIN-002.png) |
| TC-LOGIN-003 | Login dengan username tidak valid ditolak | PASS | [EV-LOGIN-003](../07-Evidence/Login/EV-LOGIN-003.png) |
| TC-LOGIN-004 | Login dengan username kosong ditolak | PASS | [EV-LOGIN-004](../07-Evidence/Login/EV-LOGIN-004.png) |
| TC-LOGIN-005 | Login dengan password kosong ditolak | PASS | [EV-LOGIN-005](../07-Evidence/Login/EV-LOGIN-005.png) |
| TC-LOGIN-006 | Login menggunakan akun terkunci ditolak | PASS | [EV-LOGIN-006](../07-Evidence/Login/EV-LOGIN-006.png) |

### Modul Inventory

| ID Test Case | Hasil Pengujian | Status | Bukti Pengujian |
|---|---|---|---|
| TC-INV-001 | Halaman Inventory berhasil ditampilkan setelah login | PASS | [EV-INV-001](../07-Evidence/Inventory/EV-INV-001.png) |
| TC-INV-002 | Seluruh produk berhasil ditampilkan tanpa duplikat | PASS | [EV-INV-002](../07-Evidence/Inventory/EV-INV-002.png) |
| TC-INV-003 | Nama dan harga seluruh produk sesuai | PASS | [EV-INV-003](../07-Evidence/Inventory/EV-INV-003.png) |
| TC-INV-004 | Gambar produk ditampilkan dengan benar | PASS | [EV-INV-004](../07-Evidence/Inventory/EV-INV-004.png) |
| TC-INV-005 | Halaman detail Sauce Labs Backpack ditampilkan dengan benar | PASS | [EV-INV-005](../07-Evidence/Inventory/EV-INV-005.png) |

### Modul Sorting

| ID Test Case | Hasil Pengujian | Status | Bukti Pengujian |
|---|---|---|---|
| TC-SORT-001 | Produk berhasil diurutkan berdasarkan nama A sampai Z | PASS | [EV-SORT-001](../07-Evidence/Sorting/EV-SORT-001.png) |
| TC-SORT-002 | Produk berhasil diurutkan berdasarkan nama Z sampai A | PASS | [EV-SORT-002](../07-Evidence/Sorting/EV-SORT-002.png) |
| TC-SORT-003 | Produk berhasil diurutkan berdasarkan harga rendah ke tinggi | PASS | [EV-SORT-003](../07-Evidence/Sorting/EV-SORT-003.png) |
| TC-SORT-004 | Produk berhasil diurutkan berdasarkan harga tinggi ke rendah | PASS | [EV-SORT-004](../07-Evidence/Sorting/EV-SORT-004.png) |

## 3. Ringkasan Pelaksanaan Pengujian

| Keterangan | Jumlah |
|---|---:|
| Total Test Case | 15 |
| Dijalankan | 15 |
| PASS | 15 |
| FAIL | 0 |
| BLOCKED | 0 |
| NOT RUN | 0 |
| Tingkat Keberhasilan | 100% |

## 4. Kesimpulan

Berdasarkan pelaksanaan pengujian manual pada aplikasi SauceDemo, seluruh 15 Test Case berhasil dijalankan dengan status PASS.

Pengujian mencakup modul Login, Inventory, dan Sorting. Seluruh hasil aktual sesuai dengan hasil yang diharapkan.

Tidak ditemukan kegagalan pengujian selama pelaksanaan pengujian berdasarkan hasil yang dicatat.

Seluruh hasil pengujian didokumentasikan dan dilengkapi dengan bukti screenshot pada folder Test Evidence.
