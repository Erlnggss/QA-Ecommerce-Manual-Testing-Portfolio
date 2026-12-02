# TEST SCENARIOS
## E-Commerce Web Application

Application: SauceDemo
Testing Method: Black Box Testing
Testing Type: Manual Testing

| Scenario ID | Requirement ID | Module | Test Scenario | Type | Priority |
|---|---|---|---|---|---|
| TS-LOGIN-001 | RQ-001 | Login | Memastikan user berhasil login dengan credential valid | Positive | High |
| TS-LOGIN-002 | RQ-001 | Login | Memastikan login ditolak jika password salah dengan username valid | Negative | High |
| TS-LOGIN-003 | RQ-001 | Login |Memastikan login ditolak jika username salah dengan password valid | Negative | High |
| TS-LOGIN-004 | RQ-001 | Login |Memastikan login ditolak apabila tanpa input username valid | Negative | High|
| TS-LOGIN-005 | RQ-001 | Login | Memastikan login ditolak apabila tanpa input password valid | Negative | High |
| TS-LOGIN-006 | RQ-001 | Login | Memastikan login ditolak ketika user menggunakan akun yang terkunci dengan credential yang sesuai | Negative | High |
| TS-INV-001 | RQ-002 | Inventory | Memastikan halaman inventory berhasil ditampilkan setelah user login | Positive | High |
| TS-INV-002 | RQ-002 | Inventory | Memastikan seluruh produk ditampilkan sesuai daftar produk yang tersedia | Positive | High |
| TS-INV-003 | RQ-002 | Inventory | Memastikan setiap produk menampilkan nama dan harga yang sesuai | Positive | High |
| TS-INV-004 | RQ-002 | Inventory | Memastikan gambar setiap produk ditampilkan dengan benar dan sesuai dengan produk terkait | Positive | Medium |
| TS-INV-005 | RQ-002 | Inventory | Memastikan halaman detail menampilkan informasi sesuai produk yang dipilih dari inventory | Positive | Medium |
| TS-SORT-001 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan nama secara ascending (A–Z) ketika user memilih opsi Name (A to Z) | Positive | Medium | 
| TS-SORT-002 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan nama secara descending (Z–A) ketika user memilih opsi Name (Z to A) | Positive | Medium |
| TS-SORT-003 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan harga dari terendah ke tertinggi ketika user memilih Price (low to high) | Positive | High |
| TS-SORT-004 | RQ-003 | Sorting | Memastikan produk diurutkan berdasarkan harga dari tertinggi ke terendah ketika user memilih Price (high to low) | Positive | High |

## Requirement Traceability Matrix (RTM)

| Requirement ID | Requirement | Test Scenario IDs | Coverage Status |
|---|---|---|---|
| RQ-001 | Login | TS-LOGIN-001, TS-LOGIN-002, TS-LOGIN-003, TS-LOGIN-004, TS-LOGIN-005, TS-LOGIN-006 | Covered |
| RQ-002 | Inventory | TS-INV-001, TS-INV-002, TS-INV-003, TS-INV-004, TS-INV-005 | Covered |
| RQ-003 | Sorting | TS-SORT-001, TS-SORT-002, TS-SORT-003, TS-SORT-004 | Covered |

## Scenario Summary

- Total Test Scenarios: 16
- Positive Scenarios: 11
- Negative Scenarios: 5

Status: Complete
