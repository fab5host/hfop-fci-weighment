HFOP FCI — PUBLIC ENTRY + ADMIN-ONLY PORTAL
============================================

WHAT THIS BUILD DOES
- Public users do NOT need to log in to submit a 14-column weighment register entry.
- Only the Admin can log in, read all records, search, print, and export CSV.
- Net weight is calculated automatically: Gross KG - Tare KG.
- Data is stored in the separate Firestore collection: wb_register.
- This build does not use or modify the old HFOP attendance/gate-pass collections.

FILES
- index.html
- assets/style.css
- assets/app.js
- firestore.rules.txt

IMPORTANT: CREATE THE ADMIN ACCOUNT BEFORE DEPLOYING
Firebase Authentication uses an email internally. The website maps the requested username:
  Username: HFOP-22-20261
  Firebase email: hfop-22-20261@hfop.app
The password is NOT stored in the website code.
Create this user manually:
1. Open Firebase Console > hfop-fci > Authentication > Users.
2. Click Add user.
3. Email: hfop-22-20261@hfop.app
4. Password: use the admin password you selected.
5. Add user.

FIRESTORE RULES
1. Firebase Console > Firestore Database > Rules.
2. Replace the rules ONLY if this is a brand-new, separate Firebase project with no other app collections/rules.
3. If the project already has rules or other app data, merge carefully; do not blindly replace.
4. Publish the rules.
These rules allow anonymous CREATE only in wb_register. Anonymous users cannot read, edit or delete records. Only the exact Admin email can read/manage records.

NETLIFY PHONE DEPLOYMENT
1. Extract the ZIP.
2. Open https://app.netlify.com/drop
3. Upload the extracted folder named HFOP_FCI_Public (the folder containing index.html).
4. Open the Netlify URL and test a public entry.
5. Test Admin Login after creating the Firebase Auth user and publishing rules.

ADMIN LOGIN
Username: HFOP-22-20261
Password: set in Firebase Authentication by the owner. It is intentionally not embedded in JavaScript.

SECURITY NOTES
- Firebase web config is public by design; Firestore Rules protect the database.
- Do not publish a Firebase Service Account private key or admin SDK JSON file.
- A public form can be spammed. Before heavy/official use, enable Firebase App Check and consider rate limiting via a trusted backend.
- This is an independent HFOP record utility, not an official FCI/FCI government system.
- Test the form, Admin login, search, CSV export and print before relying on it for official records.
