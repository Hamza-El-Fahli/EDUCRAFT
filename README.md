# 📱 EDUCRAFT — Student Mobile Application

[![Repository](https://img.shields.io/badge/GitHub-EDUCRAFT-blue?logo=github)](https://github.com/Hamza-El-Fahli/EDUCRAFT)
[![Web & Server](https://img.shields.io/badge/Web_&_Backend-Educraft__Server-orange?logo=next.js)](https://github.com/Hamza-El-Fahli/Educraft_Server)
[![Framework](https://img.shields.io/badge/React_Native-Cross--Platform-61DAFB?logo=react)](https://reactnative.dev/)

**EDUCRAFT** is the cross-platform mobile client (iOS & Android) for the **EDUCRAFT E-Learning Platform**, developed as a Final Year Project (*Projet de Fin d'Études - PFE*) for **Groupe EFET** (*École Française d'Enseignement Technique*).

Built with **React Native**, this mobile application empowers students to access their courses, study PDF/video lessons, take sequential chapter quizzes, and track their gamified learning statistics anytime, anywhere.

> 🌐 Looking for the Web Portal (Students & Professors) and Express.js/MariaDB backend? Check out [Educraft_Server](https://github.com/Hamza-El-Fahli/Educraft_Server).

---

## 📋 Table of Contents

- [Key Features](#-key-features)
- [App Screens & User Flow](#-app-screens--user-flow)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Credits](#-project-credits)

---

## ✨ Key Features

- **Mobile Learning (M-Learning):** Study on the go with a native mobile interface designed for iOS and Android devices.
- **Personalized Student Dashboard:** Quick access to enrolled courses (e.g., *CCNA 1*, *CCNA 2*), active modules, and a **"Continue"** shortcut to resume learning immediately.
- **Gamified Student Profile & Statistics:** Stay motivated with built-in learning metrics:
  - 🔥 **Day Streak** counter
  - ⚡ **Total XP** earned
  - ❄️ **League** standing (e.g., *Snowball League*)
  - 🏅 **Top 3 Finisher** badges
- **Interactive Chapter & Lesson Viewer:** Browse course modules, open chapter resources (**PDF** documents and **Videos**), and review materials directly on mobile.
- **Sequential MCQ Quizzes:** Test chapter knowledge with interactive multiple-choice questions, progress bars, instant feedback, and sequential quiz unlocking (completing Quiz 1 unlocks Quiz 2, etc.).

---

## 📲 App Screens & User Flow

1. **Authentication (`Login` / `Register`):** Secure login using student email and password via JWT authentication.
2. **Home Screen:** Displays a personalized greeting, current course progress card with a *Continue* button, and quick-access module icons.
3. **Module & Chapter View:** Lists chapters within a selected module along with lesson icons and quiz status indicators (Completed `✓`, Unlocked `○`, Locked `🔒`).
4. **Lesson Reader:** Integrated document/media viewer for reading chapter PDFs and tutorials.
5. **Quiz Interface:** Step-by-step multiple-choice questions with a top progress indicator and instant result evaluation.
6. **Profile & Stats Screen:** Displays student identity (*Academic Year*, *Filière* such as TSSRI), account settings, and gamification stats.

---

## 🛠️ Tech Stack

| Technology | Description |
| :--- | :--- |
| **React Native** | Cross-platform mobile framework for iOS and Android. |
| **JavaScript / TypeScript** | Core application logic and UI components. |
| **JWT (JSON Web Tokens)** | Secure session management with the backend API. |
| **REST API (Express.js)** | Connects to [Educraft_Server](https://github.com/Hamza-El-Fahli/Educraft_Server) for user data, courses, quizzes, and PDF/video assets. |

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [Android Studio](https://developer.android.com/studio) (for Android emulator/device) and/or [Xcode](https://developer.apple.com/xcode/) (for iOS simulator/device on macOS)
- A running instance of the [Educraft_Server](https://github.com/Hamza-El-Fahli/Educraft_Server) backend API

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Hamza-El-Fahli/EDUCRAFT.git
   cd EDUCRAFT
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Backend API Endpoint**
   - Update your API base URL configuration (e.g., `.env` or API config file) to point to your running `Educraft_Server` instance:
     ```env
     API_URL=http://<YOUR_SERVER_IP>:5000
     ```
   *(Note: When testing on a physical device or Android emulator, use your machine's local network IP address rather than `localhost`.)*

4. **Run the Mobile App**
   - **Start Metro Bundler:**
     ```bash
     npx react-native start
     ```
   - **Run on Android:**
     ```bash
     npx react-native run-android
     ```
   - **Run on iOS (macOS only):**
     ```bash
     cd ios && pod install && cd ..
     npx react-native run-ios
     ```

---

## 🎓 Project Credits

- **Author:** Hamza El Fahli
- **Supervisor (*Encadrant*):** M. Abdelilah El Moudni
- **Institution:** Groupe EFET — *École Française d'Enseignement Technique*
- **Program (*Filière*):** *Technicien Spécialisé en Systèmes et Réseaux Informatiques (TSSRI)*
- **Academic Year:** 2023 – 2024
