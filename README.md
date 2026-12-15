# CHATR
Black/white/grey messaging app starter: private chats, group chats, image sharing and PWA shell.

## Required free Firebase setup
1. Create a Firebase project at https://console.firebase.google.com.
2. Add a Web App; copy its config into firebase-config.js.
3. Enable Authentication → Email/Password.
4. Create Firestore Database and publish firestore.rules.
5. Enable Storage and publish storage.rules if image sharing is wanted.

The source is not live until these steps are completed. Firebase Spark has quotas and region/feature limits; check current pricing and quota eligibility. No service-account key belongs in this repository.

## Free GitHub Pages hosting
Repository Settings → Pages → Deploy from a branch → main → /(root) → Save. Wait for the Pages deployment. Expected URL: https://salarkhurram989.github.io/CHATR/ .

## Android
Install Android Studio, Android SDK and Node.js (free). This is a PWA and can be wrapped with Capacitor in a later Android build. No signed APK is included.

## Limitations
Username uniqueness is only client-checked and needs a trusted server transaction for production. No E2E encryption, push notifications, read receipts, typing indicators, presence, blocking, reporting, moderation or account deletion. Do not use for sensitive conversations; this is not production-audited.
