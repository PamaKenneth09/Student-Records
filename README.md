# Student Records Android App

A CRUD mobile application built in Kotlin with Jetpack Compose for UI and Room for local database storage. Developed as part of a team code collaboration laboratory exercise.

## Team Roles

| Member | Role | Feature | Branch | Files Owned |
| --- | --- | --- | --- | --- |
| Member 1 | Team Leader | Setup, Database & Docs | `feature/setup-docs` | `data/*`, `StudentViewModel.kt`, `MainActivity.kt`, `README.md` |
| Member 2 | Developer | Create: Add Student | `feature/create` | `ui/AddStudentScreen.kt`, `util/Validation.kt` |
| Member 3 | Developer | Read: Student List & Search | `feature/read` | `ui/StudentListScreen.kt` |
| Member 4 | Developer | Update: Edit Student | `feature/update` | `ui/EditStudentScreen.kt` |
| Member 5 | Developer / UI | Delete & Theme | `feature/delete` | `ui/DeleteConfirmDialog.kt`, `ui/theme/*` |

## Requirements & Prerequisites

- Android Studio (latest stable release)
- Android SDK 24+
- JDK 11+
- Git

## How to Clone and Run

1. Clone the repository:
   ```bash
   git clone <repository-url>
   ```
2. Open the project in Android Studio.
3. Allow Gradle to sync dependencies.
4. Select an emulator or connected physical Android device and click **Run** (Shift+F10).
