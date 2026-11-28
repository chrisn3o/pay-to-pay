PAY TO PAY - installable web app
================================

What is in this folder
  index.html             the app
  manifest.webmanifest   tells phones its name, colours and icon
  sw.js                  makes it work offline
  icons/                 the app icons
  fonts/                 the two typefaces, with their licences

It must be opened from a web address that starts with https://
Opening index.html straight from your files will show the app, but your
phone will not offer to install it.

Put it online (free)
  Netlify:      sign in at netlify.com, choose to deploy manually, and drag
                this whole folder onto the page. You get an https address.
  GitHub Pages: create a repository, upload everything in this folder, then
                turn on Pages in the repository settings.

Install it on Android
  1. Open your new https address in Chrome.
  2. Tap the three dots, then "Add to Home screen" or "Install app".
  3. Tap Install. The ghost icon appears on your home screen and in your
     app drawer, and the app opens full screen.

Your data
  Entries are saved on the device only. Nothing is uploaded.
  Setup > Save a backup writes a file to your downloads.
  Setup > Restore a backup loads one. The first screen offers this too.
  Do NOT upload your backup file with the app. Keep it private.

Updating the app later
  Replace the files online, and change VERSION at the top of sw.js
  (for example to pay-to-pay-v2) so phones fetch the new copy.
