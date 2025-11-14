# CA_compte - Credit Agricole Account Management

A modern Android banking application built with Kotlin that allows users to manage and view multiple bank accounts, track transactions, and access banking services from Credit Agricole and other financial institutions.

## Screenshots

<p align="center">
  <img src="Screenshot_20230306_142741.png" width="250" alt="Accounts View"/>
  <img src="Screenshot_20230306_142814.png" width="250" alt="Account Details"/>
  <img src="Screenshot_20230306_142830.png" width="250" alt="Operations View"/>
</p>

## Table of Contents

- [Features](#features)
- [Technologies](#technologies)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Known Issues](#known-issues)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## Features

### Current Features

- **Multi-Bank Account Management**
  - View accounts from Credit Agricole (CA) and other banking institutions
  - Expandable/collapsible bank sections for organized viewing
  - Display total balance per banking institution
  - Support for multiple accounts under each bank

- **Transaction History**
  - Detailed view of account operations and transactions
  - Display transaction date, amount, and description
  - EUR currency formatting
  - Transaction filtering by account

- **Modern UI/UX**
  - Bottom navigation with tabbed interface
  - Material Design components
  - Responsive layouts with ConstraintLayout
  - RecyclerView with optimized adapters

- **Data Synchronization**
  - Remote API integration for banking data
  - Local data fallback option
  - Network state monitoring

### Planned Features

- **Simulation Fragment** - Financial calculations and simulations
- **User Profile** - User information and settings management
- **Additional banking operations**

## Technologies

### Core Android Stack

- **Language**: Kotlin
- **Min SDK**: 24 (Android 7.0)
- **Target SDK**: 33 (Android 13)
- **Build System**: Gradle 7.4.1

### Architecture & UI

- **AndroidX Libraries**: Modern Android support
- **Navigation Component** (v2.5.3): Fragment navigation with Safe Args
- **Material Design Components**: Modern UI components
- **ConstraintLayout** (v2.1.4): Flexible layout system
- **View Binding**: Type-safe view access
- **LiveData** (v2.6.1): Observable data holder pattern
- **ViewModel** (v2.6.1): Lifecycle-aware UI data management

### Dependency Injection

- **Dagger Hilt** (v2.44.2): Dependency injection framework
- **KAPT**: Kotlin annotation processing

### Networking

- **Retrofit** (v2.9.0): Type-safe HTTP client
- **Moshi** (v1.14.0): JSON serialization library
- **OkHttp** (v5.0.0-alpha.2): HTTP client with interceptors
- **Logging Interceptor**: Network debugging

### Asynchronous Operations

- **Kotlin Coroutines** (v1.6.4): Asynchronous programming
- **viewModelScope**: Lifecycle-aware coroutines

### Testing

- **JUnit** (v4.13.2): Unit testing framework
- **Espresso** (v3.5.1): UI testing
- **AndroidX Test**: Instrumentation testing

## Architecture

This project follows the **MVVM (Model-View-ViewModel)** architecture pattern with additional layers for clean architecture:

```
┌─────────────────────────────────────────────┐
│            Presentation Layer               │
│  (Fragments, Activities, ViewModels)        │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│              Use Cases                      │
│        (Business Logic Layer)               │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│            Repository Layer                 │
│     (Data abstraction & caching)            │
└──────────────┬──────────────────────────────┘
               │
┌──────────────▼──────────────────────────────┐
│             Data Layer                      │
│    (API, Database, Models)                  │
└─────────────────────────────────────────────┘
```

### Key Architectural Patterns

1. **MVVM Pattern**: Separation of UI and business logic
2. **Repository Pattern**: Single source of truth for data
3. **Use Cases**: Encapsulation of business logic
4. **Dependency Injection**: Loose coupling via Hilt
5. **Resource Wrapper**: Generic sealed class for API state management (Success/Error/Loading)
6. **Sealed Classes**: Type-safe polymorphic UI models

## Project Structure

```
com.example.ca_compte/
├── presentation/               # UI Layer
│   ├── MainActivity.kt        # Main container with bottom navigation
│   ├── AccountFragment.kt     # Accounts list screen
│   ├── AccountViewModel.kt    # Business logic for accounts
│   ├── OperationFragment.kt   # Transaction details screen
│   ├── SimulationFragment.kt  # Placeholder for simulations
│   ├── UserFragment.kt        # Placeholder for user profile
│   └── UserClickListener.kt   # Click event handling interface
│
├── data/                      # Data Layer
│   ├── BankAPI.kt            # Retrofit API interface
│   └── model/
│       ├── Banks.kt          # API response wrapper
│       ├── Bank.kt           # Bank entity
│       ├── Account.kt        # Account entity (Parcelable)
│       ├── Operation.kt      # Transaction entity (Parcelable)
│       ├── UserData.kt       # User data wrapper
│       └── BankItem.kt       # Sealed class for UI items
│
├── repository/                # Repository Layer
│   ├── BankRepository.kt     # Repository interface
│   └── BankRepositoryImpl.kt # Implementation with error handling
│
├── useCase/                   # Business Logic Layer
│   └── BankUseCase.kt        # Business operations wrapper
│
├── di/                        # Dependency Injection
│   └── AppModule.kt          # Hilt module configuration
│
├── adapters/                  # RecyclerView Adapters
│   ├── BankAdapter.kt        # Multi-type adapter (banks)
│   ├── AccountAdapter.kt     # Account list adapter
│   └── OperationAdapter.kt   # Transaction list adapter
│
├── utils/                     # Utilities
│   ├── Constants.kt          # App constants (API URLs)
│   └── Resource.kt           # Sealed class for API states
│
└── BankApplication.kt         # Application class (Hilt entry point)
```

## Getting Started

### Prerequisites

- Android Studio Arctic Fox or later
- JDK 8 or higher
- Android SDK 33
- Gradle 7.4.1 or compatible version

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Account
   ```

2. **Open in Android Studio**
   - File > Open > Select the project directory
   - Wait for Gradle sync to complete

3. **Build the project**
   ```bash
   ./gradlew build
   ```

4. **Run the application**
   - Connect an Android device or start an emulator
   - Click Run > Run 'app' or use `./gradlew installDebug`

### Build Variants

- **Debug**: Development build with logging enabled
- **Release**: Production build with ProGuard optimization

## Configuration

### Network Configuration

The app connects to a remote API for banking data:

```kotlin
// File: app/src/main/java/com/example/ca_compte/utils/Constants.kt
object Constants {
    const val BASE_URL = "https://tobiyanick.github.io/"
    const val API_ENDPOINT = "testApi/banks.json"
}
```

### Permissions Required

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### Gradle Configuration

**gradle.properties**:
```properties
org.gradle.jvmargs=-Xmx2048m
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

## Known Issues

- **API Connectivity**: The web service endpoint may return 404 errors
  - Current endpoint: `https://tobiyanick.github.io/testApi/banks.json`
  - Fallback: Local data option available

- **Incomplete Features**:
  - SimulationFragment is a placeholder
  - UserFragment needs implementation

## Future Enhancements

- [ ] Implement local database caching with Room
- [ ] Add user authentication and security
- [ ] Implement financial simulation features
- [ ] Add user profile management
- [ ] Support for multiple currencies
- [ ] Implement account transfers and payments
- [ ] Add push notifications for transactions
- [ ] Biometric authentication support
- [ ] Dark mode theme
- [ ] Export transaction history (PDF/CSV)
- [ ] Search and filter transactions
- [ ] Budget tracking and analytics
- [ ] Multi-language support

## Data Source Options

This application supports two modes of operation:

1. **Remote Data (Option 1)**: Fetch banking data from remote API
2. **Local Data (Option 2)**: Use locally stored banking information as fallback

## Development Notes

### Building for Production

```bash
./gradlew assembleRelease
```

The release APK will be generated at:
`app/build/outputs/apk/release/app-release.apk`

### Running Tests

```bash
# Unit tests
./gradlew test

# Instrumentation tests
./gradlew connectedAndroidTest
```

### Code Style

This project follows the official Kotlin coding conventions:
- https://kotlinlang.org/docs/coding-conventions.html

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is developed for educational and demonstration purposes.

## Contact

For questions or support, please open an issue in the repository.

---

**Note**: This application is a demonstration project for Credit Agricole account management. It is not affiliated with or endorsed by Credit Agricole bank.
