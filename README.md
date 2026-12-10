# pmellon50-HockeyTrax2

Hockey Tracker: an installable web app for tracking hockey player and team stats.


Files: index.html (the app), privacy.html (public privacy policy), manifest.webmanifest, sw.js (offline and updates), icons/.

## 1. Fill in your details (2 minutes)
Search for these three placeholders in BOTH index.html and privacy.html and replace them:
- [Your name or company]
- [your email address]
- [effective date]

## 2. Put it online with free HTTPS (pick one)
- Cloudflare Pages: Workers & Pages > Create > Pages > Upload assets, drag this whole folder in.
- Netlify: app.netlify.com/drop, drag the folder in.
- GitHub Pages: upload the files to a repo, Settings > Pages, deploy from the main branch.
Then add your own domain in the host's Domains / Custom domain settings. HTTPS is issued automatically.

## 3. Check it
- Open https://yourdomain/ on an Android phone in Chrome. After a moment the menu offers "Install app". Install it and open it from the home screen.
- Turn on airplane mode and reopen it: the app should still load.
- Open https://yourdomain/privacy.html. This is the web address to give any app store or customer who asks for a privacy policy.

## 4. Updating
Upload the new files over the old ones. The service worker loads fresh files whenever the phone is online, so people get updates the next time they open the app. When you change the file list, also change the version name at the top of sw.js (hockey-tracker-v1 to v2).

## Printing reports
Reports tab > pick a report > Print report. Use "Print all player reports" for one page per player (team name, logo and player name/number in the header, last-modified date in the footer). In the print dialog choose a printer or Save as PDF. Tip: in Chrome, turn on "Background graphics" if you want the logo colors.

## Save to OneDrive (one-time setup, about 10 minutes)
The app saves a backup file to the user's own OneDrive (Apps folder) through Microsoft sign-in. You need a free Microsoft app registration:
1. Go to entra.microsoft.com > App registrations > New registration. Name it "Hockey Tracker" (this name becomes the folder name under OneDrive > Apps).
2. Supported account types: "Accounts in any organizational directory and personal Microsoft accounts".
3. Redirect URI: platform "Single-page application (SPA)". Add your site address exactly as people open it, for example https://yourdomain.com/ and also https://yourdomain.com/index.html.
4. After creating it, copy the Application (client) ID.
5. API permissions > Add a permission > Microsoft Graph > Delegated: Files.ReadWrite.AppFolder and offline_access (User.Read can stay).
6. In index.html, find MS_CLIENT_ID='' near the top of the script and paste the ID between the quotes. Upload the file again.
7. In the app: Games tab > OneDrive > Connect OneDrive. After connecting, tap Save to OneDrive. The app also saves after you tap End game. Restore from OneDrive asks you to confirm before replacing anything.
Notes: the access token is kept in the browser on that device. Work or school accounts may need an admin to approve the permission.

## Before you charge anyone
- The Unlock Pro (test mode) and Reset to Free buttons take no payment. Replace them with a real checkout (for example Stripe) and a plan check on a server.
- Sign-in is stored on the device only. Add real accounts (Firebase Auth or Supabase) before relying on it.
- Data lives in each person's browser storage. Tell users to use Download backup, and clearing site data erases everything.
