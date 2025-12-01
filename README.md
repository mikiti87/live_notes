# live_notes

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

Live Notes - Aplikasi Catatan Real-time dengan Flutter & Firebase
Ini adalah proyek aplikasi mobile untuk mata kuliah [Nama Mata Kuliah Anda]. Aplikasi ini dibuat untuk mendemonstrasikan implementasi operasi CRUD (Create, Read, Update, Delete) dengan sinkronisasi data secara real-time menggunakan Flutter dan Firebase Cloud Firestore.

Disusun oleh:

Nama: baruna akbar rizqi
NIM: 362458302069
Kelas: trpl2b

📝 Deskripsi Proyek
Live Notes adalah aplikasi pencatat sederhana yang memungkinkan pengguna untuk mengelola catatan mereka dengan mudah. Keunggulan utama dari aplikasi ini adalah kemampuannya untuk menampilkan, menambah, mengedit, dan menghapus catatan secara instan di semua perangkat yang terhubung, berkat integrasi dengan Firebase Cloud Firestore.

✨ Fitur Utama
Aplikasi ini memiliki fungsionalitas dasar sebagai berikut:

Buat Catatan (Create): Menambahkan catatan baru yang terdiri dari judul dan isi catatan.
Baca Catatan (Read): Menampilkan daftar semua catatan secara real-time, diurutkan dari yang terbaru.
Perbarui Catatan (Update): Mengedit judul atau isi dari catatan yang sudah ada.
Hapus Catatan (Delete): Menghapus catatan dari daftar.
Sinkronisasi Real-time: Setiap perubahan (tambah, edit, hapus) akan langsung terlihat tanpa perlu me-refresh aplikasi, berkat penggunaan StreamBuilder yang terhubung ke Firestore.
UI Responsif: Antarmuka yang bersih dan dapat menyesuaikan diri dengan keyboard saat form input muncul.
🚀 Teknologi yang Digunakan
Framework: Flutter 3.x
Bahasa Pemrograman: Dart
Database: Google Firebase (Cloud Firestore)
Manajemen State: StatefulWidget
Paket Flutter:
firebase_core: Untuk inisialisasi koneksi ke Firebase.
cloud_firestore: Untuk berinteraksi dengan database Cloud Firestore.
