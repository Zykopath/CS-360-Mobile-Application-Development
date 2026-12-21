# CS 360 – Mobile Architecture and Programming

## Inventory Manager Application

**Developer:** Zander Taylor  
**Institution:** Southern New Hampshire University  
**Course:** CS 360 – Mobile Architecture and Programming

## Project Overview

The Inventory Manager is a functional Android application I developed using Java, XML, and SQLite in Android Studio. The application demonstrates mobile application development, user focused design, database management, user authentication, and SMS notification functionality.

## Application Features

- User registration and login
- Password hashing using PBKDF2
- Persistent SQLite database storage
- Organized inventory display
- Ability to add, edit, and delete inventory items
- Low-stock SMS notifications
- SMS permission and notification settings
- User oriented navigation and input validation

## Project Reflection

### 1. Application Requirements and Goals

The application I developed throughout this course was an Inventory Manager designed to help users efficiently track and manage their inventory. The primary requirements included account creation, user authentication, a database for storing inventory information, and the ability to add, edit, and delete inventory items. The application also included an optional SMS notification feature to alert users when inventory quantities reached a low stock threshold. The overall goal was to provide users with a convenient and organized way to manage inventory while reducing the need for manual tracking.

### 2. User Centered Design

To support user needs, I designed a login and account creation screen, an inventory display screen, screens for adding and editing inventory items, and an SMS notification settings screen. Throughout the design process, I focused on consistency, readability, accessibility, and straightforward navigation. I used clearly labeled buttons, organized inventory information, and kept consistent layouts to reduce confusion and make the application easier to navigate. These designs were successful because they allowed users to complete essential inventory management tasks without unnecessary complexity.

### 3. Coding and Development Approach

I approached development by breaking the application into smaller, manageable components. I first established the user interface before implementing the functionality behind each screen. I used Java, XML, and SQLite within Android Studio to develop the application, incorporating modular methods, input validation, database operations, and password hashing. Developing and testing individual features before integrating them into the complete application made troubleshooting more manageable. I will continue to apply these same strategies to future projects by establishing a clear development plan and implementing functionality incrementally.

### 4. Application Testing

I tested my application using the Android Studio emulator and debugging tools. My testing included account creation, login authentication, adding inventory items, editing existing items, deleting items, database persistence, and SMS notification functionality. I also tested application navigation and permission handling. This process was important because it helped identify issues that were not immediately apparent during development, particularly those involving database operations and SMS permissions. By resolving these issues and retesting the application, I was able to verify that its core functionality worked as intended.

### 5. Challenges and Innovation

One of the most significant challenges I encountered was transitioning from a visual user interface to a fully functional application with persistent data storage. I overcame this challenge by implementing a dedicated database helper class that managed user accounts and inventory records through SQLite. Another challenge involved implementing SMS notifications and testing permission handling within the Android emulator. I adapted my testing approach by using Android Debug Bridge (ADB) commands and diagnostic tools to troubleshoot the notification functionality. These experiences strengthened my problem solving skills and demonstrated the importance of adapting my development approach when encountering technical limitations.

### 6. Demonstration of Knowledge and Skills

I believe I was particularly successful in implementing the database and inventory management functionality. Integrating user authentication, password hashing, persistent data storage, and the ability to create, read, update, and delete inventory records demonstrated my understanding of mobile application development and secure data management practices. Connecting these features to a user focused interface allowed me to transform my original design into a fully functional application. This project demonstrates my ability to work through the complete mobile application development lifecycle, from initial planning and UI design to implementation, testing, and preparation for launch.

## Repository Contents

- `CS360 Project Three Inventory Manager Zander Taylor.zip` – My completed Android Studio project containing the application source code, finalized UI design, and supporting project files.

## Technologies Used

- Android Studio
- Java
- XML
- SQLite
- PBKDF2 password hashing
- Android SDK
- Android Debug Bridge (ADB)
- Git and GitHub

## Running the Application

1. Download the ZIP file from this repository.
2. Extract the ZIP file to a local directory.
3. Open the extracted project in Android Studio.
4. Allow Gradle to synchronize the project dependencies.
5. Select a compatible Android emulator or physical Android device.
6. Build and run the application.
