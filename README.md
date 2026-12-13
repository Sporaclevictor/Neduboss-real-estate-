# Neduboss Real Estate

**The whole website (public pages + admin panel) is the single file `index.html`.**
`vercel.json` is an optional 2nd file that adds extra browser-security headers on Vercel. `firestore.rules` is not uploaded to GitHub: you paste its text into the Firebase console (step B7).

- Public site: `https://YOUR-SITE.vercel.app/`
- Admin panel: `https://YOUR-SITE.vercel.app/#/admin`
- Until you add Firebase keys it runs in **demo mode** (sample data in your own browser only; admin login `admin@demo.com` / `admin123`).

---

## A. Put it on GitHub and Vercel
1. github.com → **New repository** → name `neduboss-real-estate` → choose **Private** → Create.
2. **Add file → Upload files** → drop `index.html` (and `vercel.json`) → Commit.
3. vercel.com → **Add New → Project** → import that repo → Framework **Other** → **Deploy**. (Vercel works with private repos.)

## B. Connect Firebase (database + admin login) – free
1. console.firebase.google.com → **Add project**.
2. **Firestore Database → Create database** (production mode).
3. **Authentication → Get started → Email/Password → Enable.** Then **Authentication → Settings → User actions →** untick **"Enable create (sign-up)"** if you see it, so nobody can register accounts.
4. **Project settings → Your apps → Web (`</>`)** → register → copy the config values.
5. On GitHub open `index.html` → pencil icon → find the block `id="nb-config"` near the top → paste your values between the quotes (only that block!) → Commit. Vercel redeploys by itself.
6. **Make yourself admin:** Authentication → **Users → Add user** (your email + a long strong password) → copy the **User UID**. Firestore → **Start collection** `admins` → Document ID = that UID → add a field `role` = `owner` → Save.
7. **Publish the security rules (important):** Firestore → **Rules** tab → delete everything → paste the whole contents of the file `firestore.rules` → **Publish**. (The same rules are also shown in Admin → Settings → Security.)
8. Sign in at `/#/admin`. Then Authentication → Settings → **Authorized domains** → add your Vercel and custom domain.

## C. Photo uploads – Cloudinary (free)
1. cloudinary.com → sign up → note **Cloud name**.
2. Settings → Upload → **Add upload preset** → **Signing mode: Unsigned** → set **Allowed formats** `jpg,png,webp`, a **max file size** (e.g. 8 MB) and a **folder** → Save.
3. Put cloud name + preset name into the `nb-config` block.

## D. First things to do in Admin
Settings (your photo, story, address, socials) → Bank accounts (**replace the sample with your real account**) → delete sample listings → add your own with real photos.

---

## Security – what is protected and what is up to you

Nobody can honestly promise "100%". This build uses every protection that applies to a site like this:

**Protected in the code (already done)**
- **Database rules run on Google's servers**, so visitors cannot bypass them: they can only *create* enquiries/bookings/payment notices/subscriptions with strict fields, types and size limits; they can never read, change or delete customer data. Everything else is denied by default.
- **Admin = Firebase login + an allow-list** (`admins` collection created by hand). Nobody can make themselves admin from the website.
- Admin session ends when the browser closes and **auto-signs-out after 30 min idle**.
- **Content-Security-Policy**: only this exact code may run; no injected scripts, no outside frames, no form hijacking. Verified in a browser.
- All visitor-supplied text is escaped (tested with script/HTML injection and a `javascript:` link – nothing runs). Receipt links must be `https://` Cloudinary/Firebase.
- Anti-clickjacking, HTTPS-only (via Vercel), strict referrer policy, spam trap on forms.
- No passwords or secret keys in the file. (Firebase web keys are *meant* to be public; the rules are what protect you.)

**Please do these yourself (this is where real-world break-ins happen)**
1. Turn on **2-step verification** on your Google (Firebase), GitHub and Vercel accounts.
2. Use a **long unique password** for the admin login. Never share it; remove staff when they leave (delete their user in Firebase).
3. Keep the GitHub repo **Private**.
4. **App Check** (blocks bots): Firebase → App Check → register web app with reCAPTCHA v3 → put the site key in `nb-config` (`appCheckSiteKey`) → **Enforce** for Firestore.
5. In Firebase → Firestore → **Usage / Budgets & alerts**: set a budget alert.
6. Pay only to the bank accounts shown in your admin; confirm a payment only after you see the money in the bank.
7. Re-publish the rules whenever you update the site (Admin → Settings → Security).

**Honest limits:** anyone can "View source" on any website, so the front-end code can't be hidden (your data can). The Firebase SDK is loaded from Google's CDN, so the site trusts Google's servers.

## Trade-offs of the single-file version
- Links look like `…/#/property/…` (works everywhere, but Google indexes mainly your homepage, and WhatsApp link previews show the site's general card rather than each listing's photo). If you later want clean per-listing URLs for Google and rich WhatsApp previews, ask for the multi-file version.
