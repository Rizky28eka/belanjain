<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Belanjain: sneaker shop app with cart and order notifications

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Belanjain is a sneaker shop interface that covers the whole shopping trip, from splash, login and register to the product list, detail, cart, search, rating, order notifications and profile.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample products, not a store.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |   |   |
|---|---|---|---|
| <img src="https://i.postimg.cc/sghJxnNN/Jepretan-Layar-2023-06-08-pukul-17-01-36.png" alt="Belanjain 1" width="200" /> | <img src="https://i.postimg.cc/25dFF1md/Jepretan-Layar-2023-06-08-pukul-17-01-44.png" alt="Belanjain 2" width="200" /> | <img src="https://i.postimg.cc/Rhh7BGtG/Jepretan-Layar-2023-06-08-pukul-17-01-48.png" alt="Belanjain 3" width="200" /> | <img src="https://i.postimg.cc/tJchCPtb/Jepretan-Layar-2023-06-08-pukul-17-01-51.png" alt="Belanjain 4" width="200" /> |

Demo video: [Instagram](https://www.instagram.com/p/CtMOqVkhslH/)

## Background

Most shop tutorials stop at the product page. This project slices the less glamorous screens too, such as order status notifications, cancellation and rating, so the flow feels complete.

## Features

**Account**
- Splash, login and register.
- Profile page.

**Shopping**
- Home and product list with search.
- Product detail and cart.
- Rating page and cancellation page.

**Orders**
- Notifications for processed, cancelled and arrived orders.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.19.6 <3.0.0`) |
| Interface | Google Fonts |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.7 (Dart SDK `>=2.19.6 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/belanjain.git
cd belanjain
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
