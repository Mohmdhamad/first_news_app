# News App 📰

A modern, feature-rich news application built with Flutter that delivers real-time news from multiple categories including Business, Sports, and Science. Stay updated with the latest headlines from around the world with a beautiful, responsive UI and seamless user experience.

## 📸 Screenshots

> Add your app screenshots here to showcase the UI

## 🌟 Project Overview

News App is a cross-platform mobile application that aggregates news from various sources using the NewsAPI. The app provides users with curated news content across different categories, with features like article search, theme switching, and in-app article viewing through WebView.

## 🚀 Features

- 📱 **Multi-Category News** - Browse news across Business, Sports, and Science categories
- 🔍 **Real-time Search** - Search for specific news articles and topics
- 🌓 **Dark/Light Theme** - Toggle between dark and light themes with persistent preference
- 📖 **In-App Browser** - Read full articles without leaving the app using WebView
- 🔄 **Pull to Refresh** - Stay updated with the latest news
- 💾 **Theme Persistence** - App remembers your theme preference
- 🎨 **Material Design** - Clean and modern UI following Material Design principles
- ⚡ **Fast & Responsive** - Optimized performance with efficient state management
- 🌐 **Cross-Platform** - Works seamlessly on Android, iOS, and Web

## 🛠️ Tech Stack

