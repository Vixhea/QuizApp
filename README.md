# 🧠 QuizMaster — Android Quiz Application

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white"/>
  <img src="https://img.shields.io/badge/Language-Java-F89820?style=for-the-badge&logo=java&logoColor=white"/>
  <img src="https://img.shields.io/badge/Min%20SDK-30-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Target%20SDK-36-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Version-1.0-green?style=for-the-badge"/>
</p>

> A feature-rich Android quiz application built in Java that lets users test their knowledge across multiple categories with different difficulty levels, track their progress, and review their quiz history.

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [App Architecture](#-app-architecture)
- [Screenshots](#-screenshots)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Activities & Screens](#-activities--screens)
- [Quiz Categories](#-quiz-categories)
- [How It Works](#-how-it-works)
- [License](#-license)

---

## ✨ Features

- 🔐 **User Registration & Authentication** — Simple local user account system
- 🏠 **Home Dashboard** — Displays username, level, points, and daily streak
- 📚 **6 Quiz Categories** — General Knowledge, Science, History, Technology, Sports, Geography
- 🎯 **3 Difficulty Levels** — Easy, Medium, Hard for each category
- ⏱️ **Timed Quiz Sessions** — Challenge yourself against the clock
- 📊 **Detailed Results** — Score breakdown after each quiz
- 🔍 **Review Answers** — Go back and see which answers were right or wrong
- 🗂️ **Quiz History** — Track all past quiz attempts
- 👤 **Profile Page** — View your stats, level, and achievements
- 🔥 **Daily Streak Tracker** — Encourages daily play with streak counter
- 🌙 **Day/Night Theme Support** — Adapts to system theme

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| **Java** | Primary programming language |
| **Android SDK** | Platform APIs (min SDK 30, target SDK 36) |
| **AndroidX AppCompat** | Backward-compatible UI components |
| **Material Design 3** | UI components & theming |
| **ConstraintLayout** | Responsive UI layouts |
| **RecyclerView** | Efficient list rendering (categories, history) |
| **CardView** | Card-based UI elements |
| **Gson** | JSON serialization/deserialization for data storage |
| **Gradle (Kotlin DSL)** | Build system |

---

## 🏗️ App Architecture

The app follows a straightforward **Activity-based** architecture with helper Manager classes for business logic separation:

```
┌─────────────────────────────────┐
│        Presentation Layer        │
│   Activities + XML Layouts       │
└────────────────┬────────────────┘
                 │
┌────────────────▼────────────────┐
│         Manager Layer            │
│   UserManager + QuizManager      │
└────────────────┬────────────────┘
                 │
┌────────────────▼────────────────┐
│          Data Layer              │
│   SharedPreferences + Gson JSON  │
└─────────────────────────────────┘
```

---

## 📸 Screenshots

> _Coming soon — run the app and take screenshots to populate this section._

---

## 🚀 Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Hedgehog or newer recommended)
- Android device or emulator running **Android 11 (API 30)** or higher
- Java 11 or above
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Vixhea/QuizApp.git
   cd QuizApp
   ```

2. **Open in Android Studio**
   - Launch Android Studio
   - Click **File → Open** and select the `quizmaster` folder
   - Wait for Gradle sync to complete

3. **Run the App**
   - Connect a physical device or launch an emulator (API 30+)
   - Click **Run ▶** or press `Shift + F10`

---

## 📁 Project Structure

```
QuizApp/
└── quizmaster/
    ├── app/
    │   ├── src/
    │   │   ├── main/
    │   │   │   ├── java/com/example/quizmaster/
    │   │   │   │   ├── MainActivity.java          # Home dashboard
    │   │   │   │   ├── RegisterActivity.java      # User registration
    │   │   │   │   ├── QuizActivity.java          # Quiz gameplay screen
    │   │   │   │   ├── ResultActivity.java        # Quiz results
    │   │   │   │   ├── ReviewAnswersActivity.java # Answer review
    │   │   │   │   ├── HistoryActivity.java       # Quiz history list
    │   │   │   │   ├── ProfileActivity.java       # User profile & stats
    │   │   │   │   ├── QuizManager.java           # Quiz logic & questions
    │   │   │   │   ├── UserManager.java           # User data management
    │   │   │   │   ├── CategoryAdapter.java       # Categories RecyclerView adapter
    │   │   │   │   ├── HistoryAdapter.java        # History RecyclerView adapter
    │   │   │   │   ├── ReviewAnswersAdapter.java  # Review answers adapter
    │   │   │   │   ├── Category.java              # Category data model
    │   │   │   │   ├── Question.java              # Question data model
    │   │   │   │   ├── QuizHistory.java           # Quiz history data model
    │   │   │   │   ├── QuizResult.java            # Quiz result data model
    │   │   │   │   └── User.java                  # User data model
    │   │   │   ├── res/
    │   │   │   │   ├── layout/                    # XML layout files
    │   │   │   │   ├── drawable/                  # Icons & drawable resources
    │   │   │   │   ├── values/                    # Colors, strings, themes
    │   │   │   │   └── mipmap-*/                  # App launcher icons
    │   │   │   └── AndroidManifest.xml
    │   │   └── ...
    │   └── build.gradle.kts
    ├── build.gradle.kts
    └── settings.gradle.kts
```

---

## 📱 Activities & Screens

| Activity | Description |
|---|---|
| `RegisterActivity` | First-launch screen for entering a username |
| `MainActivity` | Home dashboard showing stats & category grid |
| `QuizActivity` | The main quiz gameplay — questions, timer, options |
| `ResultActivity` | Displays score, correct/incorrect count after quiz |
| `ReviewAnswersActivity` | Shows each question with your answer vs. correct answer |
| `HistoryActivity` | List of all past quiz sessions with scores |
| `ProfileActivity` | User profile with level, points, streak, and stats |

---

## 🗂️ Quiz Categories

| Category | Icon | Questions |
|---|---|---|
| 🌍 General Knowledge | `ic_general` | 25 questions |
| 🔬 Science | `ic_science` | 20 questions |
| 📖 History | `ic_history` | 18 questions |
| 💻 Technology | `ic_tech` | 15 questions |
| ⚽ Sports | `ic_sports` | 22 questions |
| 🗺️ Geography | `ic_geography` | 17 questions |

Each category supports **Easy**, **Medium**, and **Hard** difficulty levels.

---

## ⚙️ How It Works

1. **On first launch**, the app redirects to `RegisterActivity` where the user enters a username.
2. User data (username, level, points, streak) is persisted locally via `SharedPreferences` + Gson.
3. From the **Home Screen**, the user picks a category or the Daily Challenge card.
4. A **difficulty dialog** appears to choose Easy / Medium / Hard.
5. `QuizActivity` loads questions from `QuizManager` and starts a timed quiz session.
6. After completing the quiz, `ResultActivity` displays the final score.
7. The user can tap **Review Answers** to see detailed feedback per question.
8. All results are saved to quiz history, viewable via the **History** tab.
9. Points and level are updated after each quiz completion.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<p align="center">Made with ❤️ by <a href="https://github.com/Vixhea">Vixhea</a></p>
