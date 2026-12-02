# Test Cases – E-Commerce Web Application

## Project Information
- Application: SauceDemo (Swag Labs)
- Website: https://www.saucedemo.com/
- Testing Type: Manual Testing
- Testing Method: Black Box Testing
- Test Level: System Testing
- Test Environment: Web Browser
- Test Status: NOT RUN

## Objective
Untuk memverifikasi bahwa fitur-fitur utama aplikasi e-commerce berfungsi sebagaimana mestinya, termasuk login, Inventory, dan penyortiran produk.

---

# 1. Login Test Cases

## TC-LOGIN-001 – Login menggunakan kredensial valid
| Field | Description |
|---|---|
| Test Case ID | TC-LOGIN-001 |
| Scenario ID | TS-LOGIN-001 |
| Module | Login |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User berada di halaman login
- Akun User aktif

### Test Data
- Username: standard_user
- Password: secret_sauce

### Test Steps
1. Buka https://www.saucedemo.com/
2. Masukkan username valid
3. Masukkan password valid
4. Klik Login.

### Expected Result
- User berhasil login.
- User diarahkan ke halaman Inventory.
- Produk yang tersedia ditampilkan.

### Actual Result
User berhasil login dan diarahkan ke halaman Inventory.
Seluruh produk ditampilkan dengan benar.

### Status
PASS

---

## TC-LOGIN-002 – Login dengan password salah

| Field | Description |
|---|---|
| Test Case ID | TC-LOGIN-002 |
| Scenario ID | TS-LOGIN-002 |
| Module | Login |
| Test Type | Negative |
| Priority | High |

### Preconditions
- User berada di halaman login.

### Test Data
- Username: standard_user
- Password: Bebebe23.

### Test Steps
1. Buka halaman login.
2. Masukkan username yang valid.
3. Masukkan password yang tidak valid (Bebebe23.).
4. Klik tombol login.

### Expected Result
- Login ditolak.
- User tetap berada di halaman login.
- Pesan error yang sesuai ditampilkan.

### Actual Result
Login ditolak setelah kata sandi yang salah dimasukkan. User tetap berada di halaman login, dan pesan Error ditampilkan.

### Status
PASS

---

## TC-LOGIN-003 – Masuk dengan Nama Username Tidak Valid

| Field | Description |
|---|---|
| Test Case ID | TC-LOGIN-003 |
| Scenario ID | TS-LOGIN-003 |
| Module | Login |
| Test Type | Negative |
| Priority | High |

### Preconditions
- User berada di halaman login.

### Test Data
- Username: Bebebe23
- Password: secret_sauce

### Test Steps
1. Buka halaman login.
2. Masukkan Username yang tidak valid.
3. Masukkan kata sandi valid.
4. Klik tombol Masuk.

### Expected Result
- Login ditolak.
- User tetap berada di halaman login.
- Pesan kesalahan yang sesuai ditampilkan.

### Actual Result
Login ditolak setelah username yang salah dimasukkan. User tetap berada di halaman login, dan pesan Error ditampilkan.

### Status
PASS

---

## TC-LOGIN-004 – Login dengan Username Kosong

| Field | Description |
|---|---|
| Test Case ID | TC-LOGIN-004 |
| Scenario ID | TS-LOGIN-004 |
| Module | Login |
| Test Type | Negative |
| Priority | High |

### Preconditions
- User berada di login.

### Test Data
- Username: kosong
- Password: secret_sauce

### Test Steps
1. Buka halaman login.
2. tidak input username(kosong).
3. Masukkan kata sandi valid.
4. Klik tombol Masuk.

### Expected Result
- Login ditolak.
- User tetap berada di halaman login.
- Pesan error yang sesuai ditampilkan.

### Actual Result
Login ditolak setelah username tidak di input (kosong). User tetap berada di halaman login, dan pesan Error ditampilkan.

### Status
PASS

---

## TC-LOGIN-005 – Login dengan password kosong.

| Field | Description |
|---|---|
| Test Case ID | TC-LOGIN-005 |
| Scenario ID | TS-LOGIN-005 |
| Module | Login |
| Test Type | Negative |
| Priority | High |

### Preconditions
- User berada di login.

### Test Data
- Username: standard_user
- Password: kosong

### Test Steps
1. Buka halaman Login.
2. Masukkan username valid.
3.tidak input password(kosong).
4. Klik tombol Masuk.

### Expected Result
- Login ditolak.
- User tetap berada di halaman login.
- Pesan error yang sesuai ditampilkan.

### Actual Result
Login ditolak setelah password tidak di input (kosong). User tetap berada di halaman login, dan pesan Error ditampilkan.

### Status
PASS

---

## TC-LOGIN-006 – Login with Locked User

