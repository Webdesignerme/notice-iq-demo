# Notice IQ

Notice IQ is a beginner-friendly college notice manager built with HTML, CSS, JavaScript, and Firebase. Students can browse and search notices; administrators can publish, edit, and remove notices and attach PDF files.

## Run the project

This is a static website. Open it through a local web server (not as a `file://` URL), for example with the VS Code Live Server extension or:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Connect Firebase

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/).
2. Register a **Web app** in the project settings and copy its configuration.
3. Open `firebase-config.js` and replace the example values with your web app config.
4. In **Authentication → Sign-in method**, enable **Email/Password**.
5. Create a **Cloud Firestore** database and publish the rules from `firestore.rules`.
6. Create a **Firebase Storage** bucket and publish the rules from `storage.rules`.
7. Serve the website locally as described above, then register a student account or sign in with an existing account's email and password. Students use the main site; administrators use the linked `admin.html` portal. After authentication, the app verifies the Firestore role and routes admins to the admin portal. If a student profile is missing but the Firebase Auth account has a display name and email, the app repairs it as a student profile on sign-in; administrator profiles still need to be created explicitly.
8. To grant administrator access, first create the trusted administrator's account in **Authentication → Users**. Find that account's UID and, in Firestore, create `users/{UID}` with fields `name` (string), `email` (string), and `role` (string) set to `admin`. The administrator signs in with their own Firebase email and password and is routed to the administrator workspace. Never share or store administrator passwords in this client app.

New sign-ups are always students. Never grant the `admin` role through the registration form. Firebase web configuration is safe to include in a client app; access control is enforced by the Firebase security rules, not by hiding the config.

Authentication uses browser-session persistence and clears any existing signed-in state on page load. Users must enter their credentials again after reloading or reopening a portal.

## Features

- Email/password sign-up and sign-in
- Student and administrator roles
- Search notices by title or description
- Filter by department and important notices
- Admin create/edit/delete actions
- PDF upload, download, and removal from Firebase Storage
- Optional notice expiry date and important flag
- Responsive layout for phones and desktops

## Data model

- `users/{uid}`: `name`, `email`, `role`
- `notices/{noticeId}`: `title`, `description`, `department`, `important`, `expiryDate`, `fileName`, `fileUrl`, `storagePath`, `createdAt`, `updatedAt`, `createdBy`
- Storage files: `notices/{uid}/{uniqueFileName}.pdf`

Expired notices are hidden from the student notice list. Firestore timestamps are written by the app and notices are sorted newest first.
