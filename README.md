# CHATR

CHATR is a lightweight, browser-based messaging app built around a simple black, white, and grey interface. It is designed to support account-based conversations, private chats, and group chats.

> **Project status:** In development. Features and setup instructions may change as the project evolves. Do not use CHATR for sensitive or confidential conversations.

## Features

- Create an account and sign in with an email address and password.
- Choose a username for discovery.
- Start private conversations.
- Create and participate in group chats.
- Send and receive text messages using Cloud Firestore.
- Use the web app in a modern browser.

The exact feature set available in a deployed version depends on the current code and Firebase project configuration.

## Technology

- **Vite** — development server and production build.
- **Firebase Authentication** — email-and-password sign-in.
- **Cloud Firestore** — user profiles, conversations, and messages.
- **GitHub Actions** — automated build and deployment workflows.
- **Firebase Hosting / GitHub Pages** — supported web-hosting options.
- **Capacitor** — groundwork for a possible Android app.

## Getting started

### Requirements

- Node.js (use a current supported LTS release).
- npm, which is included with Node.js.
- A modern web browser.
- A Firebase project that you control.

### Run the project locally

1. Clone this repository:

   ```bash
   git clone https://github.com/salarkhurram989/CHATR.git
   cd CHATR
   ```

2. Install the project dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local address printed in the terminal (usually `http://localhost:5173`).

To create a production build, run:

```bash
npm run build
```

The generated website files are placed in the `dist/` directory.

## Firebase configuration

CHATR uses Firebase for authentication and data storage.

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register a Web app in the Firebase project.
3. Copy its web-app configuration into `firebase-config.js`, following the structure already in that file.
4. In **Authentication → Sign-in method**, enable **Email/Password**.
5. Create a **Cloud Firestore** database.
6. Publish the security rules from `firestore.rules` in **Firestore Database → Rules**.
7. Review the Firebase usage limits before making the app publicly available.

The Firebase web configuration is intended for browser applications. It is not a service-account private key. Never commit service-account JSON files, private keys, passwords, or other server credentials to the repository.

### Free-tier note

The app is intended to be deployable using Firebase's no-cost Spark plan, subject to the current quotas and terms. Usage limits can apply. Do not enable billing simply to follow this guide. Features that depend on services unavailable on the free plan should remain disabled unless you have reviewed the cost implications.

## Deploying the website

You can use either of the deployment workflows included in this repository.

### Option A: GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Push changes to the `main` branch.
4. Open the **Actions** tab and wait for the Pages workflow to complete successfully.

The site will normally be available at:

[https://salarkhurram989.github.io/CHATR/](https://salarkhurram989.github.io/CHATR/)

### Option B: Firebase Hosting

The Firebase Hosting workflow is manually triggered from GitHub Actions.

1. Make sure Firebase Hosting is enabled for your Firebase project.
2. Create a service account credential with the permissions required to deploy Firebase Hosting.
3. In the GitHub repository, open **Settings → Secrets and variables → Actions**.
4. Add a repository secret named `FIREBASE_SERVICE_ACCOUNT_CHATR_1870C`.
5. Set the secret's value to the complete service-account JSON content. Keep this credential private; never add it to a source file or share it publicly.
6. Open **Actions → Deploy CHATR to Firebase Hosting → Run workflow** and run it from the `main` branch.

If the workflow succeeds and the Firebase Hosting site is configured, the default project URL is:

[https://chatr-1870c.web.app](https://chatr-1870c.web.app)

Deployment requires the repository secret and appropriate Firebase permissions. A successful build alone does not mean that the website has been deployed.

## Android

The repository includes Capacitor dependencies as a starting point for Android packaging. A ready-to-install, signed APK is not included. Building an Android app requires Android Studio, the Android SDK, and the necessary signing configuration. Android packaging is separate from deploying the web version.

## Security and limitations

- CHATR does **not** currently provide end-to-end encryption. Messages should not be treated as private from the service infrastructure.
- Do not use CHATR for passwords, financial information, confidential files, or other sensitive content.
- Push notifications, voice/video calls, typing indicators, blocking, reporting, and account deletion are not currently documented as available features.
- Firebase security rules must be configured and tested before opening the app to public users.
- Firebase quotas and service terms can change; check the official Firebase documentation before deploying at scale.

## Contributing

Contributions, bug reports, and practical suggestions are welcome. Before submitting a change:

1. Explain the issue or improvement.
2. Keep changes focused and compatible with the existing project.
3. Test the app locally with `npm run dev` and verify a production build with `npm run build`.
4. Never include private credentials or real user data in commits or issue reports.

## License

No license has been specified yet. Unless a license is added to this repository, the default copyright rules apply; do not assume the code is open for reuse or redistribution.
