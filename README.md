# MERSAD: prototype

## Put it online
1. **Firebase** (the shared database, so all phones see the same incidents live): at console.firebase.google.com create a project, add a **Web app**, and paste its config object into `const FIREBASE=null` in index.html.
2. Create a **Firestore** database in **test mode**. This lets the app read and write without security rules. Anyone can access it for a limited time, so use fake data only; passwords are stored as plain text.
3. **Host it** on GitHub Pages: create a public repository, upload the files inside this folder, then Settings > Pages > Deploy from a branch > main, / (root). This gives an HTTPS link, which browsers require before sharing GPS location. (Netlify links time out on many Egyptian networks.)

Without step 1 it only syncs between tabs of one browser.

## Demo accounts (password 1234, signup OTP 123456)
- Admin: 01000000000
- Users: 01000000001, 01000000002
- Institutions: 01100000001 to 01100000025. Cairo: 01 fire, 02 ambulance, 03 police, 04 gas, 05 electricity, 06 traffic, 07 hospital. 08 Giza fire, 10 Alexandria fire.

## 3-phone test
Use "اختبار" to choose a simulated location.
1. Phone 1 (01000000001), Cairo: report a fire. Phone 3 gets no warning yet.
2. Phone 3 (01000000002), Cairo.
3. Phone 2 (01100000001): tap استلمت. Phone 3 now gets the warning.
4. Phone 3: tap فهمت, reload, choose Giza: no warning. Choose Cairo: it returns.
5. Phone 2: تم الحل. The marker and warning disappear.
6. Repeat in Alexandria with 01100000010.
7. Remote test: phone 1 picks طريق صحراوي بعيد. 01100000008 sees it marked as far from services.

For the 3-confirmations path, sign up 3 extra users near the report and tap أؤكد.

## Not included yet
English toggle, geohash queries (every device loads all records), "أنا بخير", blood donation, volunteers. Photos are compressed into Firestore (Firebase Storage needs a paid plan). Offline reports send only while the page stays open. Institution coverage is a 100 km radius.
