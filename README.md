
## TP8 — Implementasi GUI dan Alur MVC

### 1. Screenshot MainWindow

Berikut merupakan dokumentasi tampilan aplikasi Character Manager sebelum dan sesudah pembaruan TP8.

**Sebelum pembaruan:**

![MainWindow Sebelum TP8](screenshots/sebelum_tp8.png)

**Sesudah pembaruan:**

![MainWindow Sesudah TP8](screenshots/sesudah_tp8.png)

### 2. Alur Data Aplikasi dengan MVC

Aplikasi Character Manager menerapkan konsep arsitektur Model-View-Controller (MVC) untuk memisahkan pengelolaan data dan tampilan antarmuka.

Alur kerja aplikasi dimulai dari `Main.java` yang membuat objek `CharacterManager` untuk mengelola data karakter pada bagian Model. Selanjutnya, `Main.java` mengambil seluruh data karakter menggunakan metode `manager.getAllCharacters()`.

Data tersebut kemudian dikirimkan ke `MainWindow` melalui constructor. `MainWindow` berperan sebagai View yang bertugas menampilkan daftar karakter menggunakan perulangan sehingga seluruh data dapat ditampilkan secara dinamis.

Selain menampilkan data karakter, `MainWindow` juga menghitung dan menampilkan rata-rata level berdasarkan jumlah seluruh karakter yang tersedia.

Dengan penerapan MVC, pengelolaan data karakter dan tampilan antarmuka menjadi lebih terstruktur serta mudah dikembangkan.

### 3. Daftar Karakter Baru

Pada TP8, terdapat dua karakter baru yang ditambahkan untuk melengkapi variasi data aplikasi:

- **Legolas**
  - Tipe: `ARCHER`
  - Level: 15
  - Ditambahkan untuk memberikan variasi karakter dengan tipe pemanah.

- **Kage**
  - Tipe: `ASSASSIN`
  - Level: 20
  - Ditambahkan untuk menambah variasi tipe karakter dan memperkaya data yang ditampilkan pada aplikasi.

Penambahan kedua karakter tersebut juga digunakan untuk melihat perubahan nilai rata-rata level pada tampilan aplikasi.

### 4. Tautan Analisis GUI dan MVC (Bagian D)

Dokumentasi analisis GUI dan penerapan konsep MVC dapat dibaca melalui tautan berikut:

[Google Docs — Analisis GUI dan MVC](https://docs.google.com/document/d/1h6WCuO187jWKrke08SLBmItGAQ8mrtF_CchUsvt9MRA/edit?usp=sharing)
