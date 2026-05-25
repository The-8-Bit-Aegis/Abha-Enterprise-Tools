# Abha Enterprise Projects

Two Android applications for managing staff operations and administration.

## 📱 Applications

### 1. AdminHub
**Admin application for managing the entire organization**

Features:
- 👥 Staff Management - Add, edit, and manage staff members
- 📋 Task Management - Create and assign tasks
- 🔐 Role Management - Manage staff roles and permissions
- 🤝 Partner Management - Manage business partners
- 📦 Inventory Management - Track and report on inventory items
- 📞 Call Logs - View, create, and audit call logs from staff
- 📊 Analytics & Reports - Sales, service, financial, and customer inquiry reports
- 🗺️ Staff Map - View staff locations on a map
- 📝 Audit Logs - System activity tracking
- 👤 Profile & Settings - Admin profile and app settings

### 2. StaffSync
**Staff application for daily operations**

Features:
- 🏠 Dashboard - Overview and quick actions
- ✅ My Tasks - View and manage assigned tasks
- 👥 Staff Directory - Contact information
- 🤝 Partners - View partner information
- 📦 Inventory - View inventory items
- 📞 Call Logger - Log and view customer inquiry calls
- 📱 QR Attendance - Scan QR codes for attendance
- 👤 Profile - User profile and settings
- ⚙️ Settings - App preferences

## 🏗️ Project Structure

```
AbhaEnterpriseProjects/
├── AdminHub/              # Admin application
│   ├── app/
│   │   ├── src/main/
│   │   │   ├── java/     # Kotlin source code
│   │   │   └── res/      # Resources
│   │   └── build.gradle.kts
│   └── gradlew
├── StaffSync/             # Staff application
│   ├── app/
│   │   ├── src/main/
│   │   │   ├── java/     # Kotlin source code
│   │   │   └── res/      # Resources
│   │   └── build.gradle.kts
│   └── gradlew
├── gradle-home/           # Shared Gradle cache
└── README.md
```

## 🛠️ Technology Stack

- **Language**: Kotlin
- **UI Framework**: Jetpack Compose
- **Architecture**: MVVM (Model-View-ViewModel)
- **Navigation**: Jetpack Navigation Compose
- **State Management**: ViewModel + StateFlow
- **Backend**: Supabase (Auth, Realtime, PostgREST)
- **Networking**: Ktor
- **Build System**: Gradle (Kotlin DSL)

## 🎨 Design System

### AdminHub Theme
- Primary Color: Blue (#1976D2)
- Accent Color: Orange (#FF9800)
- Success Color: Green (#4CAF50)

### StaffSync Theme
- Primary Color: Blue (#2196F3)
- Secondary Color: Orange (#FF9800)
- Success Color: Green (#4CAF50)

## 📦 Key Dependencies

- Jetpack Compose + Material 3 (UI & Design)
- Navigation Compose (Navigation)
- ViewModel + StateFlow (State Management)
- Supabase (Auth, Database, Realtime)
- Ktor (HTTP Client)
- Kotlin Coroutines (Async)
- Google Maps Compose — AdminHub only
- Google Play Services Location — StaffSync only

## 🔧 Build Configuration

|                        | AdminHub | StaffSync |
|------------------------|----------|-----------|
| Android Gradle Plugin  | 8.7.3    | 9.2.0     |
| Kotlin Version         | 2.1.0    | 2.3.21    |
| Compile SDK            | 35       | 34        |
| Min SDK                | 26       | 26        |
| Target SDK             | 35       | 34        |
| Version Name           | 2.1      | 2.1       |
| Gradle Version         | 8.11.1   | 8.11.1    |

## ✅ Build Status

| App       | Status        | APK Size | Last Updated  |
|-----------|---------------|----------|---------------|
| AdminHub  | ✅ Building   | ~15 MB   | May 2, 2026   |
| StaffSync | ✅ Building   | ~15 MB   | May 2, 2026   |

## 📝 Recent Changes

### May 2, 2026
- ✅ Updated AdminHub to Compile SDK 35, AGP 8.7.3, Kotlin 2.1.0
- ✅ Updated StaffSync to AGP 9.2.0, Kotlin 2.3.21
- ✅ Added Partner Management to AdminHub and StaffSync
- ✅ Added Staff Map screen with Google Maps integration (AdminHub)
- ✅ Added detailed reporting screens: Sales, Service, Financial, Customer Inquiry, Inventory (AdminHub)
- ✅ Added location tracking service (StaffSync)
- ✅ Added in-app update manager to both apps

### April 25, 2026
- ✅ Fixed Gradle cache issues (moved from external drive to local)
- ✅ Added Call Logger feature to both apps
- ✅ Implemented all Quick Actions navigation
- ✅ Added back buttons to all screens
- ✅ Created comprehensive documentation

## 📄 License

Proprietary - Abha Enterprise

**Made with ❤️ for Abha Enterprise**
