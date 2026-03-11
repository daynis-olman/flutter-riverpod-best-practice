# Flutter Clean Architecture with Riverpod

A reference Flutter application that highlights practical patterns for building well-structured mobile apps. The project covers state management using Riverpod, networking via Dio, declarative routing with `go_router`, and a clean layered architecture throughout.

## Overview

The codebase is organized into distinct layers to keep concerns separated and the project easy to navigate:

- **core** — Shared utilities, common entities, reusable services, and widgets.
- **features** — Self-contained modules (auth, dashboard, home) each split into data, domain, and presentation layers.
- **di** — Centralized dependency injection configuration.
- **config** — App-wide settings and route definitions.

## Highlights

- **State Management (Riverpod)** — Reactive, testable, and composable state handling.
- **HTTP Layer (Dio)** — Structured API communication with interceptors and error management.
- **Immutable Models (Freezed)** — Code-generated immutable data classes and sealed unions.
- **Widget Lifecycle (Flutter Hooks)** — Simplified widget lifecycle management with hooks.
- **Feature-First Architecture** — Each feature owns its full stack, making the project straightforward to extend.
- **Declarative Navigation (GoRouter)** — Type-safe, URL-driven routing.

## Design Principles

- SOLID principles throughout
- Feature-first modularity with clear separation of concerns
- Reusable components and hooks
- Type-safe API communication and error handling

## Riverpod Conventions

Provider files follow a consistent naming pattern within each feature:

- `xxx_provider.dart` — Encapsulates logic and state
- `xxx_state.dart` — State classes (generated via Freezed)
- `xxx_notifier.dart` — StateNotifier or AsyncNotifier implementations

## Directory Layout

```
lib/
├── config/                        # Global configuration and app settings
│   └── router/                    # Route definitions and navigation guards
├── core/                          # Shared foundation layer
│   ├── common/                    # Cross-cutting concerns
│   │   ├── entities/              # Shared data models
│   │   ├── providers/             # Global Riverpod providers
│   │   ├── services/              # Logging, caching, and other shared services
│   │   └── widgets/               # Common UI components
│   ├── constants/                 # App-wide constant values
│   ├── error/                     # Custom exceptions and failure types
│   ├── network/                   # API client setup and request utilities
│   ├── usecase/                   # Base use case abstractions
│   └── utils/                     # General-purpose helper functions
├── di/                            # Service locator and provider registration
├── features/                      # Feature modules
│   ├── auth/                      # Authentication flow
│   │   ├── data/                  # Remote/local data sources and models
│   │   │   ├── datasources/       # API and local storage integrations
│   │   │   ├── models/            # Auth-specific data models
│   │   │   └── repositories_impl/ # Concrete repository implementations
│   │   ├── domain/                # Business rules for authentication
│   │   │   ├── entities/          # Domain objects (user, session, etc.)
│   │   │   ├── repositories/      # Repository contracts
│   │   │   └── usecases/          # Login, registration, and related logic
│   │   └── presentation/          # UI layer for authentication
│   │       ├── providers/         # Auth-specific Riverpod providers
│   │       ├── screens/           # Login, signup, and related screens
│   │       └── widgets/           # Auth UI components
│   ├── dashboard/                 # Dashboard module
│   ├── home/                      # Home module
└── services/                      # App-level services (API, persistence, etc.)
```

## Getting Started

```bash
git clone https://github.com/daynis-olman/flutter-best-practice.git
cd flutter-best-practice
flutter pub get
flutter run
```

## Contributions

Pull requests and issues are welcome. Feel free to open a discussion if you have ideas or suggestions.

## Author

**Daynis Olman**
