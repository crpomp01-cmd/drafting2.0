FIELD DRAFTING SHEET: install on iPhone, iPad or Android

WHAT'S IN THIS FOLDER
  index.html             the app
  manifest.webmanifest   app name and icons for the Home Screen
  sw.js                  lets the app work offline
  apple-touch-icon.png, icon-192.png, icon-512.png, icon-maskable-512.png   Home Screen icons
  favicon.svg, favicon.ico   browser tab icon

1. PUT IT ONLINE (free, GitHub Pages, easiest on a computer)
  a. Sign in at github.com and create a new PUBLIC repository, e.g. "drafting".
  b. Click "uploading an existing file" and drag in all 9 files above
     (the files themselves, not the folder; index.html must be at the top level).
  c. Click "Commit changes".
  d. Settings > Pages > Source "Deploy from a branch", Branch "main", folder "/ (root)", Save.
  e. After a minute or two your link appears, e.g. https://yourname.github.io/drafting/

2. INSTALL ON IPHONE OR IPAD
  a. Open the link in Safari.
  b. Tap the three dots (or Share) > Share > Add to Home Screen.
  c. Keep "Open as Web App" on and tap Add.
  d. Open it once from the new icon while you have signal. After that it works offline.
  (Android: open the link in Chrome > menu > Add to Home screen / Install app.)

3. YOUR DATA
  Drawings you save (My drawings) are stored on that device, inside the installed app.
  They are not uploaded anywhere and are separate from the Claude version of the app.
  Back up regularly: Backup > "Back up all saved drawings" > Save to Files / iCloud Drive.
  "Open backup file" restores them on any device.

4. UPDATING LATER
  a. Upload the new index.html to the repository (Add file > Upload files).
  b. Edit sw.js and change VERSION, e.g. 'fds-4' to 'fds-5', then commit.
  c. Open the app on your phone twice: the first launch downloads the update.

TROUBLESHOOTING
  404 page: index.html is inside a subfolder, or the site needs a few more minutes.
  No "Open as Web App" toggle or blank icon: check the manifest and PNG files were uploaded.
  Changes not showing: change VERSION in sw.js, then open the app twice.
