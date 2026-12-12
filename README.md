<div align="center">

# FlashChat

### Real-time messaging for iOS, built with Swift, UIKit, and Firebase

![Swift](https://img.shields.io/badge/Swift-4.2-F05138?logo=swift&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iOS-000000?logo=apple&logoColor=white)
![UIKit](https://img.shields.io/badge/UI-UIKit-0D96F6)
![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?logo=firebase&logoColor=black)
![CocoaPods](https://img.shields.io/badge/Dependencies-CocoaPods-EE3322?logo=cocoapods&logoColor=white)

A native iOS chat application demonstrating account authentication, live database updates, and a custom messaging interface.

</div>

---

## Overview

FlashChat is a Swift/UIKit messaging app that uses **Firebase Authentication** for email/password accounts and **Firebase Realtime Database** to send and receive chat messages. New messages appear as they are added to the database, without manually refreshing the conversation.

The project explores the practical pieces of a connected iOS app: authentication flows, asynchronous backend operations, database listeners, and dynamic table-view presentation.

> **Project status:** Legacy iOS learning project. The source uses Swift 4.2 and Firebase 5.x-era dependencies. It has not been verified against current Xcode/Firebase releases and should not be considered a production-ready or security-hardened chat service.

## Screenshot

<div align="center">
  <img src="chat.png" alt="FlashChat messaging interface" width="320" />
</div>

## Features

- **Email/password registration and login** through Firebase Authentication.
- **Real-time message updates** using a Firebase Realtime Database `.childAdded` observer.
- **Send messages** to a shared `Messages` database collection, with automatically generated message IDs.
- **Custom chat cells** displaying the sender and message text, with different colors for the signed-in user and other senders.
- **Dynamic message layout** using self-sizing `UITableView` rows.
- **Keyboard-aware composition** with an animated adjustment to the message input area.
- **Sign out** and return to the welcome screen.

## Technology Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Language | Swift 4.2 | iOS application logic |
| Interface | UIKit, Storyboards, XIB | Navigation, chat view, reusable message cells |
| Identity | Firebase Authentication | User registration and sign-in |
| Data | Firebase Realtime Database | Message storage and live updates |
| UI support | SVProgressHUD | Authentication activity indicator |
| Styling | ChameleonFramework | Chat bubble and avatar colors |
| Dependency manager | CocoaPods | Third-party libraries |

## How It Works

```mermaid
flowchart TD
    A[Welcome screen] --> B{Register or log in}
    B --> C[Firebase Authentication]
    C --> D[Chat screen]
    D --> E[Write message]
    E --> F[Firebase Realtime Database: Messages]
    F --> G[childAdded listener]
    G --> H[Update UITableView]
```

The message model contains a **sender** and **message body**. When a signed-in user taps Send, the app writes an entry under the Realtime Database `Messages` node. An active database observer receives newly added messages and updates the chat table.

### Code Organization

```text
FlashChat/
├── Flash Chat/
│   ├── AppDelegate.swift            # Firebase initialization
│   ├── WelcomeViewController.swift  # Entry screen
│   ├── RegisterViewController.swift # Email/password account creation
│   ├── LogInViewController.swift    # Email/password sign-in
│   ├── ChatViewController.swift     # Message list, send, receive, sign out
│   ├── Message.swift                # Message data model
│   ├── CustomMessageCell.swift      # Custom chat cell
│   ├── MessageCell.xib              # Chat cell layout
│   └── Main.storyboard              # Screen navigation and layout
├── Flash Chat.xcodeproj/
├── Flash Chat.xcworkspace/
├── Podfile
├── Podfile.lock
└── chat.png                         # Screenshot shown above
```

## Getting Started

### Prerequisites

- macOS and Xcode, ideally a version compatible with this legacy Swift 4.2 project.
- CocoaPods installed.
- Your **own Firebase project**, with Email/Password Authentication and Realtime Database configured.
- An iOS simulator or device supported by your selected Xcode version.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Lubiware/FlashChat.git
   cd FlashChat
   ```

2. Install the dependencies:

   ```bash
   pod install
   ```

3. In the Firebase console, configure an iOS app for the appropriate bundle identifier, enable **Authentication → Email/Password**, and create a **Realtime Database**. Set appropriate database security rules before testing with real accounts.

4. Download the project's `GoogleService-Info.plist` from **your own Firebase project**, place it in the `Flash Chat` app folder, and ensure it is included in the application target. Do not rely on the Firebase configuration already present in the historical repository.

5. Open **`Flash Chat.xcworkspace`** in Xcode, choose a compatible simulator or device, and build/run.

> **Compatibility note:** `Podfile.lock` pins Firebase 5.15.0 and other older dependencies. A modern toolchain may require dependency and source-code updates. The original Podfile declares iOS 9.0, but this is a historical build setting, not a claim of current device compatibility.

## Engineering Highlights

- **Event-driven updates:** A Realtime Database observer receives messages as they are created and refreshes the conversation view.
- **Asynchronous operations:** Login, registration, and database writes use completion handlers to react to backend results.
- **Reusable UI:** A custom XIB-backed table-view cell separates message presentation from the main chat screen.
- **Signed-in-user styling:** The sender's email address is compared with the current Firebase user to select message colors.

## Limitations and Potential Improvements

- Add robust input validation, error states, and loading-state cleanup for failed authentication or message writes.
- Replace forced unwraps and casts when reading database values with safer decoding and error handling.
- Improve keyboard handling, accessibility, and scrolling behavior.
- Add message pagination, delivery timestamps, and explicit conversation membership.
- Implement database authorization rules appropriate to private conversations. **The current data model uses one shared `Messages` node; it does not implement private per-user chats or end-to-end encryption.**
- Modernize Firebase dependencies, Swift APIs, and project structure; add automated tests.
