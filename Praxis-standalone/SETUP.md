# Praxis: standalone setup

Praxis has its own Google sign-in and installs as a real app with a cream status bar.
Patient records stay on the phone only. Nothing is stored on any server.

## 1. Host the files (free, about 5 minutes)

Option A, GitHub Pages
1. Make a free account at github.com and create a new public repository named `praxis`.
2. Click "Add file", then "Upload files". Drag in every file from this folder: index.html, sw.js, manifest.webmanifest and the three icon PNGs. Commit.
3. Repository Settings, then Pages. Under "Branch" choose `main` and `/ (root)`, then Save.
4. After a minute your address is `https://YOURNAME.github.io/praxis/`.

Option B, Netlify Drop: open app.netlify.com/drop and drag this folder in. You get an address right away.

The repository is public, so anyone with the address can open the empty app. Your patient data is never in the files.

## 2. Get a Google client ID (about 10 minutes)

1. Go to console.cloud.google.com and create a project called Praxis.
2. APIs and Services, then Library. Search "Google Calendar API" and click Enable.
3. APIs and Services, then OAuth consent screen. Choose External. Fill in the app name (Praxis) and your email. Under Scopes add `.../auth/calendar.events` and `.../auth/calendar.calendarlist.readonly`.
4. On the same screen, under "Test users", add your Gmail and Swati's Gmail. Leave the app in "Testing". This avoids Google's verification, and only the people you list can sign in.
5. APIs and Services, then Credentials, then Create credentials, then OAuth client ID. Type: Web application.
6. Under "Authorized JavaScript origins" add your site address with no path and no trailing slash, for example `https://YOURNAME.github.io`.
7. Create, then copy the Client ID (it ends in `.apps.googleusercontent.com`).

## 3. Install and connect

1. Open your site address in Chrome on the phone. Menu, then "Install app".
2. Open Praxis, go to Me, then the gear, then Google Calendar. Paste the Client ID and tap Connect Google. Choose your account and allow access. Google may say the app is unverified: tap Advanced, then continue. That is normal in Testing mode.
3. Tap "Load my calendars" and pick yours. For the shared calendar with Swati, turn on "Shared with partner" and pick the calendar you both can edit.

Google sign-in lasts about an hour. When it ends, Praxis asks again the next time you tap Sync or Connect Google.

## 4. Move your existing data

1. In the old Praxis (inside Claude): Me, gear, "Back up all data". Keep the praxis-backup.json file.
2. In the new app: Me, gear, "Restore from backup" and choose that file.

Make a backup now and then. The data lives only on the phone, so clearing browser data or losing the phone loses it.

## Swati

She installs the same site on her phone, signs in with her own Google account (she is a test user) and picks the same shared calendar. Her patients stay on her phone.

## Updating

Replace index.html in the repository. Phones pick up the new version the next time the app is opened online, and sometimes after a second open.

## 5. Make a real APK (optional)

An APK built with PWABuilder runs on Chrome, so Google sign-in works. Plain "website to APK" wrappers do not work, because Google blocks sign-in inside them.

1. Finish steps 1 to 3 so the hosted site works in Chrome.
2. Go to pwabuilder.com, paste your site address and tap Start. It should find the manifest and service worker.
3. Choose Package for stores, then Android. Fill in the package id (for example `com.yourname.praxis`), keep "Trusted Web Activity", and download the zip.
4. The zip holds a signed `.apk` for installing directly, an `.aab` for the Play Store, and `assetlinks.json`.
5. Upload `assetlinks.json` to your site inside a folder called `.well-known` (`https://YOURSITE/.well-known/assetlinks.json`). Without it the app shows a browser address bar at the top. On GitHub Pages, name the folder `.well-known` in the repository and add an empty file called `.nojekyll` to the repository root so the folder is not skipped.
6. Copy the `.apk` to the phone and install it. Allow "install unknown apps" when asked.
7. Add the same hosted address as an "Authorized JavaScript origin" in your Google Cloud client (already done in step 2). The APK uses that same address, so no new Google setup is needed.
