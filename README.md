# Cek Cuaca 🌤️
 
Aplikasi ramalan cuaca yang dibuat dengan **React Native Expo**, **TypeScript**, dan **Expo Router**. Data cuaca diambil dari [Open-Meteo](https://open-meteo.com) (gratis, tanpa API key).
 
## Tampilan
 
### Halaman Beranda
 
<img width="305" alt="Halaman beranda aplikasi Cek Cuaca" src="https://github.com/user-attachments/assets/e98d4c91-3efa-4e24-8a67-8e42cc9d5f8f" />
 
## Fitur
 
- Mencari cuaca berdasarkan nama kota
- Menampilkan suhu, kondisi cuaca, dan kecepatan angin
- Indikator loading dan pesan jika kota tidak ditemukan
- Menampilkan cuaca Bandung saat aplikasi pertama dibuka
 
## Unduh Aplikasi (Android)
 
**Link APK:** [Unduh Cek Cuaca](https://expo.dev/accounts/apathyz/projects/weather-app/builds/cf5482f3-ba50-4568-a9a3-4134a9a4418c)
 
## Cara Menjalankan
 
Siapkan [Node.js](https://nodejs.org) versi LTS, lalu jalankan di folder proyek:
 
```bash
npm install
npx expo start
```
 
Setelah itu pilih salah satu:
 
- Tekan `w` untuk membuka di browser
- Tekan `a` untuk membuka di emulator Android
- Pindai QR code dengan aplikasi Expo Go
 
## Langkah Pembuatan
 
1. Buat proyek baru.
 
   ```bash
   npx create-expo-app@latest weather-app
   cd weather-app
   ```
 
2. Kosongkan template bawaan (jawab `n` saat ditanya).
 
   ```bash
   npm run reset-project
   ```
 
3. Pasang ikon.
 
   ```bash
   npx expo install @expo/vector-icons expo-font
   ```
 
4. Buat file `src/services/weatherApi.ts` untuk mengambil data dari API.
5. Ubah `src/app/index.tsx` untuk tampilan utama.
6. Ubah `src/app/_layout.tsx` untuk menyembunyikan header.
7. Jalankan dengan `npx expo start`.
 
## Struktur Folder
 
```
src/
├── app/
│   ├── _layout.tsx      # Pengaturan navigasi
│   └── index.tsx        # Halaman beranda
└── services/
    └── weatherApi.ts    # Pengambilan data cuaca
```
 
## Membuat File APK
 
1. Daftar akun gratis di [expo.dev](https://expo.dev).
2. Login dari terminal.
 
   ```bash
   npx eas-cli@latest login
   ```
 
3. Siapkan konfigurasi build (pilih Android).
 
   ```bash
   npx eas-cli@latest build:configure
   ```
 
4. Ganti isi file `eas.json` menjadi:
 
   ```json
   {
     "build": {
       "preview": {
         "android": {
           "buildType": "apk"
         }
       }
     }
   }
   ```
 
5. Buat APK.
 
   ```bash
   npx eas-cli@latest build -p android --profile preview
   ```
 
6. Setelah selesai, terminal menampilkan link. Buka link itu di HP Android untuk mengunduh dan memasang aplikasi.
 
