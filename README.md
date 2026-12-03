# 🎬 Movies App

A Flutter-based movie discovery application that allows users to explore movies, discover details, and manage their favorite movies through a clean and user-friendly interface.

The project is built using **Clean Architecture** and **BLoC State Management**, with Firebase integration and local storage to provide a structured and responsive application.

## ✨ Features

- **Authentication:** User registration and login using Firebase Authentication.
- **Google Sign-In:** Sign in using a Google account.
- **Movie Discovery:** Browse and explore movies using the TMDB API.
- **Movie Details:** View information about movies.
- **Favorites:** Add and manage favorite movies with Firebase Firestore.
- **Local Caching:** Store data locally using Hive.
- **Preferences:** Save user preferences using SharedPreferences.
- **Responsive UI:** Adapt the interface to different screen sizes.
- **Navigation:** Organized app navigation using GoRouter.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Framework | Flutter |
| Language | Dart |
| Architecture | Clean Architecture |
| State Management | BLoC / Cubit |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| API Integration | TMDB API, Dio |
| Local Storage | Hive, SharedPreferences |
| Navigation | GoRouter |
| UI | Material Design, Flutter ScreenUtil |

## 🏗️ Architecture

The application follows **Clean Architecture** to separate responsibilities and improve maintainability.

The main architectural layers include:

- **Presentation Layer:** UI screens, widgets, and BLoC state management.
- **Domain Layer:** Business logic, entities, and use cases.
- **Data Layer:** Repositories, data sources, and API/Firebase integration.

This structure helps keep the application organized, scalable, and easier to maintain.

## 📦 Getting Started

### Prerequisites

Before running the project, make sure you have:

- Flutter SDK (3.7.0 or later)
- Dart SDK
- Android Studio or VS Code
- Firebase project configuration
- TMDB API access

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Rawda11-Mohamed/Movies_App.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Movies_App
   ```

3. Install dependencies:

   ```bash
   flutter pub get
   ```

4. Configure Firebase for your application by adding the required Firebase configuration files.

5. Configure your TMDB API key according to the project's API configuration.

6. Run the application:

   ```bash
   flutter run
   ```

## 🔥 Firebase Setup

The application uses Firebase services for authentication and managing user favorites.

Make sure to configure:

- Firebase Authentication.
- Google Sign-In.
- Cloud Firestore.

## 📚 Packages & Dependencies

Some of the main packages used in this project:

- [flutter_bloc](https://pub.dev/packages/flutter_bloc)
- [firebase_auth](https://pub.dev/packages/firebase_auth)
- [cloud_firestore](https://pub.dev/packages/cloud_firestore)
- [google_sign_in](https://pub.dev/packages/google_sign_in)
- [dio](https://pub.dev/packages/dio)
- [hive](https://pub.dev/packages/hive)
- [shared_preferences](https://pub.dev/packages/shared_preferences)
- [go_router](https://pub.dev/packages/go_router)
- [cached_network_image](https://pub.dev/packages/cached_network_image)

## 🎯 Project Goals

This project focuses on applying practical Flutter development concepts, including:

- Implementing Clean Architecture.
- Managing application state using BLoC.
- Integrating REST APIs.
- Working with Firebase services.
- Implementing local data persistence and caching.
- Building maintainable and reusable Flutter components.

## 👩‍💻 Author

**Rawda Mohamed**

- GitHub: [Rawda11-Mohamed](https://github.com/Rawda11-Mohamed)

---

⭐ If you find this project interesting, feel free to explore the repository!
