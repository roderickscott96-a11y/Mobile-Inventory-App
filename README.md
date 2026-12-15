# CS 360 Portfolio Artifact: Stockroom Inventory

**Course:** CS 360 – Mobile Architect & Programming  
**Project option:** Option 1 – Inventory App  
**Developer:** Roderick Scott  
**Platform:** Android (Java and SQLite)

## Portfolio artifact

The completed Project Three Android Studio project is available in the repository as **`RoderickScott_Option1_ProjectThree_Final.zip`**. It includes the UI designed for Project Two and the functional code developed for Project Three.

## Reflection

### 1. App requirements, goals, and user needs

I developed **Stockroom Inventory** to help warehouse staff track items without relying on handwritten counts or disconnected records. The app needed to support account creation and login, a grid of inventory items, adding and removing products, editing quantities, and SMS notifications when stock reaches zero. The main goal was to make stock information easier to find, update, and trust during everyday work.

### 2. Screens, features, and user-centered UI decisions

I designed a login and account-creation screen, an inventory dashboard, an add/edit item form, an item-details screen, and SMS settings. The dashboard keeps item names, quantities, and stock status visible so an employee can identify the item they need without navigating through several menus. Quantity controls are located near each item, while the add, edit, and delete actions have clear labels. The SMS settings explain why the app requests permission and allow users to continue using inventory features when they decline it. These choices support a straightforward workflow for users who may need to update records quickly.

### 3. Coding approach and reusable strategies

I used the Project Two UI as a starting point rather than redesigning the app while coding it. I separated responsibilities into activities and supporting database logic, used consistent names, and connected each screen to the data it needed. SQLite stores users and inventory records persistently. I implemented the features in manageable pieces, building and checking the app after changes. In future projects, I would use the same strategy of starting with a clear UI, keeping data operations separate, and testing one workflow at a time.

### 4. Testing and what it revealed

I built the project successfully in Android Studio and tested it in the Android Emulator. My tests included creating an account, signing out and back in, rejecting an incorrect password, adding an item, adjusting its quantity, deleting an item, and reopening the app to confirm saved records remained. I also tested an SMS zero-stock alert with permission granted and verified that inventory continued to work with permission denied. Testing matters because an app that compiles or looks complete may still fail in normal use. Reopening the app was especially useful for checking that the inventory grid reflected saved database records rather than temporary sample data.

### 5. Innovation and challenges

One challenge was moving from a screen that displayed sample inventory to an interface that reflected real, persistent data. I had to connect the grid and quantity controls to database actions while preserving the layout developed in Project Two. I also worked through Android Studio and Gradle dependency issues during the course. Resolving those build issues taught me to isolate the actual error, verify the project configuration, and test changes rather than replacing unrelated files. For SMS, I treated permission denial as a normal situation instead of allowing it to stop inventory work.

### 6. Component demonstrating my skills

I am particularly proud of the **inventory grid connected to SQLite**. It brings together interface design, database operations, input handling, and persistent storage in a workflow a warehouse employee could use. Creating an item, changing its quantity, closing the app, and finding the updated information after reopening it showed me how the separate pieces of an Android application work together.

## Technologies and features

- Android Studio and Java
- XML layouts and Android UI components
- SQLite for account and inventory records
- Inventory create, read, update, and delete (CRUD) workflows
- Runtime SMS permission handling and zero-stock alerts

## Notes

This application was developed as a course project. The repository contains the source project for review and is not a production deployment. Public distribution would require additional testing, security review, and an SMS delivery approach consistent with app-store policies.
