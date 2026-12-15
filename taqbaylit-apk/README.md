# Taqbaylit APK builder

1. Create a free account at github.com and make a new repository (private is fine).
2. Upload everything in this folder to it (keep the folder structure, including the hidden .github folder).
3. Open the repository's Actions tab. The "Build APK" workflow runs by itself (about 5 minutes).
4. When it shows a green tick, open the run and download "taqbaylit-apk" under Artifacts. Unzip it to get app-debug.apk.
5. Send app-debug.apk to your friend. On his phone he opens it and allows "Install unknown apps" when asked.

To update the app later, replace www/index.html in the repository and the workflow builds a new APK.
