## Informasi Proyek

- Aplikasi: SauceDemo (Swag Labs)
- Website: https://www.saucedemo.com/
- Jenis Pengujian: Manual Testing
- Metode Pengujian: Black Box Testing
- Tingkat Pengujian: System Testing
- Lingkungan Pengujian: Web Browser
- Sistem Operasi: Windows
- Browser: Microsoft Edge
- Status Pengujian: COMPLETED

## Tujuan

Memverifikasi bahwa fitur Login, Inventory, dan Sorting pada aplikasi SauceDemo berjalan sesuai dengan hasil yang diharapkan.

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
- Password: Bebebe23

### Test Steps
1. Buka halaman login.
2. Masukkan username yang valid.
3. Masukkan password yang salah.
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
Seluruh nama dan harga produk berhasil ditampilkan dengan benar. Informasi nama dan harga setiap produk sesuai dengan data yang diharapkan.

### Status
PASS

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
Halaman detail Sauce Labs Backpack berhasil ditampilkan setelah produk dipilih. Nama produk, harga, gambar, dan deskripsi berhasil ditampilkan dengan benar dan sesuai dengan produk yang dipilih.

### Status
PASS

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
- Sort option: Nama (A to Z)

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
- Sort option: Nama (Z to A)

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

## TC-SORT-003 – Sortir produk dari harga rendah ke tinggi.

| Field | Description |
|---|---|
| Test Case ID | TC-SORT-003 |
| Scenario ID | TS-SORT-003 |
| Module | Sorting |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User berhasil login.
- Halaman Inventory sudah ditampilkan.

### Test Data
- Sort option: harga (rendah ke tinggi)

### Test Steps
1. Login aplikasi.
2. Buka halaman inventory.
3. Klik menu pilihan pengurutan.
4. pilih harga rendah ke tinggi.
5. Perhatikan produk yang ditampilkan.

### Expected Result
- Produk diurutkan dari harga terendah hingga harga tertinggi.
- Urutan produk sesuai dengan urutan harga dari yang terendah.

### Actual Result
Produk berhasil ditampilkan urutan dari harga rendah ke harga tinggi dan produk yang ditampilkan sudah benar.

### Status
PASS

---

## TC-SORT-004 – Sortir produk dari harga tinggi ke rendah

| Field | Description |
|---|---|
| Test Case ID | TC-SORT-004 |
| Scenario ID | TS-SORT-004 |
| Module | Sorting |
| Test Type | Positive |
| Priority | High |

### Preconditions
- User berhasil login.
- Halaman Inventory berhasil ditampilkan.

### Test Data
- Sort option: harga tinggi ke rendah

### Test Steps
1. Login aplikasi.
2. Buka halaman inventory.
3. Klik menu pilihan pengurutan.
4. Pilih opsi price (high to low).
5. Perhatikan produk yang ditampikan.

### Expected Result
- Produk diurutkan dari harga tertinggi ke terendah.
- Produk dengan harga paling mahal ditampilkan terlebih dahulu.
- Produk dengan harga paling murah ditampilkan terakhir.

### Actual Result
Produk berhasil diurutkan berdasarkan harga dari tertinggi ke terendah. Produk dengan harga paling mahal ditampilkan terlebih dahulu dan produk dengan harga paling murah ditampilkan terakhir.

### Status
PASS

---


# 4. Test Execution Summary

| Metric | Result |
|---|---|
| Total Test Cases | 15 |
| Executed | 15 |
| Passed | 15 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 0 |
| Pass Rate | 100% |


