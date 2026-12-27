# College OS — Netlify + Firebase setup

This project is a static single-page admin dashboard. It uses Firebase Authentication and Cloud Firestore directly from the browser. No build command is required.

## Files
- `index.html` — dashboard and Firebase web client
- `firestore.rules` — restrictive database rules

## 1. Create Firebase project
1. Open https://console.firebase.google.com/
2. Create a project.
3. In Project settings > General > Your apps, add a Web app (`</>`).
4. Copy the Firebase web configuration object.
5. Open `index.html` in GitHub and replace all six `PASTE_...` values in `firebaseConfig`.
   - `apiKey`
   - `authDomain`
   - `projectId`
   - `storageBucket`
   - `messagingSenderId`
   - `appId`

The Firebase web config is not an admin secret. Do not put service-account JSON or private keys in this file.

## 2. Enable sign-in
1. Firebase Console > Build > Authentication > Get started.
2. Sign-in method > enable Email/Password.
3. If you want Google login, enable Google too.
4. Authentication > Settings > Authorized domains: add your Netlify domain, e.g. `your-site.netlify.app`.

## 3. Create Firestore and publish rules
1. Firebase Console > Build > Firestore Database > Create database.
2. Choose a region close to your users and create the database.
3. Open the Rules tab.
4. Replace the rules with the complete contents of `firestore.rules`.
5. Publish.

Do not deploy publicly while Firestore is still in test mode.

## 4. Create your first administrator (important)
The app intentionally creates new self-registered profiles with `role: "student"`. It never lets a public signup choose `admin`.

1. Open the deployed site and create your account using email/password.
2. Firebase Console > Authentication > Users. Find your account and copy its UID.
3. Firestore Database > Data > Start collection (if needed), collection ID: `users`.
4. Create a document whose Document ID is exactly your Firebase Auth UID.
5. Add fields:
   - `uid` — string — your UID
   - `name` — string — your name
   - `email` — string — your account email
   - `role` — string — `admin`
6. Save. Sign out of the website and sign in again.

If the profile already exists, edit its `role` field to `admin`. Only trusted project owners should have permission to do this in Firebase Console.

## 5. Deploy to Netlify using GitHub (iPhone/iPad)
1. Create a GitHub repository, e.g. `college-os`.
2. Upload `index.html` and `firestore.rules` to the repository root. Make sure the website file is named exactly `index.html` (lowercase).
3. Open https://app.netlify.com/ and sign in with GitHub.
4. Add new project > Import an existing project > choose GitHub > select your repository.
5. Deploy settings:
   - Branch: `main`
   - Build command: leave blank
   - Publish directory: `.`
6. Select Deploy. Netlify will provide a `*.netlify.app` address.
7. Add that exact domain to Firebase Authentication > Settings > Authorized domains if it is not already listed.

For a static HTML project there is no build step. When the repository is connected, future commits trigger new deployments.

## 6. Important security and production notes
- Firestore rules are the actual data boundary; hiding buttons in the page is not security.
- This starter has an admin-only management dashboard. Non-admin users can authenticate but cannot access the dashboard data.
- Promote accounts only from the trusted Firebase Console. Do not expose admin service-account keys in browser code or GitHub.
- Add Firebase App Check, backups, audit logging, and a tested role approval process before handling real student/financial records.
- This is a functional starter, not a certified student information system. Review privacy, retention, access, and college policy requirements before real deployment.
