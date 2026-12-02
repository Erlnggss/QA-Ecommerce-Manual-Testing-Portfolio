# TEST SCENARIOS
## Pengujian Aplikasi E-Commerce SauceDemo

### Informasi Pengujian

- Aplikasi: SauceDemo (Swag Labs)
- Metode Pengujian: Black Box Testing
- Jenis Pengujian: Manual Testing
- Tingkat Pengujian: System Testing

## 1. Daftar Test Scenario

| ID Skenario | ID Kebutuhan | Modul | Skenario Pengujian | Jenis | Prioritas |
|---|---|---|---|---|---|
| TS-LOGIN-001 | RQ-001 | Login | Memastikan pengguna berhasil login menggunakan kredensial valid | Positive | High |
| TS-LOGIN-002 | RQ-001 | Login | Memastikan login ditolak ketika password salah dan username valid | Negative | High |
| TS-LOGIN-003 | RQ-001 | Login | Memastikan login ditolak ketika username tidak valid dan password valid | Negative | High |
| TS-LOGIN-004 | RQ-001 | Login | Memastikan login ditolak ketika kolom username dikosongkan | Negative | High |
| TS-LOGIN-005 | RQ-001 | Login | Memastikan login ditolak ketika kolom password dikosongkan | Negative | High |
| TS-LOGIN-006 | RQ-001 | Login | Memastikan login ditolak ketika menggunakan akun terkunci | Negative | High |
| TS-INV-001 | RQ-002 | Inventory | Memastikan halaman Inventory ditampilkan setelah pengguna berhasil login | Positive | High |
| TS-INV-002 | RQ-002 | Inventory | Memastikan seluruh produk tersedia dan ditampilkan tanpa duplikat | Positive | High |
| TS-INV-003 | RQ-002 | Inventory | Memastikan nama dan harga setiap produk ditampilkan dengan benar | Positive | High |
| TS-INV-004 | RQ-002 | Inventory | Memastikan gambar setiap produk ditampilkan dengan benar | Positive | Medium |
| TS-INV-005 | RQ-002 | Inventory | Memastikan halaman detail menampilkan informasi produk yang dipilih | Positive | Medium |
| TS-SORT-001 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan nama A sampai Z | Positive | Medium |
| TS-SORT-002 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan nama Z sampai A | Positive | Medium |
| TS-SORT-003 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan harga terendah ke tertinggi | Positive | High |
| TS-SORT-004 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan harga tertinggi ke terendah | Positive | High |

## 2. Requirement Traceability Matrix (RTM)

| ID Kebutuhan | Kebutuhan | ID Skenario | Status Cakupan |
|---|---|---|---|
| RQ-001 | Fitur Login | TS-LOGIN-001 sampai TS-LOGIN-006 | Covered |
| RQ-002 | Fitur Inventory | TS-INV-001 sampai TS-INV-005 | Covered |
| RQ-003 | Fitur Sorting | TS-SORT-001 sampai TS-SORT-004 | Covered |

## 3. Ringkasan Test Scenario

| Keterangan | Jumlah |
|---|---:|
| Total Test Scenario | 15 |
| Positive Scenario | 10 |
| Negative Scenario | 5 |
| Total Requirement | 3 |
| Requirement Terpenuhi Cakupannya | 3 |

## 4. Kesimpulan

Sebanyak 15 Test Scenario telah disusun untuk menguji tiga modul utama aplikasi SauceDemo, yaitu Login, Inventory, dan Sorting.

Seluruh kebutuhan pengujian telah memiliki skenario yang sesuai dan tercatat dalam Requirement Traceability Matrix.

Status penyusunan Test Scenario: **Complete**.
