# NotYetDrawn — APK build instructions (Expo EAS)

This project is an Expo managed app prepared to build an Android APK using **EAS Build**.

## Two ways to get an APK
A) **Cloud build via GitHub Actions (recommended if you don't want to run anything locally).**
B) **Local build using eas-cli.**

---
A) Cloud build via GitHub Actions (no local build required)
1. Create a GitHub repository and push this project to the `main` branch.
2. Create an Expo token: `eas token:create` (or go to https://expo.dev/settings/tokens) and copy it.
3. In the GitHub repo settings → Secrets → Actions → add `EXPO_TOKEN` with the token value.
4. Push to `main` — the workflow `.github/workflows/eas-build.yml` will run and trigger EAS build.
5. Open the GitHub Actions run logs — the EAS build will output a downloadable APK link.

---
B) Local build using EAS CLI
1. Install Node.js and npm
2. Install eas-cli globally:
   ```bash
   npm install -g eas-cli
   ```
3. Login to expo:
   ```bash
   eas login
   ```
4. Configure EAS (if not present):
   ```bash
   eas build:configure
   ```
5. Start a build:
   ```bash
   eas build -p android --profile production
   ```
6. When the build completes EAS will provide a link to download the APK.

---
Notes:
- I cannot run the build from here; you must either trigger the GitHub workflow (option A) or run `eas build` locally (option B).
- If you want, I can push the project to a GitHub repo for you — you'll need to give me the repo name and confirm (I cannot access your GitHub without you authorizing an OAuth connection here).
