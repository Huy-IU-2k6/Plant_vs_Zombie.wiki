# Installation Guide

This guide explains how to **set up, build, and run** the Plants vs Zombies (PVZ) LibGDX project on your local machine.

---

## 1. Prerequisites

Make sure your system has the following installed:

### Required
- **Java Development Kit (JDK) 17**
  - Recommended: Temurin / OpenJDK 17
- **Git**
- **Gradle Wrapper** (already included in the project)

### Optional (Recommended)
- **IntelliJ IDEA** (Community or Ultimate)
- **VS Code** (with Java extensions)

---

## 2. Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
````

---

## 3. Project Structure Overview

This project uses a **LibGDX multi-module Gradle structure**:

```text
.
├─ core/        # Shared game logic (entities, systems, assets)
├─ lwjgl3/      # Desktop launcher (LWJGL3)
├─ assets/      # Game assets (textures, sounds, fonts)
├─ gradlew
├─ gradlew.bat
└─ settings.gradle
```

---

## 4. Running the Game (Desktop)

### Windows (PowerShell)

```powershell
.\gradlew.bat :lwjgl3:run
```

### macOS / Linux

```bash
./gradlew :lwjgl3:run
```

Gradle will:

* download dependencies
* compile the project
* launch the game window

---

## 5. Running from an IDE (Recommended)

### IntelliJ IDEA

1. Open IntelliJ → **Open Project**
2. Select the project root folder
3. Wait for **Gradle Sync**
4. Go to:

   * `lwjgl3/src/main/java/.../Lwjgl3Launcher.java`
5. Right-click → **Run**

### VS Code

1. Open project folder
2. Ensure Java extensions are installed
3. Run Gradle task:

   * `lwjgl3:run`

---

## 6. Assets Configuration

Assets are loaded via LibGDX standard pipeline.

Make sure:

* `assets/` exists at project root
* Gradle is configured to include assets as resources
* File names are **case-sensitive** (important on Linux/macOS)

---

## 7. Common Issues & Fixes

### ❌ Java Version Mismatch

**Symptom:** build fails with version errors
**Fix:**

```bash
java -version
```

Ensure it shows **Java 17**.

---

### ❌ Gradle Permission Denied (Linux/macOS)

```bash
chmod +x gradlew
```

---

### ❌ Gradle Not Found on Windows

Use:

```powershell
.\gradlew.bat
```

(not `gradlew`)

---

### ❌ Game Window Opens but Shows Black Screen

* Check asset paths
* Verify assets are correctly copied
* Ensure correct working directory (`lwjgl3`)

---

## 8. Build Output (Optional)

To build a runnable desktop distribution:

```bash
./gradlew :lwjgl3:build
```

Artifacts will appear under:

```text
lwjgl3/build/
```

---

## 9. Platform Notes

* This guide focuses on **Desktop (LWJGL3)**
* Mobile/Web targets are **not configured** in this project
* Cross-platform installers (EXE, DMG, DEB) require additional packaging steps

(See **Build & Packaging** page for details.)

---

## 10. Next Steps

* [[Gameplay & Rules]]
* [[Architecture]]
* [[Systems & Controllers]]
* [[SOLID Principles]]

---
