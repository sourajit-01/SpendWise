<h1 align="center">💰 SpendWise</h1>

<p align="center">
  <a href="https://github.com/sourajit-01/SpendWise/releases/download/v1.0.0/SpendWise.apk"><img alt="Download APK" src="https://img.shields.io/badge/Download-APK-34A853?style=for-the-badge&amp;logo=android&amp;logoColor=white"></a>
  <img alt="Version" src="https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&amp;logo=flutter&amp;logoColor=white">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&amp;logo=dart&amp;logoColor=white">
  <img alt="Local storage" src="https://img.shields.io/badge/Storage-SharedPreferences-7C3AED?style=for-the-badge">
</p>

<p align="center">
  <b>Track your money. Organize your tasks. Stay in control.</b>
</p>

<p align="center">
  A clean and simple Flutter application for managing daily expenses and tasks in one place.
</p>

---

## ✨ Overview

**SpendWise** is a Flutter-based personal productivity app that combines **expense tracking** and **To-Do management** into a single, easy-to-use interface.

Track where your money goes, organize your daily tasks, and get a quick overview of your spending and productivity through the built-in dashboard.

The application uses **local storage**, so your expenses and tasks remain available when you reopen the app.

---

## 🚀 Features

### 💸 Expense Tracker

- Add expenses with title, amount, category, and date
- Categorize expenses into:
  - 🍔 Food
  - 🚗 Transport
  - 🎮 Fun
- View total spending
- View today's spending
- Filter expenses by date
- Swipe left to delete expenses
- Validation for invalid titles and amounts

### ✅ To-Do List

- Add daily tasks
- Mark tasks as completed
- Track completed vs total tasks
- Swipe left to delete tasks
- Prevent empty tasks from being added
- Automatically track when tasks were created

### 📊 Dashboard

Get a quick overview of your activity with:

| Metric | Description |
|---|---|
| 💰 Total Spent | Total amount spent across all expenses |
| 📅 Today's Spending | Amount spent today |
| ✅ Tasks Done | Completed tasks compared to total tasks |
| 📋 Tasks Added Today | Tasks created today |

---

## 💾 Local Data Persistence

SpendWise uses **SharedPreferences** to store expense and To-Do data locally.

Data is converted to JSON before being stored and restored when the application starts.

This means your data can persist between app sessions without requiring a backend or database.

---

## 🎨 UI & Design

SpendWise uses Flutter's **Material 3** design system with:

- Clean and minimal interface
- Google Poppins typography
- Reusable UI components
- Responsive layouts
- Date pickers and dropdown controls
- Swipe-to-delete interactions
- Dashboard metric cards

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Flutter** | Application framework |
| **Dart** | Programming language |
| **Material 3** | UI & design system |
| **SharedPreferences** | Local data persistence |
| **Intl** | Date formatting |
| **Google Fonts** | Typography |
| **Cupertino Icons** | Icon support |

---

## 📲 Android APK

[**Download SpendWise APK**](https://github.com/sourajit-01/SpendWise/releases/download/v1.0.0/SpendWise.apk) · [GitHub Releases](https://github.com/sourajit-01/SpendWise/releases)

This is a debug-signed Android testing release.

## 💻 Run locally

```bash
git clone https://github.com/sourajit-01/SpendWise.git
cd SpendWise
flutter pub get
flutter run
```

To generate an Android APK, run `flutter build apk --release`.

## 📂 Project Structure

```text
lib/
│
├── main.dart
│
├── models/
│   ├── expense.dart
│   └── todo.dart
│
├── screens/
│   ├── expense_screen.dart
│   ├── todo_screen.dart
│   └── dashboard_screen.dart
│
└── widgets/
    ├── dashboard_metric_card.dart
    ├── expense_card.dart
    └── todo_tile.dart

assets/
└── logo.png
```

## 🤝 Connect

Developed by **Sourajit Mukherjee**.

[GitHub](https://github.com/sourajit-01) · [Developer Portfolio](https://sourajit-dev.vercel.app/)

<p align="center">
  🚀 Made using Flutter &amp; Dart
</p>
