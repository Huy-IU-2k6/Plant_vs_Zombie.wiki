# Getting Started

## Requirements
- Java 17+
- Gradle (or use the included Gradle Wrapper)
- Desktop environment supported by LibGDX LWJGL3

## Run (Desktop)
Typical LibGDX multi-module projects run from the `lwjgl3` module.

Example:
- `./gradlew :lwjgl3:run` (macOS/Linux)
- `.\gradlew.bat :lwjgl3:run` (Windows PowerShell)

## Assets
Assets are loaded through the project's resource pipeline (LibGDX standard).  
Make sure asset folders are present as configured in the project.

## Troubleshooting
If you hit packaging/build issues, verify:
- correct JDK version (17)
- Gradle plugin versions
- platform-specific packaging tasks (if used)