| Field | Description |
|---|---|
| Test Case ID | TC-LOGIN-006 |
| Scenario ID | TS-LOGIN-006 |
| Module | Login |
| Test Type | Negative |
| Priority | High |

### Preconditions
- User berada di login.

### Test Data
- Username: locked_out_user
- Password: secret_sauce

### Test Steps
1. Buka halaman login.
2. Masuk ke akun user yang terkunci.
3. Masukkan password benar.
4. Klik tombol login.

### Expected Result
- Login ditolak.
- User tetap berada di halaman login.
- Pesan kesalahan yang sesuai ditampilkan.

### Actual Result
Login ditolak setelah akun yang dimasukkan terkunci. User tetap berada di halaman login, dan pesan Error ditampilkan.

### Status
PASS

---

# 2. Inventory Test Cases

## TC-INV-001 – Verifikasi halaman inventory setelah login

| Field | Description |
|---|---|
| Test Case ID | TC-INV-001 |
| Scenario ID | TS-INV-001 |
| Module | Inventory |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User memiliki kredensial akun valid

### Test Data
- Username: standard_user
- Password: secret_sauce

### Test Steps
1. Buka halaman login.
2. Login dengan kredensial akun valid.
3. Perhatikan halaman inventory.

### Expected Result
- User diarahkan ke halaman inventory
- Halaman inventory berhasil ditampikan
- Daftar produk terlihat
  
### Actual Result
User diarahkan ke halaman inventory, halaman inventory berhasil ditampikan dan daftar produk terlihat

### Status
PASS

---

## TC-INV-002 – Memastikan semua produk yang tersedia ditampilkan

| Field | Description |
|---|---|
| Test Case ID | TC-INV-002 |
| Scenario ID | TS-INV-002 |
| Module | Inventory |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User sudah login.
- halaman inventory ditampilkan.

### Test Data
- akun valid user.

### Test Steps
1. Login web aplikasi.
2. Buka halaman inventory.
3. Perhatikan produk-produk yang tersedia.
4.Verifikasi data produk dengan data aplikasi.

### Expected Result
- semua produk ditampilkan.
- Tidak ada produk yang hilang dari inventory.
- Tidak ada produk duplikat yang ditampilkan.

### Actual Result
semua produk berhasil ditampilkan dan tidak ada produk duplikan yang ditampilkan.

### Status
PASS

---

## TC-INV-003 – Verifikasi Nama dan Harga Produk

| Field | Description |
|---|---|
| Test Case ID | TC-INV-003 |
| Scenario ID | TS-INV-003 |
| Module | Inventory |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User berhasil login.
- Halaman inventory berhasil ditampikan.

### Test Data
- Semua produk tersedia di inventory.

### Test Steps
1. Login aplikasi.
2. Buka halaman inventory.
3. Periksa setiap nama produk.
4. periksa setiap harga produk.
5. Bandingkan informasi yang ditampilkan dengan data produk yang diharapkan.

### Expected Result
- Nama-nama produk sudah benar.
- Harga produk sudah benar.
- Setiap harga yang dikaitkan di produk sudah sesuai.

### Actual Result
Not executed.

### Status
NOT RUN

---

## TC-INV-004 – Verifikasi gambar produk

| Field | Description |
|---|---|
| Test Case ID | TC-INV-004 |
| Scenario ID | TS-INV-004 |
| Module | Inventory |
| Test Type | Positive |
| Priority | Medium |

### Preconditions
- User berhasil login.
- Halaman inventory berhasil ditampikan.

### Test Data
- Semua produk tersedia di inventory.

### Test Steps
1. Login aplikasi.
2. Buka halaman inventory.
3. Periksa setiap gambar produk.
4. VPastikan setiap gambar sesuai dengan produk yang ditampilkan.

### Expected Result
- Gambar produk berhasil ditampilkan.
- Gambar tidak rusak atau hilang.
- Setiap gambar mewakili produk yang tepat.

### Actual Result
Gambar produk berhasil ditampikan, setiap gambar mewakili produk yang tepat dan tidak ada gambar yang hilang/size nya bermasalah.

### Status
PASS

---

## TC-INV-005 – Verifikasi Halaman Detail Produk

| Field | Description |
|---|---|
| Test Case ID | TC-INV-005 |
| Scenario ID | TS-INV-005 |
| Module | Inventory |
| Test Type | Positive |
| Priority | Medium |

### Preconditions
- User berhasil login.
- Halaman inventory berhasil ditampilkan.

### Test Data
- Sauce Labs Backpack.

### Test Steps
1. Login aplikasi.
2. Buka halaman inventory.
3. Pilih Sauce Labs Backpack.
4. Perhatikan halaman detail produk.
5. Verifikasi nama produk, harga, gambar, dan deskripsi.

