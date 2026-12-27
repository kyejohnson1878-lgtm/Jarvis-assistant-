J.A.R.V.I.S. GitHub Pages deployment

1. Create a NEW public GitHub repository named jarvis-assistant (or another name).
2. On the repository page choose Add file > Upload files.
3. Extract this ZIP first, then upload these four files directly into the repository root: index.html, manifest.webmanifest, sw.js, icon.svg.
4. Commit the upload to the main branch.
5. Open Settings > Pages. Under Build and deployment choose Deploy from a branch.
6. Choose branch main and folder /(root), then Save.
7. Wait for GitHub Pages to publish. Your URL will be https://YOUR-USERNAME.github.io/REPOSITORY-NAME/
8. On the Moto G35 open that URL in Chrome. Use the browser menu > Install app (or Add to Home screen). After installation, launch J.A.R.V.I.S. from its new home-screen icon; it opens standalone without Chrome's address bar.

Notes: This is a PWA, not a native APK. The speech button uses browser speech recognition where supported. It does not provide reliable always-on wake-word detection or background listening. Reminders are checked while the app is running; Android may suspend background activity. Do not put private API keys in the public repository.
