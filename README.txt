AREXA BATTLE — MAIN ADMIN + SUB ADMIN STARTER
================================================

Is ZIP mein:
1) main-admin.html — Owner/Main Admin login aur Sub Admin account generator
2) sub-admin.html — Sub Admin login
3) functions/index.js — Secure Firebase callable functions
4) functions/package.json
5) database.rules.fragment.json — roles ke liye rules ka fragment
6) bootstrap-owner.js — pehle Owner account ko owner claim dene ka one-time script

IMPORTANT:
- Yeh secure starter hai, aapke purane 159-line legacy admin panel ka complete replacement nahi.
- Purane admin panel ke features ko production mein migrate karne ke liye unke writes ko Cloud Functions ke through lana hoga.
- Project ke source instructions mein real-money deposits, UPI collection, cash withdrawals aur cash redemption disabled hain. Isliye is build mein UPI/QR payment collection/change feature nahi diya gaya.
- Firebase web config public app config hota hai, lekin service-account/private keys kabhi HTML mein mat daalna.
- Database rules ko seedha replace mat karna; pehle existing rules ka backup lo aur merge karo.

SETUP:
1. Firebase Console > Authentication > Email/Password enable karo.
2. Realtime Database enable/check karo.
3. functions/package.json mein Firebase Functions dependencies install karo.
4. functions/index.js mein project region/config verify karo.
5. Firebase Admin SDK se Owner account banao, phir secure environment se bootstrap-owner.js run karo:
   OWNER_UID="OWNER_FIREBASE_AUTH_UID" node bootstrap-owner.js
6. Deploy Cloud Functions and rules only after reviewing existing rules:
   firebase deploy --only functions
7. HTML files mein firebaseConfig object ko apne Firebase Web App config se replace karo.
8. Main Admin page par Owner login karo. Wahan username/password generate karke Sub Admin create hoga.
9. Sub Admin page par generated credentials se login karega.

Generated password sirf ek baar screen par show hota hai. Use safe jagah par copy karo.
