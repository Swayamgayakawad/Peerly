# Peerly 💬

**Connect. Chat. Stay Peer-to-Peer.**

Peerly is an Android-based offline messaging application designed to enable direct communication between nearby devices using Wi-Fi and Bluetooth, without requiring an internet connection or cloud-based messaging servers.

The goal of Peerly is to make local communication simple, fast, and reliable.

## 🚀 Features

- 📱 Android-native application
- 💬 Real-time messaging between connected devices
- 📡 Local device-to-device communication
- 📶 Wi-Fi and Bluetooth connectivity (planned)
- 💾 Local message storage using Room Database
- 🎨 Modern UI built with Jetpack Compose
- 🔒 Private communication without cloud messaging servers

## 🛠️ Tech Stack

| Technology      | Purpose                         |
| --------------- | ------------------------------- |
| Kotlin          | Primary programming language    |
| Jetpack Compose | UI development                  |
| Room Database   | Local message storage           |
| Wi-Fi           | Local network communication     |
| Bluetooth       | Nearby device communication     |
| Android SDK     | Android application development |

## 🏗️ Project Architecture

Peerly is being developed with a modular architecture to keep the UI, messaging logic, database, and networking components separate.

```text
Peerly/
│
├── app/
│   └── src/main/
│       ├── java/
│       │   └── com/example/bulchat/
│       │       ├── ui/
│       │       ├── database/
│       │       ├── network/
│       │       └── ChatManager.kt
│       │
│       └── AndroidManifest.xml
│
└── README.md
```

*Note: This is an illustrative structure. Update it to match your actual project.*

## ⚙️ Requirements

- Android Studio
- Kotlin
- Android SDK
- Android device for testing
- Wi-Fi or Bluetooth hardware

## 📥 Installation

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Peerly.git
```

2. Open the project in Android Studio.

3. Allow Gradle to sync.

4. Connect an Android device.

5. Build and run the application.

## 🗺️ Development Roadmap

- [x] Initial Android project setup
- [x] Basic chat screen UI
- [x] Dark mode theme
- [x] Room Database integration
- [x] Initial ChatManager class
- [x] Device discovery
- [x] Device connection management
- [x] Message sending
- [x] Message receiving
- [x] Real-time message synchronization
- [x] Wi-Fi communication
- [x] Bluetooth communication
- [x] Multi-device communication
- [x] Connection recovery and reliability

## 🔐 Privacy

Peerly aims to support direct local communication without relying on centralized messaging servers.

Security features such as message encryption and secure device authentication are planned for future development.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## 📄 License

This project is intended to be released under the MIT License. A license will apply once the LICENSE file is added.

---

**Peerly – Communication without boundaries.** 💙
