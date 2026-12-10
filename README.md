# ContactsReader

An Android application built with Java that reads and displays device contacts using Android's `ContactsContract` Content Provider and runtime permissions.

## Features

- **Runtime Permissions**: Safely checks and requests `READ_CONTACTS` permission at runtime following modern Android guidelines.
- **Content Provider Query**: Queries the device's contacts database using `ContentResolver` to retrieve contact names and phone numbers sorted alphabetically.
- **Dynamic UI**: Displays loaded contacts in a scrollable `ListView`.

## Project Structure

- `MainActivity.java`: Handles permission requests (`checkPermissionAndLoad`, `onRequestPermissionsResult`) and queries the contacts content provider (`loadContacts`).
- `AndroidManifest.xml`: Declares the required `READ_CONTACTS` permission and main activity configuration.
- `activity_main.xml`: UI layout containing a Load Contacts button and a ListView.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ContactsReader.git
   ```
2. Open the project in **Android Studio**.
3. Sync Gradle and run the app on an Android emulator or physical device.
4. Tap **Load Contacts**, grant the permission when prompted, and view your contacts.
