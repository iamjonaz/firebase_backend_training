# Firebase Backend Training

Aplikasi Flutter Firebase Auth dengan backend PHP untuk mengirim notifikasi FCM.

## Fitur

- Login email/password dengan Firebase Auth
- Dashboard user dan logout
- FCM token tampil di aplikasi
- Notifikasi foreground dan background
- Backend PHP pengirim FCM HTTP v1

## Menjalankan aplikasi

```bash
flutter pub get
flutter run
```

## Menjalankan backend PHP

1. Taruh `service-account.json` di folder `backend/php/`.
2. Jalankan:

```bash
cd backend/php
php -S localhost:8000
```

3. Buka `http://localhost:8000`.
4. Paste FCM token dari aplikasi, isi judul dan isi pesan, lalu kirim.

## Catatan keamanan

`service-account.json` adalah kunci rahasia Firebase. File tersebut hanya disimpan lokal dan tidak di-commit ke GitHub.
