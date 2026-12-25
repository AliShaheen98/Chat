# Chat

An iOS group chat application from 2020 with email sign-in and messages stored in Cloud Firestore.

> **Historical learning project.** Kept as an example of my early iOS work. It is not maintained and is not production software.

## What It Demonstrates

- Sign-up, login, and logout with Firebase Authentication
- Storing and reading ordered messages with Cloud Firestore
- Separate reusable cells for sent and received messages
- Dependency management with CocoaPods

## Technology

Swift 5, UIKit, Firebase Authentication, Cloud Firestore, IQKeyboardManager, and Xcode 12.

## Structure

| Folder | Contents |
|---|---|
| Model | Message model |
| View | Sender and receiver message cells |
| Controller | Welcome, sign-up, login, and chat screens |

## Running the Project

1. Create your own Firebase project with Authentication and Firestore, and define security rules for it.
2. Replace the Firebase configuration file with the one from your project.
3. Install dependencies from the WhatsUp folder with pod install, then open the workspace in Xcode.

The project was built with 2020 tooling and may need dependency updates to run today.

For my current work, see my [GitHub profile](https://github.com/AliShaheen98).
