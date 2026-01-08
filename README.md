# 🔧 Flutter Forge - IntelliJ/Android Studio Plugin

<!-- Plugin description -->
Flutter Forge is an IntelliJ Platform plugin that provides a professional UI and a Dart Script Runner to generate production-grade Flutter projects and features. It does not generate Flutter code in Kotlin—Dart scripts are the only generation engine. The plugin offers:

- Dynamic Project Generation with advanced options
- Multiple Architectures: Clean Architecture, MVVM, MVC, GetX
- State Management: BLoC, Cubit, Provider, Riverpod, GetX
- Routing: GoRouter, AutoRoute, Named Routes, GetX
- Dependency Injection: GetIt, Injectable, GetX DI
- Backend Integrations: REST API (Dio), Firebase, Supabase
- Localization & Theme Management
- Responsive Design and Custom Widgets
- Feature Generator, Test Generator, and Utilities

Requirements: Flutter SDK 3.x and Java 17+. The plugin runs on Android Studio / IntelliJ 2024.3+.
<!-- Plugin description end -->

<div align="center">

<img src="https://plugins.jetbrains.com/files/29661/927699/icon/default.svg" alt="Flutter Forge Logo" width="120"/>

**Professional Flutter Project Generation for Android Studio & IntelliJ IDEA**

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Platform](https://img.shields.io/badge/platform-Android%20Studio%20%7C%20IntelliJ-orange.svg)

</div>

---

## 📌 About

**Flutter Forge** is an IntelliJ Platform plugin that brings enterprise-grade Flutter project scaffolding to Android Studio and IntelliJ IDEA. Generate production-ready Flutter projects with advanced architecture patterns, state management, and best practices in seconds.

### 👨‍💻 Created By

**Abdullah Essam** - Flutter & Full-Stack Developer
- 🌐 [abdalluh-essam.com](https://abdalluh-essam.com)
- 💼 [LinkedIn](https://www.linkedin.com/in/abdalluh-essam)
- 🐙 [GitHub](https://github.com/AbdalluhEssam)

---

## 🏗️ Architecture

**CRITICAL**: This plugin uses **Dart scripts as the single source of truth** for all code generation.

```
┌─────────────────────────────────────────────────┐
│              Flutter Forge Plugin               │
├─────────────────────────────────────────────────┤
│  UI Layer (Kotlin)                              │
│  ├── Collects user preferences                  │
│  ├── Validates input                            │
│  └── Shows progress/results                     │
├─────────────────────────────────────────────────┤
│  Dart Script Runner (Kotlin)                    │
│  ├── Detects Flutter/Dart SDK                   │
│  ├── Extracts bundled scripts                   │
│  └── Executes via ProcessBuilder                │
├─────────────────────────────────────────────────┤
│  Dart Scripts (SOURCE OF TRUTH)                 │
│  ├── generate_project.dart                      │
│  ├── generate_feature.dart                      │
│  ├── add_dependency.dart                        │
│  └── ... (14 scripts total)                     │
└─────────────────────────────────────────────────┘
```

**Rule**: If Dart scripts are removed, generation fails. The plugin does NOT generate Flutter code directly.

---

## ✨ Features

### 🚀 Project Generation
- **Dynamic Project Creation** - Interactive UI wizard
- **Multiple Architectures** - Clean Architecture, MVVM, MVC, GetX
- **State Management** - BLoC, Cubit, Provider, Riverpod, GetX
- **Routing Systems** - GoRouter, AutoRoute, Named Routes, GetX
- **Backend Integration** - REST API (Dio), Firebase, Supabase

### 🔧 Additional Tools
- **Feature Generation** - Add features to existing projects
- **Dependency Manager** - Add packages with one click
- **Firebase Setup** - FlutterFire CLI integration
- **App ID Changer** - Update package ID across platforms
- **App Icon Changer** - Set icons for Android & iOS
- **API Integration** - Generate from specifications
- **Test Generator** - Unit and widget test templates

---

## 📋 Requirements

| Requirement | Minimum Version |
|------------|-----------------|
| Android Studio / IntelliJ IDEA | 2024.3+ (Build 243+) |
| Flutter SDK | 3.0.0+ |
| Dart SDK | 3.0.0+ (included with Flutter) |
| Java | 17+ |

---

## 📦 Installation

### From Plugin ZIP

1. Download the plugin ZIP from `build/distributions/`
2. Open **Android Studio** or **IntelliJ IDEA**
3. Go to **Settings/Preferences** → **Plugins**
4. Click the ⚙️ gear icon → **Install Plugin from Disk...**
5. Select the downloaded ZIP file
6. Restart the IDE

### Verify Installation

After restart, you should see:
- **Tools** menu → **🚀 Flutter Forge** submenu
- Right-click in Project Explorer → **Flutter Forge** options

---

## 🚀 Usage

### Generate New Project

1. **Tools** → **Flutter Forge** → **🚀 Generate New Project**
2. Fill in the configuration:
   - **Project Name**: lowercase with underscores (e.g., `my_app`)
   - **Project Location**: Where to create the project
   - **Organization**: Reverse domain (e.g., `com.example`)
   - **Architecture**: Choose your pattern
   - **State Management**: Select your preferred solution
   - **Features**: Enable optional features
3. Click **🚀 Generate Project**
4. Wait for generation to complete (2-5 seconds)

### Generate Feature (Existing Project)

1. Open a Flutter Forge project (has `.flutter_forge_config`)
2. **Tools** → **Flutter Forge** → **⚡ Generate Feature**
3. Enter feature name (e.g., `auth`, `profile`)
4. Feature is added to `lib/features/`

### Other Actions

| Action | Location | Description |
|--------|----------|-------------|
| Add Dependency | Tools → Flutter Forge | Add packages to pubspec.yaml |
| Change App ID | Tools → Flutter Forge | Update package ID |
| Change App Icon | Tools → Flutter Forge | Set app icons |
| Firebase Setup | Tools → Flutter Forge | Configure Firebase |
| Generate Tests | Tools → Flutter Forge | Create test templates |
| Generate API | Tools → Flutter Forge | Generate API integration |

---

## 🏛️ Supported Architectures

| Architecture | Best For | Structure |
|-------------|----------|-----------|
| **Clean Architecture** | Enterprise apps, large teams | Presentation → Domain → Data |
| **MVVM** | UI-heavy apps, reactive UIs | Model → View → ViewModel |
| **MVC** | Simple projects, prototypes | Model → View → Controller |
| **GetX Pattern** | Rapid development, startups | All-in-one solution |

---

## 📁 Generated Project Structure

```
my_app/
├── lib/
│   ├── core/
│   │   ├── api/           # API client & interceptors
│   │   ├── theme/         # App theming
│   │   ├── routes/        # Navigation
│   │   ├── di/            # Dependency injection
│   │   └── widgets/       # Reusable components
│   │
│   ├── features/
│   │   └── [feature]/
│   │       ├── presentation/
│   │       ├── domain/
│   │       └── data/
│   │
│   └── main.dart
│
├── assets/
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   └── lang/
│
├── test/
├── pubspec.yaml
└── .flutter_forge_config   # Project metadata
```

---

## 🔍 Troubleshooting

### "Dart SDK not found"

**Solution**: Ensure Flutter is installed and in your PATH:
```bash
flutter --version
dart --version
```

Add Flutter to PATH if needed:
```bash
export PATH="$PATH:/path/to/flutter/bin"
```

### "Flutter Forge config not found"

**Cause**: Trying to generate a feature in a non-Flutter Forge project.

**Solution**: The project must have been created with Flutter Forge, or manually create `.flutter_forge_config`.

### Plugin Actions Not Showing

**Solution**:
1. Verify plugin is installed (Settings → Plugins)
2. Restart IDE
3. Check IDE version (requires 2024.3+)

### Generation Fails

**Check**:
1. Flutter SDK is accessible
2. Project path has write permissions
3. Project name follows Dart conventions (lowercase, underscores)

---

## 🛠️ Building from Source

### Prerequisites
- JDK 17+
- IntelliJ IDEA (for development)

### Build Commands

```bash
# Clean and build
./gradlew clean build

# Generate plugin ZIP
./gradlew buildPlugin

# Run in test IDE
./gradlew runIde
```

### Output Location
- Plugin ZIP: `build/distributions/flutter-forge-plugin-1.0.0.zip`

---

## 📜 License

MIT License - See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- Flutter & Dart teams
- IntelliJ Platform SDK
- BLoC, Provider, GetX communities
- All contributors

---

<div align="center">

**Made with ❤️ by Abdullah Essam**

[Report Bug](https://github.com/AbdalluhEssam/flutter-forge/issues) • [Request Feature](https://github.com/AbdalluhEssam/flutter-forge/issues)

</div>
