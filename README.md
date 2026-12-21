# CSA — College Student Alerts

CSA is a student-friendly, installable Progressive Web App (PWA) for keeping college notices and reminders in one place.

## Features
- Add, search, filter and delete alerts
- Exam, assignment, event and general notice categories
- Mark alerts as read or unread
- Dashboard counts for total, unread and upcoming alerts
- Export alerts as JSON
- Responsive layout for desktop and mobile
- PWA manifest and service worker for install/offline app-shell support
- Stores alerts locally in the browser

## Run locally
Open `index.html` in a browser. For PWA installation and offline support, serve the app from HTTPS or localhost.

## Publish with GitHub Pages
1. Create a **Public** repository named `csa-student-alerts`.
2. Extract this ZIP and upload the five files inside the `csa-student-alerts` folder directly into the repository root:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon.svg`
   - `README.md`
3. Click **Commit changes**.
4. Open **Settings → Pages**.
5. Choose **Deploy from a branch**, select branch `main` and folder `/(root)`, then click **Save**.
6. Wait for GitHub Pages to publish. Your URL will look like:
   `https://YOUR-USERNAME.github.io/csa-student-alerts/`

## Install as an app
Open the published HTTPS link in Chrome or Edge. Use the browser's install option, or the **Install app** button when it appears. On mobile, use the browser menu and choose **Add to Home screen** if available.

## Project note
This is a frontend prototype. Alerts are saved in the current browser on the current device. A shared college-wide system with student/admin accounts, central storage and real push notifications needs a backend, authentication and a database.
