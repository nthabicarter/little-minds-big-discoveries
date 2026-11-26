TINY TAPS: HOSTING ON GITHUB PAGES (free offline link)
=======================================================

These files turn Tiny Taps into a web app with its own link. After it opens
once, it keeps working with NO internet, and it can be added to a home screen
like a real app (great for iPad and iPhone).

WHAT'S IN THIS FOLDER
- index.html ............ the game (all 18 games)
- manifest.webmanifest .. app name, icon and full-screen settings
- sw.js ................. saves the game on the device so it works offline
- icon-192.png, icon-512.png, apple-touch-icon.png ... app icons
- .nojekyll ............. tells GitHub to serve the files as they are
  (this file starts with a dot, so it may be hidden on your computer; that's ok)

STEP 1: MAKE A REPOSITORY
1. Sign in at github.com (a free account is fine).
2. Click the + at the top right, then "New repository".
3. Name it something short, for example: tinytaps
4. Choose "Public" (GitHub Pages is free for public repositories).
5. Click "Create repository".

STEP 2: UPLOAD THE FILES
1. On the new repository page, click "uploading an existing file".
2. Drag in ALL the files from this folder (not the folder itself).
   If .nojekyll doesn't show up, it's fine to skip it.
3. Click "Commit changes".

STEP 3: TURN ON GITHUB PAGES
1. In the repository, click "Settings", then "Pages" in the left menu.
2. Under "Build and deployment", set Source to "Deploy from a branch".
3. Pick the branch "main" and the folder "/ (root)", then click "Save".
4. Wait 1 to 2 minutes, then refresh. Your link appears at the top, like:
   https://YOUR-USERNAME.github.io/tinytaps/

STEP 4: TEST IT
- Open the link, play a game, then turn off Wi-Fi and reload: it still works.
- On iPad/iPhone (Safari): tap Share, then "Add to Home Screen".
- On Android (Chrome): tap the menu, then "Add to Home screen" or "Install app".

UPDATING LATER
If you get a new version of the game, upload the new index.html (replace the
old one), and in sw.js change 'tinytaps-v1' to 'tinytaps-v2' so devices pick
up the update.

GOOD TO KNOW
- Anyone who has the link can open it. Share it only with buyers (for example,
  in a message after purchase or inside the Start Here guide).
- If you'd like the link added to Start_Here.pdf, send it over once it's live.
