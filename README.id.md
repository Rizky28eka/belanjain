<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Belanjain: aplikasi toko sepatu dengan keranjang dan notifikasi pesanan

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Belanjain adalah antarmuka toko sepatu yang mencakup seluruh perjalanan belanja, dari splash, masuk, dan daftar sampai daftar produk, detail, keranjang, pencarian, ulasan, notifikasi pesanan, dan profil.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan produk contoh, bukan toko sungguhan.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |   |   |   |
|---|---|---|---|
| <img src="https://i.postimg.cc/sghJxnNN/Jepretan-Layar-2023-06-08-pukul-17-01-36.png" alt="Belanjain 1" width="200" /> | <img src="https://i.postimg.cc/25dFF1md/Jepretan-Layar-2023-06-08-pukul-17-01-44.png" alt="Belanjain 2" width="200" /> | <img src="https://i.postimg.cc/Rhh7BGtG/Jepretan-Layar-2023-06-08-pukul-17-01-48.png" alt="Belanjain 3" width="200" /> | <img src="https://i.postimg.cc/tJchCPtb/Jepretan-Layar-2023-06-08-pukul-17-01-51.png" alt="Belanjain 4" width="200" /> |

Video demo: [Instagram](https://www.instagram.com/p/CtMOqVkhslH/)

## Latar belakang

Kebanyakan tutorial toko berhenti di halaman produk. Proyek ini juga membuat layar yang jarang dibahas, seperti notifikasi status pesanan, pembatalan, dan ulasan, agar alurnya terasa lengkap.

## Fitur

**Akun**
- Splash, masuk, dan daftar.
- Halaman profil.

**Belanja**
- Beranda dan daftar produk dengan pencarian.
- Detail produk dan keranjang.
- Halaman ulasan dan halaman pembatalan.

**Pesanan**
- Notifikasi pesanan diproses, dibatalkan, dan sampai.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=2.19.6 <3.0.0`) |
| Antarmuka | Google Fonts |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.7 (Dart SDK `>=2.19.6 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/belanjain.git
cd belanjain
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
