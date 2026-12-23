# The Cozy Cottage Homekeeper

A phone-first installable Progressive Web App (PWA) for personal household checklists and home maintenance reminders.

## Included
- Daily reset, weekly room rhythm, monthly tasks, seasonal and yearly care
- Home-care reminder log with frequency, due date, and notes
- Local browser saving, offline cache, and JSON export/import backup
- Responsive layout for phone and desktop

## Important storage note
This version saves data in the browser on the device where you use it. It does **not** automatically sync between your iPhone and computer. Use Export backup / Import backup to move a copy between devices. Cloud sync would require adding a secure account/database service.

## Publish it so you can open it outside ChatGPT
1. Create a GitHub account if you don't already have one.
2. Create a new public repository named `cozy-cottage-homekeeper`.
3. Upload all four files in this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the repository root.
4. In the repository, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. GitHub will provide a website address after publishing. Open that address on your iPhone in Safari.
7. In Safari, tap **Share → Add to Home Screen**. Turn on **Open as Web App** if shown, then tap Add.
8. Open the same website address on your computer to use the desktop layout.

The exact GitHub menus can change. Keep the repository and website address private if you prefer not to make your personal home routines public; GitHub Pages generally requires a public repository on the free tier.

## Privacy
This is a static app and has no sign-in or cloud database. Checklist and maintenance data stays in that browser's local storage. Do not enter sensitive information. Export a backup periodically.
