# Christ Gospel Church - Financial Department App
Bernard Farm, Paynesville City, Monrovia, Liberia

## 1. Google Sheet and server
1. Create a new Google Sheet. Open Extensions > Apps Script.
2. Delete the default code, paste all of `Code.gs`, save.
3. Choose `setup` in the toolbar, press Run, and allow the permissions. The sheet gets four tabs (Records, Activity, Admins, Settings) and the three accounts.
4. Deploy > New deployment > Web app. Execute as: Me. Who has access: Anyone. Copy the Web app URL.
5. In `index.html`, put that URL in `const SERVER_DEFAULT='';` (or paste it once in the app's Connect box).

## 2. GitHub
Upload every file (keep the `.github` folder). Settings > Pages > Source: GitHub Actions. Never upload passwords.
