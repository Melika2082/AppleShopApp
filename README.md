# Apple Shop

A Persian-language **e-commerce application** built with **Flutter**, following a clean architecture with **Bloc** and dependency injection.

## Overview

Apple Shop lets users browse a product catalog grouped by category, view product details with images and variants, manage a shopping cart, and view their account â all in a fully RTL interface with Persian typography.

## Key Features

- ð  Home screen with a **banner slider** and horizontally scrollable **category chips**
- ðï¸ Product list and **product detail** screens (multiple images, variants, prices)
- ð§º Shopping **cart** screen with item management
- ð¤ **Profile** and **login** screens
- ð Remote data over a REST API using **Dio**
- ð¾ Session persistence with **shared_preferences**
- ð¨ Custom blue design system, RTL layout, Persian fonts (Gilroy, Dana, Shabnam)

## Architecture

The app is organized in layers with the **Bloc** state-management pattern:

| Layer | Location | Role |
|---|---|---|
| State management | `lib/bloc/` | Home, Product, Category and Authentication blocs (events + states) |
| Data sources | `lib/data/datasource/` | Remote data sources (Dio) |
| Repositories | `lib/data/repository/` | Repository layer |
| Models | `lib/data/model/` | Product, banner, category, variant models |
| UI | `lib/screens/`, `lib/widgets/` | Screens and reusable widgets |
| Dependency injection | `lib/di/` | GetIt service locator |

## Technologies

- **Flutter / Dart**
- **flutter_bloc / bloc** â state management
- **get_it** â dependency injection
- **dartz** â functional helpers (Either)
- **dio** â HTTP client
- **cached_network_image** â image loading
- **shared_preferences** â local storage
- **smooth_page_indicator**, **dotted_line** â UI details

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/AppleShopApp.git
cd AppleShopApp
flutter pub get
flutter run
```

> The app loads its catalog from a public demo REST API (startflutter.ir), so an internet connection is required.

## Project Structure

```
lib/
âââ bloc/           # Blocs, events and states
âââ constants/      # Shared constants (colors)
âââ data/           # Datasources, repositories and models
âââ di/             # Dependency injection container
âââ screens/        # App screens
âââ util/           # Helpers (exceptions, auth manager)
âââ widgets/        # Reusable widgets
âââ main.dart
```
