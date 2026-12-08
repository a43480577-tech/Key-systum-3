# CARROM KING 001 — GitHub Starter

## Files
- `index.html` — public license portal
- `steps.html` — Earnlinks step page
- `admin.html` — Firebase Email/Password + Admin UID login and key management
- `firebase-config.js` — Firebase Web configuration and allowed Admin UID
- `assets/logo.png` — add your logo here

## Setup
1. Firebase Console → Authentication → Sign-in method → enable Email/Password.
2. Authentication → Users → create the Admin account. Confirm its UID exactly matches the UID in `firebase-config.js`.
3. Realtime Database → Rules: set the Admin-only rules below, replacing the UID with your own.
4. Upload all files and the `assets` folder to the same GitHub repository root. Enable GitHub Pages.
5. Open `admin.html` on your GitHub Pages domain and sign in.

## Realtime Database Rules
```json
{
  "rules": {
    ".read": "auth != null && auth.uid == '9947St7aITUFejzM8OTE9dTrzCT2'",
    ".write": "auth != null && auth.uid == '9947St7aITUFejzM8OTE9dTrzCT2'"
  }
}
```

## Important limitations
- This is an Admin dashboard starter. It stores keys under `/licenses/{KEY}` with `expiresAt`, `deviceLimit`, `status`, `createdAt`, and `activatedDevices`.
- `deviceLimit` is currently saved as a setting only. Actual phone activation counting and enforcement are NOT implemented in these static files.
- Android app license verification is NOT implemented. It needs a trusted backend/API; do not put Firebase service-account credentials or database secrets in HTML or Android APK.
- `index.html` deliberately does not generate a working license key in the browser. A public browser-generated key would bypass Admin-controlled expiry/device rules. Connect it to a backend when you are ready.
- The old `UKM-` prefix is retained for generated admin keys.
- The Firebase Web API key is intended to be present in web client config; protect data with Authentication and Database Rules.
