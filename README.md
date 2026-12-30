<div align="center">

# Smart Home AI (Companion Flutter App)
### Next-Generation Cross-Platform IoT Controller & Ambient Intelligence Dashboard

[![Flutter](https://img.shields.io/badge/Flutter-3.x%20%7C%20Dart%203.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime%20Database-FFA611?logo=firebase&logoColor=white)](https://firebase.google.com/)
[![State Management](https://img.shields.io/badge/State-Riverpod%20%2B%20Provider-546E7A?logo=dart&logoColor=white)](https://riverpod.dev/)
[![Local Storage](https://img.shields.io/badge/Offline%20Cache-Hive-F57C00?logo=hive&logoColor=white)](https://pub.dev/packages/hive)
[![Platform Support](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Windows-blue?logo=google&logoColor=white)](https://flutter.dev/)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

<p align="center">
  A cross-platform cross-platform Flutter application engineered to serve as the unified mobile/desktop dashboard for the <b>Slick_Sync</b> and <b>MultiModeControlSystem</b> IoT ecosystem.
</p>

</div>


## Project at a glance

**Cross-platform smart-home companion application**

Provides a Flutter dashboard for device controls, room views, voice interaction and Firebase or local REST connectivity.

| Area | Summary |
| --- | --- |
| Technology | Flutter · Dart · Firebase · Riverpod · Hive |
| Status | Portfolio / engineering prototype |
| Reproduce | Follow the setup and validation instructions below. |

### Validation and responsible use

Platform builds, synchronization latency and offline behavior require device-level validation. Cached UI state does not guarantee physical device state.


---

## 📌 Application Architecture

The application adopts a feature-driven clean architecture that combines **Riverpod** for dependency injection and **Provider** for reactive UI controller bindings, backed by **Firebase Realtime Database** for cloud state synchronization and **Hive** for resilient offline state persistence.

```
+---------------------------------------------------------------------------------------------------+
|                                      PRESENTATION LAYER (UI)                                      |
|                                                                                                   |
|  [ Auth Screen ]   [ Room Dashboard ]   [ Voice Assistant ]   [ Web Bridge ]   [ Settings Screen ] |
|  Login / Register  Device Cards & Sliders Acoustic Waveform   REST IP Hub      MQTT & Profiles    |
+----------|------------------|-------------------|-------------------|-------------------|---------+
           |                  |                   |                   |                   |
           v                  v                   v                   v                   v
+---------------------------------------------------------------------------------------------------+
|                                    CONTROLLERS & STATE BUS                                        |
|                                                                                                   |
|  • AuthController        • HomeController          • VoiceController     • GestureController      |
|  • DeviceController      • WebController           • AutomationController• SettingsController     |
+---------------------------------------------|-----------------------------------------------------+
                                              |
                                              v
+---------------------------------------------------------------------------------------------------+
|                                DOMAIN REPOSITORIES & DATA LAYER                                   |
|                                                                                                   |
|    +-----------------------------+   +-----------------------------+   +---------------------+    |
|    | Firebase Realtime Database  |   | Dio REST API Client         |   | Hive Storage Engine |    |
|    | Bidirectional Cloud Stream  |   | Local Flask & ESP Endpoints |   | Offline Token/State |    |
|    +-----------------------------+   +-----------------------------+   +---------------------+    |
+---------------------------------------------------------------------------------------------------+
```

---

## ⚡ Key Capabilities & Highlights

### 1. Room-by-Room Ambient Dashboard
- Dynamically organizes connected appliances across custom zones (**Living Room**, **Bedroom**, **Kitchen**, **Office**).
- Real-time power consumption metrics and load status indicators.

### 2. Stepless Circular Intensity & Dimmer Controls
- Custom `CircularSlider` widget delivering intuitive $0\text{--}100\%$ continuous adjustment for ceiling fans and AC phase dimmers.
- Haptic and visual feedback with instant optimistic UI rendering.

### 3. Real-Time Cloud Synchronization (Firebase RTDB)
- Synchronizes with Firebase Realtime Database nodes (`/devices/*`).
- Instant bi-directional state reflection between physical wall switches, hardware microcontrollers (ESP8266), computer vision triggers, and mobile UI.

### 4. Interactive Voice Assistant Screen
- Live acoustic waveform animation for voice ingestion.
- Natural speech command parsing (e.g. *"Turn on the kitchen bulb"*, *"Dim the living room light to 50%"*).

### 5. Local REST / ESP8266 Direct Control Bridge
- Embedded `WebController` allowing direct local-network HTTP communication with the Python/Flask backend and ESP8266 REST endpoints without internet dependency.

### 6. Fluid Micro-Animations & Design System
- Built with Google Fonts, **Lottie** vector animations, **Shimmer** placeholder loading states, and **AnimateDo** staggered entrances.

---

## 📂 Project Structure

```
first_game/
│
├── lib/
│   ├── main.dart                      # App entrypoint, MultiProvider setup, Firebase initialization
│   ├── firebase_options.dart          # Multi-platform Firebase configuration
│   │
│   ├── core/                          # Cross-cutting foundational modules
│   │   ├── constants/                 # App dimensions, strings, and asset keys
│   │   ├── network/                   # Dio HTTP client configuration & interceptors
│   │   ├── providers/                 # Riverpod repository and service providers
│   │   ├── services/                  # Hive storage service & token managers
│   │   └── theme/                     # Light/Dark modern design system & color palettes
│   │
│   ├── features/                      # Domain feature modules
│   │   ├── auth/                      # Authentication screen & AuthController
│   │   ├── automation/                # Smart routine triggers & AutomationController
│   │   ├── devices/                   # Device models, repository, and DeviceController
│   │   ├── gesture_control/           # Hand gesture status screen & GestureController
│   │   ├── home/                      # Dashboard UI, RoomSelector, and HomeController
│   │   ├── settings/                  # Connection profiles, IP config, SettingsController
│   │   ├── voice_control/             # Interactive voice assistant screen & speech services
│   │   └── web_control/               # Direct LAN/REST dashboard & WebController
│   │
│   ├── routes/                        # App route definitions and dynamic route generator
│   └── shared/                        # Reusable UI components (CircularSlider, DeviceCard, CustomButton)
│
├── android/                           # Android native runner & Gradle build configs
├── ios/                               # iOS native runner & Podfile
├── windows/                           # Windows Win32 C++ desktop runner
├── pubspec.yaml                       # Dependency declarations and asset links
└── README.md                          # Comprehensive technical documentation
```

---

## 🚀 Getting Started & Build Instructions

### 1. Prerequisites
- **Flutter SDK:** `^3.11.1` or higher
- **Dart SDK:** Included with Flutter
- **Android Studio** (for Android build) / **Visual Studio** (with C++ Desktop development workload for Windows build)

### 2. Clone & Install Dependencies
```bash
# Clone the repository
git clone https://github.com/SambhavRaj18/first_project-main.git
cd first_project-main/first_game

# Fetch Flutter packages
flutter pub get
```

### 3. Run on Connected Device / Emulator
```bash
# List available target devices
flutter devices

# Run on Windows Desktop
flutter run -d windows

# Run on connected Android device / emulator
flutter run -d android
```

### 4. Build Production Release Binaries
```bash
# Build Android APK
flutter build apk --release

# Build Android App Bundle (AAB)
flutter build appbundle --release

# Build Windows Desktop Executable
flutter build windows --release
```

---

## 📱 Tech Stack & Packages

| Package | Purpose |
| :--- | :--- |
| `firebase_core` & `firebase_database` | Real-time cloud database synchronization |
| `flutter_riverpod` & `provider` | Reactive state management and dependency injection |
| `hive_flutter` | Fast, lightweight NoSQL key-value offline storage |
| `dio` | Robust HTTP client for local LAN and REST endpoints |
| `lottie` & `animate_do` | Rich vector micro-animations and choreographed UI transitions |
| `google_fonts` | Modern typography styling |
| `shimmer` | Elegant content placeholder loading animations |

---

## 📜 License

This project is licensed under the [MIT License](LICENSE). Developed by [Sambhav Raj](https://github.com/SambhavRaj18).
