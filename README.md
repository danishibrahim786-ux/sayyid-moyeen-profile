# Sayyid Moyeen Ali Shihab Thangal Profile

Static profile website hosted using Firebase Hosting and deployed from GitHub Actions.

## Firebase setup (one-time)
1. In Firebase Console, create/select project `sayyid-moyeen-ali-shihab`.
2. Enable **Hosting** and register the web app/site.
3. In Google Cloud Console for that project, create a service account with Firebase Hosting Admin access, create a JSON key, and copy the full JSON key contents.
4. In this GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**.
5. Add secret named `FIREBASE_SERVICE_ACCOUNT` and paste the full service-account JSON.
6. Confirm the Firebase project ID in `.github/workflows/firebase-hosting.yml` matches your project.
7. Push to `main` (or run the workflow manually under Actions). GitHub Actions will deploy to Firebase Hosting.

Firebase URL will be shown in Firebase Console → Hosting after the first successful deploy (usually `https://PROJECT_ID.web.app`).

Before public launch, replace the contact/social/photo placeholders in `index.html` with verified details.


Firebase deployment trigger check: workflow runs automatically after repository updates.
