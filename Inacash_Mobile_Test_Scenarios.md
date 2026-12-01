# Dokumen Skenario Test Aplikasi Mobile Inacash

## Informasi Dokumen

| Item | Keterangan |
|------|------------|
| **Nama Aplikasi** | Inacash Mobile |
| **Versi Dokumen** | 1.0 |
| **Tanggal Dibuat** | 12 November 2026 |
| **Dibuat Oleh** | QA Team |
| **Status** | Draft |

---

## Daftar Isi

1. [Login](#1-login)
2. [Register](#2-register)
3. [Get History Transaksi](#3-get-history-transaksi)
4. [Inquiry QRIS](#4-inquiry-qris)
5. [Scan Payment QRIS](#5-scan-payment-qris)
6. [Payment QRIS dengan PIN](#6-payment-qris-dengan-pin)
7. [Get Balance](#7-get-balance)
8. [Skenario Keamanan dan Umum](#8-skenario-keamanan-dan-umum)
9. [Prioritas Pengujian](#9-prioritas-pengujian)

---

## 1. Login

### 1.1 Skenario Positive

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| LGN-P01 | Login dengan nomor/email dan password yang valid | User berhasil masuk ke halaman utama | High |
| LGN-P02 | Login setelah logout | User dapat login kembali | High |
| LGN-P03 | Login dengan akun yang sudah terverifikasi | Login berhasil | High |
| LGN-P04 | Login dengan koneksi internet stabil | Proses login berjalan normal | Medium |
| LGN-P05 | Login dengan opsi "ingat saya" jika tersedia | Sesi login tersimpan sesuai konfigurasi | Low |

### 1.2 Skenario Negative

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| LGN-N01 | Nomor/email kosong | Validasi wajib tampil | High |
| LGN-N02 | Password kosong | Validasi wajib tampil | High |
| LGN-N03 | Nomor/email tidak terdaftar | Pesan akun tidak ditemukan | High |
| LGN-N04 | Password salah | Pesan kredensial tidak valid | High |
| LGN-N05 | Format email/nomor tidak valid | Validasi format tampil | High |
| LGN-N06 | Akun belum diverifikasi | User diarahkan untuk melakukan verifikasi | High |
| LGN-N07 | Akun diblokir atau dinonaktifkan | Login ditolak dengan pesan yang sesuai | High |
| LGN-N08 | Terlalu banyak percobaan login gagal | Akun dibatasi atau diminta verifikasi tambahan | High |
| LGN-N09 | Login tanpa koneksi internet | Pesan gangguan koneksi tampil | Medium |
| LGN-N10 | Token sesi kedaluwarsa | User diarahkan login ulang | High |

---

## 2. Register

### 2.1 Skenario Positive

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| REG-P01 | Registrasi dengan data lengkap dan valid | Akun berhasil dibuat | High |
| REG-P02 | Registrasi dengan nomor/email yang belum terdaftar | OTP/verifikasi dikirim | High |
| REG-P03 | OTP yang valid dimasukkan | Akun berhasil diverifikasi | High |
| REG-P04 | Password memenuhi seluruh aturan keamanan | Registrasi dapat dilanjutkan | High |
| REG-P05 | Password dan konfirmasi password sama | Validasi berhasil | High |
| REG-P06 | User menyetujui syarat dan ketentuan | Registrasi dapat diproses | High |

### 2.2 Skenario Negative

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| REG-N01 | Nama kosong | Validasi wajib tampil | High |
| REG-N02 | Nomor/email kosong | Validasi wajib tampil | High |
| REG-N03 | Nomor/email sudah terdaftar | Registrasi ditolak | High |
| REG-N04 | Format nomor/email tidak valid | Validasi format tampil | High |
| REG-N05 | Password terlalu pendek | Validasi keamanan tampil | High |
| REG-N06 | Password tidak memenuhi kombinasi karakter | Validasi keamanan tampil | High |
| REG-N07 | Konfirmasi password berbeda | Registrasi ditolak | High |
| REG-N08 | OTP salah | Verifikasi gagal | High |
| REG-N09 | OTP kedaluwarsa | User diminta meminta OTP baru | High |
| REG-N10 | Melebihi batas permintaan OTP | Permintaan sementara dibatasi | Medium |
| REG-N11 | Syarat dan ketentuan tidak disetujui | Registrasi tidak dapat dilanjutkan | High |
| REG-N12 | Koneksi terputus saat registrasi | Data tidak rusak dan pesan error tampil | Medium |

---

## 3. Get History Transaksi

### 3.1 Skenario Positive

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| HIS-P01 | Membuka halaman riwayat transaksi | Daftar transaksi tampil | High |
| HIS-P02 | User belum memiliki transaksi | Empty state tampil | Medium |
| HIS-P03 | Menampilkan transaksi berhasil | Status, nominal, tanggal, dan merchant benar | High |
| HIS-P04 | Menampilkan transaksi gagal | Status gagal tampil dengan benar | High |
| HIS-P05 | Menampilkan transaksi pending | Status pending tampil dengan benar | High |
| HIS-P06 | Filter berdasarkan tanggal | Data sesuai periode tampil | Medium |
| HIS-P07 | Filter berdasarkan status transaksi | Data sesuai status tampil | Medium |
| HIS-P08 | Membuka detail transaksi | Detail transaksi tampil lengkap | High |
| HIS-P09 | Pagination atau infinite scroll | Data halaman berikutnya berhasil dimuat | Medium |
| HIS-P10 | Pull-to-refresh | Data terbaru ditampilkan | Low |

### 3.2 Skenario Negative

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| HIS-N01 | Tidak ada koneksi internet | Pesan koneksi tampil | Medium |
| HIS-N02 | API riwayat gagal | Pesan error dan opsi retry tampil | High |
| HIS-N03 | Token sesi tidak valid | User diarahkan login ulang | High |
| HIS-N04 | Filter tanggal tidak valid | Validasi filter tampil | Medium |
| HIS-N05 | Tanggal mulai lebih besar dari tanggal akhir | Filter ditolak | Medium |
| HIS-N06 | Respons API kosong/null | Aplikasi tidak crash | High |
| HIS-N07 | Data transaksi rusak atau format tidak sesuai | Error ditangani tanpa crash | High |
| HIS-N08 | User mencoba mengakses riwayat user lain | Akses ditolak | Critical |

---

## 4. Inquiry QRIS

### 4.1 Skenario Positive

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| QIN-P01 | Inquiry menggunakan QRIS valid | Detail merchant dan nominal tampil | High |
| QIN-P02 | QRIS statis dengan nominal diinput user | Nominal dapat dimasukkan dan divalidasi | High |
| QIN-P03 | QRIS dinamis dengan nominal dari QR | Nominal otomatis tampil | High |
| QIN-P04 | QRIS merchant aktif | Inquiry berhasil | High |
| QIN-P05 | QRIS dengan catatan atau reference number | Data tampil sesuai QR | Medium |
| QIN-P06 | Inquiry menggunakan nominal minimum yang valid | Inquiry berhasil | Medium |

### 4.2 Skenario Negative

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| QIN-N01 | QR code tidak terbaca | Pesan QR tidak valid tampil | High |
| QIN-N02 | QRIS rusak atau bukan QRIS | Inquiry ditolak | High |
| QIN-N03 | QRIS kedaluwarsa | Pembayaran tidak dapat dilanjutkan | High |
| QIN-N04 | Merchant tidak aktif | Inquiry ditolak | High |
| QIN-N05 | Nominal kosong untuk QRIS statis | Validasi wajib tampil | High |
| QIN-N06 | Nominal nol atau negatif | Nominal ditolak | High |
| QIN-N07 | Nominal melebihi batas transaksi | Pesan limit tampil | High |
| QIN-N08 | Nominal mengandung karakter nonangka | Input ditolak | High |
| QIN-N09 | QRIS berasal dari merchant yang diblokir | Transaksi ditolak | High |
| QIN-N10 | Inquiry timeout | Pesan timeout dan opsi retry tampil | Medium |
| QIN-N11 | Inquiry dilakukan tanpa login | User diarahkan login | High |
| QIN-N12 | QRIS sudah pernah digunakan | Sistem menolak transaksi duplikat jika berlaku | Medium |

---

## 5. Scan Payment QRIS

### 5.1 Skenario Positive

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| SCN-P01 | Scan QRIS dengan kamera aktif | QRIS terbaca | High |
| SCN-P02 | Scan QRIS dalam kondisi pencahayaan baik | QR berhasil diproses | Medium |
| SCN-P03 | Scan QRIS dari jarak dekat dan tepat | QR terbaca dengan cepat | Medium |
| SCN-P04 | Scan QRIS menggunakan gambar dari galeri jika tersedia | QR berhasil diproses | Low |
| SCN-P05 | Scan QRIS lalu menampilkan halaman konfirmasi | Detail pembayaran tampil | High |
| SCN-P06 | Membatalkan scan sebelum QR terbaca | User kembali ke halaman sebelumnya | Low |

### 5.2 Skenario Negative

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| SCN-N01 | Izin kamera ditolak | Aplikasi menampilkan instruksi mengaktifkan kamera | High |
| SCN-N02 | Kamera tidak tersedia | Pesan kamera tidak tersedia | Medium |
| SCN-N03 | Scan QR bukan QRIS | Pesan format QR tidak didukung | High |
| SCN-N04 | QR terlalu buram | User diminta memindai ulang | Medium |
| SCN-N05 | QR terpotong | QR tidak diproses | Medium |
| SCN-N06 | QR tidak terbaca dalam batas waktu | Pesan gagal scan tampil | Medium |
| SCN-N07 | User menutup kamera saat proses scan | Aplikasi kembali tanpa crash | Medium |
| SCN-N08 | Scan dilakukan saat offline | Pesan koneksi internet tampil | High |

---

## 6. Payment QRIS dengan PIN

### 6.1 Skenario Positive

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| PAY-P01 | Pembayaran dengan PIN yang benar | Transaksi berhasil | Critical |
| PAY-P02 | Saldo cukup untuk nominal transaksi | Pembayaran diproses | Critical |
| PAY-P03 | Saldo tepat sama dengan nominal transaksi | Pembayaran berhasil jika tidak ada biaya tambahan | High |
| PAY-P04 | Biaya transaksi dihitung dengan benar | Total debit sesuai | High |
| PAY-P05 | Pembayaran berhasil dan receipt tampil | Nomor referensi dan detail transaksi tampil | High |
| PAY-P06 | Saldo berkurang setelah pembayaran | Saldo terbaru sesuai | Critical |
| PAY-P07 | Riwayat transaksi diperbarui | Transaksi muncul dengan status berhasil | High |
| PAY-P08 | User menekan tombol bayar satu kali | Hanya satu transaksi dibuat | Critical |
| PAY-P09 | PIN benar setelah halaman konfirmasi | Pembayaran dilanjutkan | High |

### 6.2 Skenario Negative

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| PAY-N01 | PIN salah satu kali | Pembayaran ditolak dan sisa percobaan ditampilkan | High |
| PAY-N02 | PIN salah berulang kali | PIN atau akun diblokir sementara sesuai aturan | Critical |
| PAY-N03 | PIN kosong | Validasi wajib tampil | High |
| PAY-N04 | PIN kurang atau lebih dari jumlah digit | Validasi format tampil | High |
| PAY-N05 | Saldo tidak mencukupi | Pembayaran ditolak | Critical |
| PAY-N06 | Saldo tidak mencukupi setelah biaya transaksi | Pembayaran ditolak | High |
| PAY-N07 | Nominal melebihi limit harian | Pembayaran ditolak | High |
| PAY-N08 | Merchant menolak transaksi | Status gagal tampil | High |
| PAY-N09 | Timeout saat pembayaran | Status ditangani sebagai pending atau gagal, tidak langsung dianggap sukses | Critical |
| PAY-N10 | User menekan tombol bayar berkali-kali | Tidak terjadi transaksi ganda | Critical |
| PAY-N11 | Aplikasi ditutup saat pembayaran diproses | Status transaksi dapat dipulihkan saat aplikasi dibuka | Critical |
| PAY-N12 | Koneksi terputus setelah PIN dikirim | Status transaksi dapat dicek melalui inquiry/riwayat | Critical |
| PAY-N13 | QRIS kedaluwarsa saat konfirmasi | Pembayaran ditolak | High |
| PAY-N14 | Manipulasi nominal di sisi aplikasi | Backend tetap memvalidasi nominal dan menolak jika tidak sesuai | Critical |

---

## 7. Get Balance

### 7.1 Skenario Positive

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| BAL-P01 | Membuka halaman utama setelah login | Saldo tampil | High |
| BAL-P02 | Menekan tombol refresh saldo | Saldo terbaru tampil | Medium |
| BAL-P03 | Saldo bernilai nol | Nilai Rp0 tampil dengan benar | Medium |
| BAL-P04 | Saldo memiliki angka besar | Format angka dan pemisah ribuan benar | Medium |
| BAL-P05 | Saldo berubah setelah pembayaran | Saldo berkurang sesuai transaksi | Critical |
| BAL-P06 | Saldo berubah setelah refund/top-up jika tersedia | Saldo bertambah sesuai transaksi | High |
| BAL-P07 | Menyembunyikan dan menampilkan saldo | Masking saldo bekerja | Low |

### 7.2 Skenario Negative

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| BAL-N01 | User belum login | Saldo tidak dapat diakses | High |
| BAL-N02 | Token kedaluwarsa | User diarahkan login ulang | High |
| BAL-N03 | API balance gagal | Pesan error dan opsi retry tampil | High |
| BAL-N04 | Tidak ada koneksi internet | Pesan koneksi tampil | Medium |
| BAL-N05 | Respons saldo null atau format salah | Aplikasi tidak crash | High |
| BAL-N06 | Saldo negatif dari respons API | Data ditolak atau ditangani sesuai aturan bisnis | High |
| BAL-N07 | Saldo tidak berubah setelah transaksi gagal | Saldo tetap seperti sebelumnya | High |
| BAL-N08 | User mengakses endpoint saldo user lain | Akses ditolak | Critical |

---

## 8. Skenario Keamanan dan Umum

| Test ID | Skenario | Hasil yang Diharapkan | Priority |
|---------|----------|------------------------|----------|
| GEN-P01 | User logout lalu membuka halaman internal melalui tombol Back | Halaman terlindungi tidak dapat diakses | Critical |
| GEN-P02 | Aplikasi dipindahkan ke background saat pembayaran | PIN dan data sensitif tidak terlihat | Critical |
| GEN-P03 | Screenshot halaman PIN | Screenshot dibatasi jika kebijakan keamanan mengharuskan | High |
| GEN-P04 | Session timeout karena tidak aktif | User diminta login kembali | High |
| GEN-N01 | PIN atau password terlihat di log aplikasi | Data sensitif tidak tercatat | Critical |
| GEN-N02 | Request API dimodifikasi | Backend menolak request ilegal | Critical |
| GEN-N03 | Tombol Back ditekan berulang saat pembayaran | Tidak terjadi pembayaran ganda | Critical |
| GEN-N04 | Aplikasi force close saat transaksi berjalan | Status transaksi dapat dipulihkan | Critical |
| GEN-N05 | User menggunakan perangkat yang sudah di-root/jailbreak | Aplikasi memberi peringatan atau membatasi akses sesuai kebijakan | High |
| GEN-N06 | Versi aplikasi lama mengakses API terbaru | Sistem menampilkan pesan update atau tetap kompatibel | Medium |
| GEN-N07 | User berpindah jaringan Wi-Fi ke seluler saat transaksi | Transaksi tidak menggantung tanpa status | High |
| GEN-N08 | Waktu perangkat diubah | Timestamp transaksi tetap mengikuti waktu server | High |

---

## 9. Prioritas Pengujian

Urutan prioritas testing berdasarkan risiko dan dampak:

### Critical (Wajib ditest terlebih dahulu)
1. **Login dan Register** - Akses dasar ke aplikasi
2. **Inquiry dan Scan QRIS** - Inti dari flow pembayaran
3. **Pembayaran dengan PIN** - Transaksi finansial
4. **Validasi saldo sebelum dan sesudah pembayaran** - Integritas data finansial
5. **Pencegahan transaksi ganda** - Risiko finansial tinggi
6. **Keamanan session, PIN, dan data sensitif** - Keamanan user

### High (Test setelah critical selesai)
7. Penanganan transaksi timeout/pending
8. Riwayat transaksi dan detail receipt
9. Validasi input dan error handling
10. Authorization dan access control

### Medium (Test untuk coverage lengkap)
11. Filter dan pagination
12. UI/UX feedback dan loading states
13. Edge cases untuk nominal dan format data

### Low (Test untuk polish)
14. Pull-to-refresh dan animasi
15. Preferensi UI (hide/show balance)
16. Fitur convenience lainnya

---

## 10. Catatan Penting

### Transaksi Pending
Khusus pembayaran QRIS, status **pending** perlu diuji secara terpisah. Aplikasi tidak boleh langsung menampilkan "gagal" atau "berhasil" sebelum status transaksi dikonfirmasi oleh backend.

### Idempotency
Semua transaksi pembayaran harus idempoten. Test case PAY-N10 dan GEN-N03 sangat penting untuk memastikan tidak ada transaksi ganda.

### Security Testing
Test case dengan priority "Critical" pada bagian keamanan harus dilakukan dengan tools security testing tambahan seperti:
- Static code analysis
- Dynamic security testing
- Penetration testing untuk API

### Performance Testing
Dokumen ini fokus pada functional testing. Performance testing terpisah diperlukan untuk:
- Response time API
- Load testing untuk concurrent users
- Memory leak testing
- Battery consumption

---

## 11. Test Execution Tracking

| Fitur | Total Test Cases | Positive | Negative | Status | Tested By | Date |
|-------|------------------|----------|----------|--------|-----------|------|
| Login | 15 | 5 | 10 | - | - | - |
| Register | 18 | 6 | 12 | - | - | - |
| Get History | 18 | 10 | 8 | - | - | - |
| Inquiry QRIS | 18 | 6 | 12 | - | - | - |
| Scan Payment QRIS | 14 | 6 | 8 | - | - | - |
| Payment QRIS + PIN | 23 | 9 | 14 | - | - | - |
| Get Balance | 15 | 7 | 8 | - | - | - |
| Security & General | 12 | 4 | 8 | - | - | - |
| **Total** | **133** | **53** | **80** | - | - | - |

---

## 12. Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| QA Lead | | | |
| Development Lead | | | |
| Product Owner | | | |

---

**Dokumen ini bersifat living document dan akan diperbarui seiring development dan temuan testing.**
