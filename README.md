# SauceDemo – Manual Testing Portfolio

## 1. Deskripsi Proyek

Proyek ini merupakan portofolio pengujian perangkat lunak pada aplikasi e-commerce SauceDemo (Swag Labs).

Pengujian dilakukan secara manual menggunakan metode Black Box Testing untuk memastikan fitur utama aplikasi berjalan sesuai dengan hasil yang diharapkan.

## 2. Informasi Proyek

| Keterangan | Detail |
|---|---|
| Nama Aplikasi | SauceDemo (Swag Labs) |
| Website | https://www.saucedemo.com/ |
| Jenis Pengujian | Manual Testing |
| Metode Pengujian | Black Box Testing |
| Tingkat Pengujian | System Testing |
| Lingkungan Pengujian | Web Browser |
| Status Pengujian | Selesai |

## 3. Tujuan Pengujian

Memastikan fitur Login, Inventory, dan Sorting berjalan sesuai dengan kebutuhan dan hasil yang diharapkan.

## 4. Cakupan Pengujian

Pengujian mencakup tiga modul utama:

### Login
- Login menggunakan kredensial valid.
- Login menggunakan password salah.
- Login menggunakan username tidak valid.
- Login dengan username kosong.
- Login dengan password kosong.
- Login menggunakan akun terkunci.

### Inventory
- Memastikan halaman Inventory tampil setelah login.
- Memastikan seluruh produk ditampilkan.
- Memverifikasi nama dan harga produk.
- Memverifikasi gambar produk.
- Memverifikasi halaman detail produk.

### Sorting
- Mengurutkan produk berdasarkan nama A sampai Z.
- Mengurutkan produk berdasarkan nama Z sampai A.
- Mengurutkan produk berdasarkan harga rendah ke tinggi.
- Mengurutkan produk berdasarkan harga tinggi ke rendah.

## 5. Ringkasan Hasil Pengujian

| Keterangan | Jumlah |
|---|---:|
| Total Test Case | 15 |
| PASS | 15 |
| FAIL | 0 |
| BLOCKED | 0 |
| NOT RUN | 0 |
| Tingkat Keberhasilan | 100% |

## 6. Tools yang Digunakan

- SauceDemo sebagai aplikasi yang diuji.
- Web Browser untuk menjalankan pengujian.
- GitHub untuk menyimpan dan menampilkan dokumentasi portofolio.

## 7. Struktur Proyek

```text
SauceDemo-Manual-Testing/
├── README.md
├── 01-Test-Plan/
│   └── Test_Plan.md
├── 02-Test-Scenarios/
│   └── Test_Scenarios.md
├── 03-Test-Cases/
│   └── Test_Cases.md
├── 04-Test-Evidence/
│   ├── Login/
│   ├── Inventory/
│   └── Sorting/
└── 05-Bug-Reports/
    └── Bug_Reports.md
```

## 8. Kesimpulan

Berdasarkan hasil pengujian, seluruh 15 Test Case berhasil dijalankan dengan status PASS.

Pengujian ini menjadi bagian dari portofolio pembelajaran dan penerapan keterampilan Manual QA Engineer, khususnya dalam penyusunan skenario pengujian, pembuatan Test Case, pelaksanaan pengujian, dan dokumentasi hasil pengujian.
