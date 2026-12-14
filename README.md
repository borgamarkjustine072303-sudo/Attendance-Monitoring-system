# Universal QR Attendance — GitHub Pages Web Version

This folder is prepared for GitHub Pages. It includes the Firebase web app, the live camera QR scanner UI, camera selection, rear-camera preference, and employee IDs in the `EMP-2026-0001` format.

## Publish on GitHub Pages
1. Create or open your GitHub repository.
2. Upload **all files in this folder** to the repository root (especially `index.html`, `firestore.rules`, and `storage.rules`).
3. Open repository **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for deployment and open the published `https://<username>.github.io/<repository>/` address.

## Camera requirements
- Use the published GitHub Pages `https://` address. Browsers restrict camera access on insecure origins and direct `file://` pages.
- Allow camera permission in the browser when prompted.
- Use a current version of Chrome or Edge.
- The camera selector lets you switch between available cameras. The app prefers a rear-facing camera when the device reports one.
- On phones, open the GitHub Pages link directly in the browser, not inside an in-app preview.

## Firebase requirements
The existing Firebase project configuration is retained. In Firebase Authentication, enable Email/Password. In Firestore, create a `users/{uid}` document for each login account with `email` and `role` fields. Publish `firestore.rules` in Firestore Rules. Add your GitHub Pages domain to Firebase Authentication → Settings → Authorized domains if it is not already listed.

## Important
GitHub Pages serves static files over HTTPS, which allows browser camera APIs when permission is granted. GitHub Pages does not replace Firebase: login, employee data, and attendance still use the configured Firebase project and require internet access.
