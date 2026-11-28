## TP14 — Character Manager v0.6 (Form Input & Validasi Berlapis)

### Screenshot Pengujian
1. **Error Nama Kosong** (pesan inline `"Nama wajib diisi"`, border merah pada field nama, dan fokus kursor kembali ke field nama):
   ![Error Nama Kosong](screenshots/tp14_error_kosong.png)

2. **Error Nama Duplikat** (pesan inline `"Nama sudah dipakai"` saat memasukkan nama yang sudah ada tanpa membedakan huruf besar/kecil):
   ![Error Nama Duplikat](screenshots/tp14_error_duplikat.png)

3. **Sukses Menambah Karakter** (kartu karakter baru langsung muncul di daftar tanpa *resize* jendela, pesan sukses berwarna hijau, dan form kembali bersih):
   ![Sukses Tambah Karakter](screenshots/tp14_sukses_tambah.png)

### Aturan Validasi Tambahan & Penempatan Lapisan
* **Larangan spasi ganda (`"  "`) pada nama (`View` — `CharacterFormPanel.validateName()`):** Aturan ini ditempatkan di `View` karena menyangkut pengecekan format teks masukan pengguna pada form sebelum diproses lebih lanjut.
* **Batas maksimal 20 karakter pada daftar (`Model` — `CharacterManager`):** Aturan ini ditempatkan di `Model` karena jumlah total koleksi dan batas kapasitas data adalah aturan integritas domain yang dikelola langsung oleh `CharacterManager`.

### Tabel Pengujian (Matriks Input)
| No | Input | Hasil Diharapkan | Hasil Nyata | Lapisan yang Menangkap |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Nama `""`, Role `WARRIOR`, Level `1` | Pesan `"Nama wajib diisi"`, border merah, fokus ke field nama | *(isi hasil nyata)* | View (kelengkapan) |
| 2 | Nama `"Ar"`, Role `WARRIOR`, Level `1` | Pesan `"Nama harus 3-20 karakter"`, border merah | *(isi hasil nyata)* | View (panjang) |
| 3 | Nama `"Ksatria1"`, Role `WARRIOR`, Level `1` | Pesan `"Nama hanya huruf dan spasi"`, border merah | *(isi hasil nyata)* | View (format) |
| 4 | Nama `"Bima  Sakti"`, Role `WARRIOR`, Level `5` | Pesan `"Nama tidak boleh mengandung spasi ganda"` | *(isi hasil nyata)* | View (spasi ganda) |
| 5 | Nama `"arjuna"`, Role `MAGE`, Level `10` | Pesan `"Nama sudah dipakai"` | *(isi hasil nyata)* | Model (`isNameTaken`) |
| 6 | Nama `"Gandalf"`, Role `MAGE`, Level `65` | Pesan `"Role MAGE maksimal level 60"` tampil di form | *(isi hasil nyata)* | Model (`Character` level MAGE) |
| 7 | Nama `"  Lancelot  "`, Role `WARRIOR`, Level `12` | Tersimpan sebagai `"Lancelot"`, kartu baru muncul, pesan hijau | *(isi hasil nyata)* | Lolos semua lapisan (sukses) |
| 8 | Input karakter ke-21 saat daftar penuh (20) | Pesan `"Kapasitas maksimal 20 karakter tercapai"` | *(isi hasil nyata)* | Model (`CharacterManager` kapasitas) |

### Catatan Perbedaan Hasil & Perbaikan
* *(Tuliskan di sini jika ada kasus uji yang hasilnya sempat berbeda dari harapan—misalnya teks spinner yang diketik manual belum terkomit sebelum dibaca atau border merah belum kembali normal—beserta perbaikan kode yang dilakukan, seperti memanggil `commitEdit()` atau `clearMessage()`.)*

### Kompromi Sementara (v0.6)
Pada v0.6, tombol **Simpan** (dan tekan `Enter` di field nama) menggunakan `addActionListener` dengan lambda satu baris (`e -> onSave()`) sebagai penanganan event minimal sebelum pembahasan penuh di Pertemuan 9. Selain itu, form dan `MainWindow` berinteraksi langsung dengan `CharacterManager` serta `onAdded` (`this::refreshList`) untuk menyegarkan tampilan tanpa perantara `Controller`. Pendekatan ini dipilih sengaja agar fokus sprint tetap pada perancangan form, validasi berlapis, dan pemisahan aturan domain di `Model`. Pemindahan koordinasi event dan pemanggilan `Model` ke `Controller` akan dilakukan pada tahap berikutnya sesuai rencana pembelajaran.

### Dokumentasi Bagian D
* Link Google Docs Bagian D: [Buka Dokumen Bagian D](https://docs.google.com/document/d/1xSIzF8nKbfm7fJ2xPdQpNcvr5QGXQsee1xHdYKtaIcY/edit?usp=sharing)