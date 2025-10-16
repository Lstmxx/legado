# Legado Project Overview

This file provides a comprehensive overview of the Legado project, including its architecture, technologies, and development conventions.

## Project Description

Legado is a free and open-source novel reader for Android. It allows users to add custom book sources, manage their library, and customize the reading experience. The project also includes a web interface for managing bookshelves and sources.

## Architecture

The Legado project is a monorepo containing two main components:

1.  **Android Application:** The core of the project, this is a native Android application written in Kotlin. It is responsible for all the core functionality of the reader, including parsing book sources, managing the library, and providing the reading interface.
2.  **Web Interface:** A web-based interface for managing bookshelves and book sources. It is a Vue.js single-page application that communicates with the Android app through a Web API.

The project is organized into the following modules:

*   `app`: The main Android application module.
*   `modules/book`: A library module for the Android app.
*   `modules/rhino`: A library module for the Android app that includes the Rhino JavaScript engine.
*   `modules/web`: The Vue.js web interface.

## Technologies

### Android

*   **Language:** Kotlin
*   **Build Tool:** Gradle
*   **Architecture:** The app follows a modern Android architecture, using components like:
    *   AndroidX libraries (AppCompat, ConstraintLayout, RecyclerView, etc.)
    *   Google Material Components
    *   Kotlin Coroutines for asynchronous programming
    *   Room for database persistence
    *   Glide for image loading
    *   OkHttp and Cronet for networking
    *   Jsoup, JsoupXpath, and JsonPath for web scraping
    *   Rhino for JavaScript execution
    *   NanoHTTPD for a local web server
    *   Firebase for analytics and performance monitoring

### Web

*   **Framework:** Vue.js 3
*   **Build Tool:** Vite
*   **UI Library:** Element Plus
*   **State Management:** Pinia
*   **Routing:** Vue Router

## Building and Running

### Android

To build and run the Android application, you will need Android Studio.

1.  Open the project in Android Studio.
2.  Let Gradle sync and download the dependencies.
3.  Run the `app` configuration on an emulator or a physical device.

The following Gradle tasks are available:

*   `./gradlew assemble`: Assembles the release and debug builds.
*   `./gradlew installDebug`: Installs the debug build on a connected device.
*   `./gradlew test`: Runs unit tests.
*   `./gradlew connectedAndroidTest`: Runs instrumented tests on a connected device.

### Web

To run the web interface, you will need Node.js and pnpm.

1.  Navigate to the `modules/web` directory:
    ```bash
    cd modules/web
    ```
2.  Install the dependencies:
    ```bash
    pnpm install
    ```
3.  Start the development server:
    ```bash
    pnpm dev
    ```
    This will start the Vite development server, and you can access the web interface at `http://localhost:5173`.

The following scripts are available in `modules/web/package.json`:

*   `pnpm dev`: Starts the development server.
*   `pnpm build`: Builds the application for production.
*   `pnpm preview`: Previews the production build.
*   `pnpm lint:fix`: Lints and fixes code.
*   `pnpm format`: Formats code with Prettier.

## Development Conventions

### Commits

This project uses [Commitizen](http.commitizen.github.io/cz-cli/) for conventional commit messages. To make a commit, use the following command:

```bash
git cz
```

### API

The Android application exposes two APIs for external communication:

*   **Web API:** A RESTful API for managing book sources, RSS sources, and books. This is used by the web interface. See `api.md` for more details.
*   **Content Provider API:** A Content Provider for other Android applications to interact with Legado's data. See `api.md` for more details.
