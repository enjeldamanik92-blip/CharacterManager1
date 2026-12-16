
# Character Manager — TP3 (Java Visual SIH-6406)

## Identitas Mahasiswa

- **Nama Lengkap:** Enjel Srimelda Damanik
- **NIM:** 253303621267
- **Program Studi:** Sistem Informasi
- **Mata Kuliah:** Java Visual SIH-6406

## Deskripsi

Character Manager merupakan program sederhana berbasis Java untuk mengelola karakter. Program ini menerapkan konsep Object-Oriented Programming (OOP), khususnya encapsulation, constructor, dan enum.

Program memiliki fitur untuk membuat karakter, menaikkan level, mengelola mana, serta memeriksa kondisi hidup karakter menggunakan method `isAlive()`.

## Teknologi yang Digunakan

- Java
- Object-Oriented Programming (OOP)
- Enum
- Encapsulation

## Struktur Folder Project

```text
CharacterManager/
├── src/
│   └── com/
│       └── unpri/
│           └── charactermanager/
│               ├── Main.java
│               └── model/
│                   ├── Character.java
│                   └── CharacterType.java
├── screenshots/
│   └── output.png
└── README.md
```

## Fitur Program

1. Membuat objek karakter menggunakan dua constructor.
2. Menentukan jenis karakter menggunakan enum `CharacterType`.
3. Menghitung HP, mana, dan attack berdasarkan level.
4. Menaikkan level karakter menggunakan `setLevel()`.
5. Mengatur mana menggunakan `setMana()` dengan validasi nilai negatif.
6. Mengambil nilai mana menggunakan `getMana()`.
7. Memeriksa kondisi hidup karakter melalui `isAlive()`.
8. Menampilkan informasi karakter menggunakan `toString()`.

## Screenshot Output Program

Screenshot berikut menunjukkan hasil eksekusi program, termasuk pembuatan karakter, level up, pengaturan mana, validasi mana, dan pemeriksaan kondisi hidup karakter.

![Output Character Manager](screenshots/output.png)

## Analisis Desain dan Ekosistem Java

Dokumen Google Docs:

[Analisis Desain dan Ekosistem Java — Bagian D](https://docs.google.com/document/d/19T4n3qzMlhNy5V8FJWgQloE7HPpD3xlkHR6aPO7LSzE/edit?usp=sharing)
