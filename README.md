# Nexus POS - Android POS Terminal

![Nexus POS Logo](logo-short.png)

## 🚀 Overview
**Nexus POS** is a modern, high-performance Point of Sale (POS) terminal application designed specifically for Android devices. This mobile extension of the Nexus POS ecosystem provides retail and hospitality businesses with a powerful tool to manage sales, inventory, and receipt printing directly from their Android smartphones or tablets.

Built with cutting-edge Android technologies like **Jetpack Compose** and **Material 3**, this app offers a fluid, intuitive user experience that is both visually stunning and highly functional.

---

## ✨ Key Features
- **🛒 Dynamic POS Terminal**: Real-time cart management with support for multiple categories and live product search.
- **🖨️ Bluetooth Thermal Printing**: Seamless integration with Bluetooth thermal printers for instant receipt generation.
- **🔐 Secure Authentication**: Robust login/logout flows with persistent session management.
- **📊 Sales Tracking**: Instant access to sales history and transaction details.
- **☁️ Cloud Integration**: Real-time synchronization with the Nexus POS Next.js backend for centralized management.
- **🎨 Modern Design**: Clean, responsive UI utilizing Material Design 3 guidelines.

---

## 🛠️ Technology Stack
- **Language**: [Kotlin](https://kotlinlang.org/)
- **UI Framework**: [Jetpack Compose](https://developer.android.com/compose)
- **Design System**: [Material 3](https://m3.material.io/)
- **Networking**: [Retrofit 2](https://square.github.io/retrofit/) & [GSON](https://github.com/google/gson)
- **Image Loading**: [Coil](https://coil-kt.github.io/coil/)
- **Architecture**: MVVM (Model-View-ViewModel)
- **Navigation**: [Navigation Compose](https://developer.android.com/jetpack/compose/navigation)

---

## ⚙️ Getting Started

### Prerequisites
- Android Studio Ladybug (or later) recommended.
- Android SDK 24 (Nougat) or higher.
- A Bluetooth-enabled thermal printer (for printing features).

### Installation
1. **Clone the repository**:
   ```bash
   git clone https://github.com/kkm1991/nexus-pos-android.git
   ```
2. **Open in Android Studio**:
   - Launch Android Studio and select `Open`.
   - Navigate to the `nexus-pos-android` directory.
3. **Sync Gradle**:
   - Wait for the project to sync dependencies.
4. **Run the App**:
   - Select your device/emulator and click the `Run` button.

---

## 📡 Permissions
The application requires the following permissions to function correctly:
- `INTERNET`: For syncing data with the backend API.
- `BLUETOOTH` & `BLUETOOTH_ADMIN`: For printer discovery and communication.
- `BLUETOOTH_SCAN` & `BLUETOOTH_CONNECT`: Required on Android 12+ for seamless printing access.
- `ACCESS_FINE_LOCATION`: Necessary for Bluetooth scanning on older Android versions.

---

## 📁 Project Structure
```text
app/src/main/java/com/nexuspos/app/
├── data/            # Data models, repositories, and API interfaces
│   ├── models/      # Domain models
│   └── remote/      # Network service definitions (Retrofit)
├── ui/              # Screen components and views organized by feature
│   ├── auth/        # Login and registration screens
│   └── dashboard/   # Main POS dashboard and transaction screens
├── utils/           # Utility classes (Bluetooth printing, network monitoring)
└── MainActivity.kt  # Entry point and root navigation setup
```

---

## 🤝 Contributing
Contributions are welcome! If you find any issues or would like to suggest improvements, please feel free to open a pull request or submit an issue.

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

---
*Developed by [kkm1991](https://github.com/kkm1991)*
