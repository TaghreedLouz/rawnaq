# Rawnaq — Fashion Store App

A Flutter e-commerce app for a fashion store. Shoppers browse categories and products, choose size and color, check out, and track their orders step by step. The app runs on the store's REST API on the Souqna platform.

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![State](https://img.shields.io/badge/State-GetX-8A2BE2)
![API](https://img.shields.io/badge/Backend-REST%20API-0B5D45)
![i18n](https://img.shields.io/badge/Locales-AR%20%7C%20EN-F59E0B)

## Features

- **Home:** banner slider, categories, featured products, new arrivals and best sellers.
- **Catalog:** products by category, search, filters and sorting.
- **Product details:** image gallery, size and color selection, reviews and similar products.
- **Cart** with quantity controls, coupon code and order summary.
- **Checkout** and an order success screen.
- **My orders** and **order tracking** with a status timeline.
- **Favorites**, **account** (login, sign-up, edit profile) and **store info**.
- The app color comes from the store settings on the server.
- Arabic (RTL, default) and English.

## Tech stack

| Package | Purpose |
|---|---|
| `get` | State management, navigation, dependency injection |
| `http` | REST API calls |
| `get_storage` | Local session storage |
| `cached_network_image` | Product images |
| `flutter_screenutil` | Responsive sizing |
| `intl`, `flutter_localizations` | Prices, dates and localization |
| `url_launcher` | Store contact links |

## Project structure

```text
lib/
├── api/              # API settings and base URL
├── getx_controller/  # app, home, product, product details, cart, favorites, orders, reviews, user
├── models/           # store, home, product, cart, order, review, customer
├── preferences/      # local session storage
├── screen/           # launch, auth, bottom navigation tabs, product, orders, checkout, profile
├── utils/            # colors, helpers, responsive layout
└── widget/           # product card and grid, price, quantity stepper, review card, states
test/                 # model, review and responsive layout tests on real API responses (test/fixtures)
```

## Getting started

```bash
flutter pub get
flutter run
flutter test
```

The API base URL is set in `lib/api/api_settings.dart`.
