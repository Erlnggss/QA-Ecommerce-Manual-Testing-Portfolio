# SauceDemo – Manual Testing Portfolio

## 1. Deskripsi Proyek

Proyek ini merupakan portofolio pengujian perangkat lunak pada aplikasi e-commerce SauceDemo (Swag Labs).

Pengujian dilakukan secara manual menggunakan metode Black Box Testing untuk memverifikasi fungsi aplikasi berdasarkan hasil yang diharapkan.

## 2. Informasi Proyek

| Keterangan | Detail |
|---|---|
| Nama Aplikasi | SauceDemo (Swag Labs) |
| Website | https://www.saucedemo.com/ |
| Jenis Pengujian | Manual Testing |
| Metode Pengujian | Black Box Testing |
| Tingkat Pengujian | System Testing |
| Sistem Operasi | Windows |
| Browser | Microsoft Edge |
| Status Pengujian | Selesai |

## 3. Tujuan Pengujian

Memastikan fitur Login, Inventory, dan Sorting berjalan sesuai dengan hasil yang diharapkan.

## 4. Cakupan Pengujian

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
| Dijalankan | 15 |
| PASS | 15 |
| FAIL | 0 |
| BLOCKED | 0 |
| NOT RUN | 0 |
| Tingkat Keberhasilan | 100% |

## 6. Tools yang Digunakan

- SauceDemo sebagai aplikasi yang diuji.
- Microsoft Edge sebagai browser pengujian.
- GitHub untuk menyimpan dan menampilkan dokumentasi portofolio.

## 7. Struktur Proyek

```text
QA-Ecommerce-Manual-Testing-Portfolio/
├── README.md
├── 01-Test-Plan/
│   └── Test_Plan.md
├── 02-Test-Scenarios/
│   └── Test_Scenarios.md
├── 03-Test-Cases/
│   └── Test_Cases.md
├── 04-Bug-Reports/
│   └── Bug_Reports.md
├── 05-Test-Execution/
│   └── Test_Execution.md
├── 06-Test-Summary/
│   └── Test_Summary.md
└── 07-Evidence/
    ├── README.md
    ├── Login/
    ├── Inventory/
    └── Sorting/
```

## 8. Kesimpulan

Pengujian aplikasi SauceDemo mencakup tiga modul utama, yaitu Login, Inventory, dan Sorting, dengan total 15 Test Case.

Berdasarkan hasil pelaksanaan pengujian yang didokumentasikan, seluruh 15 Test Case memperoleh status PASS.

Proyek ini merupakan bagian dari portofolio pembelajaran dan penerapan keterampilan Manual QA Engineer, meliputi penyusunan Test Plan, Test Scenario, Test Case, pelaksanaan pengujian, dokumentasi bukti pengujian, dan pelaporan hasil.
