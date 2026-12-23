# E-Commerce App (Flutter)

A complete shopping app built with Flutter — product browsing, cart, wishlist, and user accounts in one clean, structured codebase. Built as a portfolio project to demonstrate production-style app architecture for small-business e-commerce.

## Features

- **Home & product listing** — browse products with a clean, scrollable storefront
- **Product detail** — full product view before adding to cart
- **Cart** — add, review, and manage items before checkout
- **Wishlist** — save favourite products for later
- **Login & sign up** — user account flow with session persistence
- **Profile & address** — user profile and delivery address screens

## Tech Stack

- **Flutter & Dart** — one codebase for Android, iOS, and web
- **flutter_bloc** — predictable state management with BLoC
- **http** — REST API integration for product and account data
- **shared_preferences** — local storage for session and preferences

## Project Structure

The code follows a layered structure so features stay easy to extend:

- `lib/Data` — API calls, models, and repositories
- `lib/Domin` / `lib/domain` — business logic and entities
- `lib/Ui` — screens and widgets, organised by feature

## Getting Started

```bash
git clone https://github.com/iasarmangupta-dotcom/e_commrce.git
cd e_commrce
flutter pub get
flutter run
```

Requirements: Flutter SDK (Dart ^3.11.5) and an Android/iOS device or emulator.

## About the Developer

Built by **Arman**, a Flutter developer focused on practical apps for small businesses — e-commerce, productivity, and everyday utility apps.

Open to freelance projects: if you need a shopping app for your business, this project is a working sample of what I can build and customise for you.
