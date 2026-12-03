# Diary App 10 — Authentication & Authorization

Aplikasi mobile **Private Diary App** berbasis **React Native (Expo SDK 58)** yang menerapkan sistem **Authentication** dan **Authorization** menggunakan **Expo Router** (`Stack.Protected`), **Redux Toolkit**, dan **Expo SecureStore**, serta terhubung dengan REST API backend (`diary-api10`: Express.js, MySQL, `bcryptjs`, dan JWT).

## Identitas Mahasiswa

- **Nama** : Muhammad Hafizh Akbar S
- **NIM** : 2430511012
- **Kelas** : 5A
- **Mata Kuliah** : Pemrograman Mobile Multiplatform (Modul Praktikum 10)

## Tentang Project

`diary-app10` merupakan aplikasi catatan harian pribadi di mana setiap pengguna hanya dapat mengakses, menambah, mengubah, dan menghapus catatan miliknya sendiri. Autentikasi pengguna menggunakan token JWT (`Authorization: Bearer <token>`) yang disimpan di `expo-secure-store` pada perangkat native (Android/iOS), sedangkan antarmuka aplikasi dirancang dengan palet warna merah (*crimson/rose theme*).

### Fitur Utama
- **Register & Login** dengan validasi input serta tombol tampilkan/sembunyikan password.
- **Protected Routes (`Stack.Protected`)** untuk memisahkan halaman publik `(auth)` dan halaman terproteksi `(private)`.
- **Pemulihan Sesi Otomatis** saat aplikasi dibuka menggunakan token tersimpan dan endpoint `/api/auth/me`.
- **CRUD Diary Terisolasi** (`GET`, `POST`, `PUT`, `DELETE`) dengan pemilih *mood* dan konfirmasi hapus.
- **Logout** untuk membersihkan token sesi dan mereset state Redux.

## Struktur Singkat

```text
diary-app10/
├── app/
│   ├── _layout.tsx           # Redux Provider, restore session, Stack.Protected
│   ├── (auth)/               # login.tsx & register.tsx
│   └── (private)/            # index.tsx, create.tsx, detail/[id].tsx, edit/[id].tsx
├── src/
│   ├── api.ts                # Helper fetch generik & tipe data
│   ├── session.ts            # Penyimpanan token (SecureStore native / RAM web)
│   ├── authSlice.ts          # State autentikasi
│   ├── diarySlice.ts         # State & thunk CRUD diary
│   ├── store.ts              # Konfigurasi Redux store & typed hooks
│   └── ui.tsx                # Palet warna merah, StyleSheet, & komponen UI
└── .env                      # Konfigurasi EXPO_PUBLIC_API_URL
```

## Cara Menjalankan

1. Pastikan backend `diary-api10` dan MySQL sudah berjalan.
2. Sesuaikan alamat API di `.env`:
   ```env
   EXPO_PUBLIC_API_URL=http://localhost:3000
   ```
   *(Gunakan IPv4 lokal laptop jika menguji lewat Expo Go di HP fisik dalam satu Wi-Fi, atau `http://10.0.2.2:3000` untuk emulator Android standar.)*
3. Instal dependensi dan jalankan Expo:
   ```bash
   npm install
   npx expo start -c
   ```
   Tekan `w` untuk membuka di browser, `a` untuk emulator Android, atau scan QR menggunakan **Expo Go**.