### Expected Result
- Halaman detail produk yang dipilih ditampilkan.
- Nama produk sesuai dengan item yang dipilih.
- Harga produk sesuai dengan harga Inventory.
- Gambar dan deskripsi produk ditampilkan dengan benar.

### Actual Result
Not executed.

### Status
NOT RUN

---

# 3. Sorting Test Cases

## TC-SORT-001 – Urutkan Produk berdasarkan Nama A sampai Z

| Field | Description |
|---|---|
| Test Case ID | TC-SORT-001 |
| Scenario ID | TS-SORT-001 |
| Module | Sorting |
| Test Type | Positive |
| Priority | Medium |

### Preconditions
- User berhasil login.
- Halaman inventory berhasil ditampilkan.

### Test Data
- Sort option: Name (A to Z)

### Test Steps
1. Login aplikasi.
2. Buka halaman inventory.
3. Klik menu pilihan pengurutan.
4. Pilih Nama (A sampai Z).
5. Perhatikan Produk yang ditampilkan.

### Expected Result
- Produk diurutkan secara alfabetis dari A sampai Z.
- Urutan nama produk sesuai dengan pengurutan dari atas.

### Actual Result
Produk berhasil ditampilkan urutan secara alfabetis A-Z dan produk yang ditampilkan sudah benar.

### Status
PASS

---

## TC-SORT-002 – Urutkan Produk berdasarkan Nama Z sampai A

| Field | Description |
|---|---|
| Test Case ID | TC-SORT-002 |
| Scenario ID | TS-SORT-002 |
| Module | Sorting |
| Test Type | Positive |
| Priority | Medium |

### Preconditions
- User berhasil login.
- Halaman Inventory sudah ditampilkan.

### Test Data
- Sort option: Name (Z to A)

### Test Steps
1. Login aplikasi.
2. Buka halaman inventory.
3. Klik menu pilihan pengurutan.
4. Pilih opsi Name (Z to A).
5. Perhatikan produk yang ditampikan.

### Expected Result
- Produk ditampilkan berdasarkan urutan alfabet dari Z ke A
- Urutan nama produk sesuai dengan pengurutan menurun.

### Actual Result
Produk berhasil ditampilkan urutan secara alfabetis Z-A dan produk yang ditampilkan sudah benar.

### Status
PASS

---

## TC-SORT-003 – Sort Products by Price Low to High

| Field | Description |
|---|---|
| Test Case ID | TC-SORT-003 |
| Scenario ID | TS-SORT-003 |
| Module | Sorting |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User is logged in.
- Inventory page is displayed.

### Test Data
- Sort option: Price (low to high)

### Test Steps
1. Login to the application.
2. Open the inventory page.
3. Click the sorting dropdown.
4. Select Price (low to high).
5. Observe the product prices.

### Expected Result
- Products are sorted from the lowest price to the highest price.
- The product order matches the ascending price order.

### Actual Result
Not executed.

### Status
NOT RUN

---

## TC-SORT-004 – Sort Products by Price High to Low

| Field | Description |
|---|---|
| Test Case ID | TC-SORT-004 |
| Scenario ID | TS-SORT-004 |
| Module | Sorting |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User is logged in.
- Inventory page is displayed.

### Test Data
- Sort option: Price (high to low)

### Test Steps
1. Login to the application.
2. Open the inventory page.
3. Click the sorting dropdown.
4. Select Price (high to low).
5. Observe the product prices.

### Expected Result
- Products are sorted from the highest price to the lowest price.
- The product order matches the descending price order.

### Actual Result
Not executed.

### Status
NOT RUN

---


# 4. Test Execution Summary

| Metric | Result |
|---|---|
| Total Test Cases | 30 |
| Executed | 0 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 30 |
| Pass Rate | N/A |

## Test Execution Notes
- Test cases have been designed but not executed.
- Actual results will be updated during manual testing.
- PASS or FAIL status will be assigned based on the observed application behavior.
- Screenshots will be collected as test evidence.
- Failed test cases will be documented in the Bug Reports folder.

---

# 5. Test Case Status Legend

| Status | Description |
|---|---|
| PASS | Actual result matches expected result |
| FAIL | Actual result does not match expected result |
| BLOCKED | Test execution cannot continue due to an issue |
| NOT RUN | Test case has not been executed |

---

# 6. Test Conclusion

A total of 30 test cases have been prepared to validate the main functionality of the SauceDemo e-commerce application.

The test cases cover login, inventory, sorting, shopping cart, checkout, and order completion.

Test execution is pending. The final testing conclusion will be determined after all test cases have been executed and the results have been documented.
