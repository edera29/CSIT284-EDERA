# Class Schedule – Timetable Viewer

## Project Overview

Class Schedule is a mobile application developed using Flutter and Firebase for students who want an easier way to view and organize their class schedules.

Students often need to check their class schedules to remember their subjects, class times, and assigned rooms. This application provides a simple and convenient way to access daily and weekly class information through a mobile device.

The application uses Firebase Authentication for user authentication and Cloud Firestore to store and retrieve class schedule information.

## Project Objectives

The main objectives of the Class Schedule application are:

- To provide students with an accessible mobile class schedule viewer.
- To display the classes scheduled for the current day.
- To provide a weekly timetable for viewing class schedules.
- To organize class information, including subject codes, subject names, times, and room assignments.
- To integrate Firebase Authentication for user login and registration.
- To use Cloud Firestore for storing and retrieving class schedule data.
- To provide a simple and user-friendly mobile application interface.

## Developer Information

- **Student Name:** Hamilcar Jadraque Edera
- **Course:** CSIT284 – Platform-based Development (Mobile)
- **Section: ** GO-2

## Features

### 1. User Authentication
- User registration using email and password.
- User login using registered credentials.
- Firebase Authentication integration.
- User logout functionality.

### 2. Home Screen
- Displays the classes scheduled for the current day.
- Shows subject names and subject codes.
- Displays class starting and ending times.
- Shows assigned classroom information.
- Provides an organized view of daily classes.

### 3. Weekly Timetable
- Displays the weekly class schedule.
- Organizes classes according to their assigned days.
- Shows subject information, schedules, and room assignments.
- Provides an easy way to check upcoming classes.

### 4. Firebase Integration
- Firebase Authentication for account management.
- Cloud Firestore for storing class schedules.
- Automatic retrieval of schedule information.
- Initial dummy schedule data is seeded into Firestore when the collection is empty.

### 5. User Interface
- Simple and organized mobile interface.
- Cream and dark red color palette.
- Consistent design across application screens.
- Cursive typography for selected headings and schedule elements.

## Technology Stack

The application was developed using the following technologies:

| Technology | Purpose |
|---|---|
| Flutter | Mobile application framework |
| Dart | Programming language |
| Firebase Core | Firebase initialization |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database |
| Material 3 | User interface components |
| Android Studio | Android SDK and emulator |
| Visual Studio Code | Code editor |
| Git and GitHub | Version control and source code hosting |

## Application Structure

The project follows an organized folder structure to separate the application's screens, models, services, data, and reusable components.

```text
lib/
├── main.dart
├── data/
│   └── dummy_classes.dart
├── models/
│   └── class_session.dart
├── screens/
│   ├── login_screen.dart
│   ├── register_screen.dart
│   ├── home_screen.dart
│   └── timetable_screen.dart
├── services/
│   └── firebase_service.dart
├── theme/
│   └── app_theme.dart
└── widgets/
    └── class_card.dart
```

## Database

The application uses Cloud Firestore as its database.

### Firestore Collection

**Collection Name:** `classes`

Each class schedule document contains the following information:

| Field | Description |
|---|---|
| id | Unique class document identifier |
| subjectCode | Code assigned to the subject |
| subjectName | Full subject name |
| day | Day of the week |
| startHour | Class starting hour |
| startMinute | Class starting minute |
| endHour | Class ending hour |
| endMinute | Class ending minute |
| room | Assigned classroom |

The application retrieves class schedule documents from Firestore and converts them into ClassSession objects for displaying information on the Home and Timetable screens.

Initial dummy schedule records are inserted automatically when the classes collection does not contain any documents.

## Installation and Setup Instructions

Follow these steps to run the application on your local machine.

### Prerequisites

Install the following:

- Flutter SDK
- Dart SDK
- Android Studio
- Visual Studio Code
- Git
- A Firebase account
- An Android emulator or physical Android device

### Step 1. Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/edera29/CSIT284-EDERA.git
```

Navigate to the Flutter project directory:

cd CSIT284-EDERA/class_schedule/class_schedule


### Step 2. Install Dependencies

Run:

```bash
flutter pub get
```

### Step 3. Configure Firebase

1. Create a Firebase project through the Firebase Console.
2. Register your Android application in Firebase.
3. Configure Firebase for your Flutter application.
4. Generate the required Firebase configuration using FlutterFire CLI.
5. Ensure that `firebase_options.dart` is available in the `lib` directory.
6. Enable Email/Password authentication in Firebase Authentication.
7. Create a Cloud Firestore database.

### Step 4. Configure Firestore

Create or allow the application to initialize the `classes` collection.

Configure appropriate Firestore security rules to allow authenticated users to access the required schedule documents.

### Step 5. Run the Application

Connect an Android device or start an Android emulator.

Execute:

```bash
flutter run
```

## Screenshots

### Login Screen
![Login Screen](assets/screenshots/Login.png)

### Registration Screen
![Registration Screen](assets/screenshots/Register.png)

### Home Screen
![Home Screen](assets/screenshots/HomeScreen.png)

### Weekly Timetable
![Timetable Screen](assets/screenshots/Timetable.png)

### Firebase Firestore Database
![Firestore Database](assets/screenshots/Firebase.png)

## Application Architecture

The application uses a simple separation of responsibilities.

- **Screens:** Handle the user interface and application pages.
- **Models:** Define the structure of class schedule information.
- **Services:** Handle Firebase operations and database communication.
- **Data:** Contains the initial dummy schedule records.
- **Widgets:** Contains reusable interface components.
- **Theme:** Defines the application's colors and visual styling.

### Application Navigation

The application follows this general navigation flow:

```text
        Login Screen
              |
              v
       Authentication
              |
              v
          Home Screen
              |
       +------+------+
       |             |
       v             v
 Today's Classes  Timetable
       |             |
       +------+------+
              |
              v
            Logout
```

## Known Limitations

- The application currently focuses on viewing class schedules rather than editing them.
- Initial schedule information is provided through dummy seed data stored in Firestore.
- The displayed schedules depend on the availability of the Firebase service and internet connection.
- The application is designed primarily for the assigned class schedule and does not currently provide a complete student enrollment or academic management system.

## Future Improvements

Possible improvements for future versions include:

- Allowing students to add, edit, and delete their class schedules.
- Adding class reminders and notifications.
- Supporting multiple class sections and schedules.
- Adding a profile management feature.
- Improving offline access to previously retrieved schedules.
- Adding a calendar view for better schedule visualization.

## Conclusion

Class Schedule – Timetable Viewer was developed to provide students with a simple and convenient way to access their daily and weekly class schedules.

Through Flutter and Firebase integration, the application demonstrates mobile application development, user authentication, cloud database integration, and user interface design.

This project also provided practical experience in developing a mobile application, organizing source code, integrating backend services, and using version control through GitHub.
