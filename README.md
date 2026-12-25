# Tower Wagon Logbook — Android Studio source project

A native Kotlin + Jetpack Compose starter implementation for an offline railway tower-wagon logbook.

## Build
1. Install Android Studio (Meerkat or newer) with Android SDK 35.
2. Open this folder (`TowerWagonLogbook`) in Android Studio.
3. Allow Gradle sync and install the requested SDK/build tools.
4. Run on an Android device, or use **Build > Build APK(s)**.

Package: `in.railway.towerwagon.logbook`  
Minimum Android: 8.0 (API 26)  
Database: `tower_wagon_logbook.db` (Room)  
Preferences: `tower_wagon_prefs` (DataStore)

## Important implementation status
This is an initial source-project build, not a finished/verified release APK. It includes the Compose duty-entry interface, Hindi/English UI toggle, Room entities/DAO for the three requested tables, DataStore preferences, station management, movement entries, duty calculations and duty-history storage. The following requested release features still need implementation and device testing: complete SAF folder sync and JSON backup/restore, CSV generation/export and saved-file management, full draft persistence/restoration, edit/delete station gestures, sample-history insertion, complete localized dialogs/CSV labels, 24-hour TimePicker dialogs, adaptive launcher assets, bundled fonts, and automated tests. Do not use this as an official railway record system until those features and calculations have been validated.

No login, internet permission, cloud service, or analytics SDK is included.
