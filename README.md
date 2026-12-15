# CHATR

A black, white and grey real-time messaging PWA with email/password accounts, username discovery, private chats and group chats.

## Stack

- Vite for local development and production builds
- Firebase Authentication (Email/Password)
- Cloud Firestore for profiles, conversations and messages
- GitHub Pages for free static hosting
- Capacitor configuration for a future Android wrapper

## Firebase setup

1. Open the Firebase project whose project ID is `chatr-1870c`.
2. In **Authentication → Sign-in method**, enable **Email/Password**.
3. In **Firestore Database**, create a database and publish the included `firestore.rules`.
4. Keep the project on the Spark plan; do not enable billing.
5. The Firebase web config is in `firebase-config.js`. It contains public client configuration, not a service-account secret.

The first release focuses on text messages and group chats. Image upload uses Firebase Storage and may require a billing upgrade for newly created Storage buckets; leave it unavailable unless the Firebase console confirms it works on the free plan. Do not upgrade or add billing just to enable it.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

Note: `app.js` currently imports Firebase's browser SDK from Google's CDN. Installing the `firebase` npm package is not required for this implementation.

## Free deployment

A GitHub Actions workflow builds and deploys the site to GitHub Pages whenever changes are pushed to `main`.

In **Repository Settings → Pages → Build and deployment**, select **GitHub Actions**. After the workflow succeeds, the site should be available at:

https://salarkhurram989.github.io/CHATR/

## Android

The project includes Capacitor dependencies, but a signed APK is not committed. Build it using Android Studio and the Android SDK on a computer. Android packaging is separate from publishing the web app.

## Current limitations

- No end-to-end encryption; do not use for highly sensitive conversations.
- No push notifications, calls, typing indicators, blocking, reporting or account deletion yet.
- Username uniqueness is checked by the client and should be hardened with a trusted server-side transaction before a public launch.
- Firebase Spark has quotas; service availability and limits depend on Firebase's current plan terms.
