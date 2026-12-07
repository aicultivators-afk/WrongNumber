# WrongNumber — Random Text Chat Website (GitHub Pages Ready)

A sleek, minimalist, dark-mode random stranger text chat web app (**WrongNumber**), built as a single zero-build `index.html` file ready for **GitHub Pages**.

## Included Files

- `index.html` — Complete web app (Instant Match, Live Multi-Tab, Live Global Firebase mode, Bio pages, Live Translator with Bangla + 13 languages, Image & Voice messages, Voice Typing, 2-Player Mini-Games, Chat Logs, Privacy & Terms)
- `database.rules.json` — Ready-to-paste Firebase Realtime Database security rules (requires Anonymous Auth, enforces 500-char message limit & game sync)
- `README.md` — Deployment and security setup guide

---

## 1. Deploy to GitHub Pages (2 Minutes)

1. Create a new **public** repository on GitHub (for example, `wrongnumber`).
2. Upload `index.html`, `database.rules.json`, and `README.md` to the root of your repository:
   ```bash
   git init
   git add index.html database.rules.json README.md
   git commit -m "Initial commit: WrongNumber random text chat"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
   git push -u origin main
   ```
3. In your repository on GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. Open `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`.

---

## 2. Enable Real Cross-Device Stranger Chat (Free Firebase)

1. Create a free project at [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication → Sign-in method → Anonymous** (turn it ON).
3. Enable **Realtime Database** and paste the contents of `database.rules.json` into the **Rules** tab, then click **Publish**.
4. In **Project Settings → Your apps (Web)**, copy your `firebaseConfig` object and paste it into `FIREBASE_CONFIG` inside `index.html`.
5. *(Recommended)* Enable **Firebase App Check** with **reCAPTCHA v3** to block automated bots from hitting your database.
