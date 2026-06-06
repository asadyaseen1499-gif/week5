Week 5: Firebase Authentication and Database

A Flutter app with Firebase Email/Password authentication, Google Sign-In, and Cloud Firestore integration.
---
Features
Login and Signup with Email/Password
Google Sign-In
Success popup after account creation
User data stored in Cloud Firestore
Real-time profile screen after login
---
Project Structure
```
lib/
├── main.dart
├── models/
│   └── user_model.dart
├── services/
│   ├── auth_service.dart
│   └── firestore_service.dart
├── screens/
│   ├── login_screen.dart
│   ├── signup_screen.dart
│   └── home_screen.dart
└── widgets/
    ├── auth_text_field.dart
    ├── primary_button.dart
    └── google_button.dart
```
---
Dependencies
```yaml
firebase_core: ^3.1.0
firebase_auth: ^5.1.0
cloud_firestore: ^5.1.0
google_sign_in: ^6.2.1
```
---
Run
```bash
flutter pub get
flutter run
```
---
Tasks Completed
Firebase Setup — Configured Firebase with Email/Password Authentication
User Authentication Workflow — Login and Signup screens with navigation to Home after login
Firestore Database Integration — User name and email saved and retrieved from Cloud Firestore