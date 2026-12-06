# Money Tracker — setup

A personal finance tracker with Google sign-in. Each user's data is stored in Firebase Firestore and locked to their own Google account by the security rules in `firestore.rules`.

## 1. Create the Firebase project (free)

1. Go to https://console.firebase.google.com and click **Create a project**. Any name works (for example `money-tracker`). Google Analytics is optional.
2. **Turn on sign-in:** Build > Authentication > Get started > Sign-in method. Enable **Google** (choose your support email) and **Email/Password**, then Save.
   Under Authentication > Settings > Authorized domains, add your website's address (for Render: `money-tracker-ai7v.onrender.com`).
3. **Create the database:** Build > Firestore Database > Create database > choose a location near you > start in **production mode**.
4. **Paste the security rules:** in Firestore, open the **Rules** tab, replace everything with the contents of `firestore.rules`, and click **Publish**.
5. **Register the website:** Project settings (gear icon) > General > Your apps > the `</>` (Web) icon > give it a name > Register. Copy the `firebaseConfig` values shown.
6. Open `public/index.html`, find `PASTE YOUR FIREBASE CONFIG HERE` near the bottom, and replace the `PASTE_...` values with yours. (This config is not a password; it's safe in a public website. The security rules are what protect your data.)

## 2. Put it online

### Option A: Firebase Hosting (recommended, needs a computer once)

Install Node.js from https://nodejs.org, then in a terminal inside this folder:

```
npm install -g firebase-tools
firebase login
firebase use --add            (pick your project)
firebase deploy
```

Your site will be live at `https://YOUR-PROJECT-ID.web.app`. That address is already approved for sign-in. Run `firebase deploy` again after any change.

### Option B: Any static host (Netlify, GitHub Pages, Render, Vercel)

Upload just the `public` folder. Then add the site's address (for example `my-money.netlify.app`) in Firebase: Authentication > Settings > **Authorized domains** > Add domain. Sign-in won't work until you do.

## Notes

- Amounts are stored in whole cents, so totals are exact. Balance = starting balance + money in − money out.
- Entries added while offline are saved on the device and sync when you reconnect.
- To back up your data, use Firestore's export or view it under Firestore Database > Data > `users`.