- **Framework:** Flutter 3.7.0+
- **Language:** Dart 3.7.0
- **State Management:** BLoC (Business Logic Component) 9.0.0
- **HTTP Client:** Dio 5.8.0+1
- **Local Storage:** Shared Preferences 2.5.2
- **WebView:** WebView Flutter 4.10.0
- **API:** [NewsAPI](https://newsapi.org/)

### Additional Packages:

- `flutter_bloc: ^9.1.0` - State management solution
- `conditional_builder_null_safety: ^0.0.6` - Conditional widget rendering
- `hexcolor: ^3.0.1` - Hex color support for theming
- `cupertino_icons: ^1.0.8` - iOS style icons

## 🏗️ Architecture

The project follows a clean architecture pattern with BLoC for state management and separation of concerns:

```
lib/
├── layout/
│   └── news_layout.dart              # Main app layout with navigation
├── modules/
│   ├── business/
│   │   └── business_screen.dart      # Business news screen
│   ├── sports/
│   │   └── sports_screen.dart        # Sports news screen
│   ├── science/
│   │   └── science_screen.dart       # Science news screen
│   ├── search/
│   │   └── search_screen.dart        # Search functionality
│   └── web_view/
│       └── web_view.dart             # In-app browser
├── shared/
│   ├── components/
│   │   ├── components.dart           # Reusable UI components
│   │   └── constants.dart            # App constants
│   ├── cubit/
│   │   ├── cubit.dart                # News business logic
│   │   ├── states.dart               # News states
│   │   ├── theme_cubit.dart          # Theme management
│   │   ├── theme_states.dart         # Theme states
│   │   └── bloc_observer.dart        # BLoC event observer
│   ├── network/
│   │   ├── local/
│   │   │   └── cache_helper.dart     # Local storage helper
│   │   └── remote/
│   │       └── dio_helper.dart       # API client helper
│   └── styles/
│       ├── colors.dart               # Color definitions
│       ├── styles.dart               # Text styles
│       └── themes.dart               # Theme configurations
└── main.dart                         # App entry point
```

### Architectural Layers:

1. **Presentation Layer** - UI screens and widgets
2. **Business Logic Layer** - BLoC cubits for state management
3. **Data Layer** - API integration and local storage
4. **Shared Resources** - Reusable components, themes, and utilities

## 📂 Folder Structure

```
first_news_app/
├── android/                  # Android platform files
├── ios/                     # iOS platform files
├── lib/                     # Main application code
│   ├── layout/             # App layout structure
│   ├── modules/            # Feature modules
│   ├── shared/             # Shared resources
│   │   ├── components/    # Reusable widgets
│   │   ├── cubit/         # State management
│   │   ├── network/       # API & storage
│   │   └── styles/        # Themes & styles
│   └── main.dart           # Entry point
├── test/                    # Unit and widget tests
├── web/                     # Web platform files
├── macos/                   # macOS platform files
├── pubspec.yaml            # Package dependencies
└── analysis_options.yaml   # Linter configuration
```

## 🎯 BLoC States

### News States:
- `NewsInitialState` - Initial app state
- `NewsBottomNavBarState` - Navigation state changes
- `GetBusinessLoadingState` / `GetBusinessSuccessState` / `GetBusinessErrorState`
- `GetSportsLoadingState` / `GetSportsSuccessState` / `GetSportsErrorState`
- `GetScienceLoadingState` / `GetScienceSuccessState` / `GetScienceErrorState`
- `GetSearchLoadingState` / `GetSearchSuccessState` / `GetSearchErrorState`

### Theme States:
- `AppInitialState` - Initial theme state
- `AppChangeThemeMode` - Theme toggle state

## 🔌 API Integration

The app uses [NewsAPI](https://newsapi.org/) for fetching news articles:

```dart
// Example API endpoint
https://newsapi.org/v2/top-headlines?country=us&category=business&apiKey=YOUR_API_KEY
```

**Categories supported:**
- Business
- Sports
- Science

**API Features:**
- Top headlines by category
- Search across all articles
- Country-specific news

## 🚦 How to Run the Project

### Prerequisites

- Flutter SDK 3.7.0 or higher
- Dart 3.7.0 or higher
- Android Studio / VS Code with Flutter extensions
- An emulator or physical device
- NewsAPI key (Get yours at [newsapi.org](https://newsapi.org/))

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/news-app.git
   cd news-app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure API Key**

   Replace the API key in `lib/shared/cubit/cubit.dart`:
   ```dart
   'apiKey': 'YOUR_API_KEY_HERE'
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

5. **Build for specific platform**
   ```bash
   # Android
   flutter build apk
   
   # iOS
   flutter build ios
   
   # Web
   flutter build web
   ```

## 🧪 Testing

Run the test suite using:

```bash
flutter test
```

The project includes widget tests in the `test/` directory.

## 🎨 Theme System

The app features a comprehensive theming system with:

- **Light Theme** - Clean white background with deep orange accents
- **Dark Theme** - Modern dark gray (#333739) with deep orange accents
- **Persistent Storage** - Theme preference saved locally
- **Smooth Transitions** - Seamless theme switching

## 💡 State Management Flow

1. User interacts with UI (navigation, search, theme toggle)
2. UI triggers Cubit method
3. Cubit makes API call via DioHelper
4. Cubit emits loading/success/error states
5. BlocConsumer rebuilds UI with new state
6. Theme changes saved to SharedPreferences

## 🌐 Networking

### DioHelper Configuration:
```dart
BaseOptions(
  baseUrl: 'https://newsapi.org/',
  receiveDataWhenStatusError: true,
)
```

### Features:
- Error handling
- Query parameter support
- Response parsing
- Status error handling

## 📱 Supported Platforms

- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ macOS

## 🔮 Future Improvements

- [ ] Add more news categories (Technology, Entertainment, Health)
- [ ] Implement bookmark/favorite articles feature
- [ ] Add offline mode with cached articles
- [ ] Include push notifications for breaking news
- [ ] Add article sharing functionality
- [ ] Implement user preferences for news sources
- [ ] Add pagination for infinite scrolling
- [ ] Include news source filtering
- [ ] Add multi-language support
- [ ] Implement article comments/discussions
- [ ] Add reading history tracking
- [ ] Include text-to-speech for articles
- [ ] Add news categorization with ML
- [ ] Implement personalized news feed
- [ ] Add widget for home screen

## 🔐 API Key Security

**Important:** Never commit your API key to public repositories. Consider:

- Using environment variables
- Adding API key to `.gitignore`
- Using Flutter's `--dart-define` for secure key storage
- Implementing backend proxy for production apps

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).


## 🙏 Acknowledgments

- [NewsAPI](https://newsapi.org/) for providing the news data
- Flutter team for the amazing framework
- BLoC library maintainers
- The Flutter community for continuous support

## 📝 Notes

- Free NewsAPI tier allows 100 requests per day
- Some articles may have limited preview content
- Images may not be available for all articles
- API responses depend on source availability

---

⭐ **Star this repo if you find it helpful!**

💬 **Feel free to reach out for questions or suggestions!**

🐛 **Found a bug? Please open an issue!**