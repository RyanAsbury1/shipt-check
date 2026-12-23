# Shipt Check — setup

## 1. Put it online (GitHub Pages, free, ~5 minutes)

1. Make a free account at github.com.
2. Click **+** (top right) → **New repository**. Name it `shipt-check`, set it to **Public**, click **Create repository**.
3. On the new repo page click **uploading an existing file**, drag in `index.html`, click **Commit changes**.
4. Still on the **repository** page (github.com/YOUR-USERNAME/shipt-check), click the **⚙ Settings** tab in the
   row of tabs at the top (Code · Issues · Pull requests · … · Settings). This is *not* the Settings in your
   profile-picture menu; that one only shows "Verified domains".
   In the left sidebar click **Pages**. Under "Build and deployment", set Source to **Deploy from a branch**,
   then under "Branch" pick **main** and **/(root)**, and click **Save**.
5. Wait about a minute. Your app will be at:
   `https://YOUR-USERNAME.github.io/shipt-check/`

Open that address in **Safari** on your iPhone and bookmark it, or keep it as an open tab.
Use Safari rather than "Add to Home Screen": the Shortcut opens Safari, and iOS keeps a Home Screen
web app's settings and log separate from Safari's.

Your settings and order log stay on your phone. Screenshots are read on the phone and never uploaded.

Also upload `sw.js` the same way (both files sit side by side in the repo). It keeps a saved copy of the
app on your phone so it opens instantly, even with weak signal.

To update the app later: in the repo click **Add file → Upload files**, drag in the new `index.html`
(and `sw.js` if it changed), and click **Commit changes**. The new files replace the old ones.
Because the phone opens its saved copy first, an update shows up on the **second** time you open the app
after uploading.

## 2a. Banner Shortcut (recommended)

Shows the verdict as a notification on top of Shipt, e.g. `🔴 PASS $12/hr · ~75 min · $0.70/mi`.
Safari never opens, so nothing slows down after repeated taps.

Open the app → ⚙︎ Settings → **🔔 Banner Shortcut setup**. It lists every step and has a **Copy** button
for each pattern and formula (built from your settings), so you paste them into Shortcuts instead of typing.
It also has an optional heading-home version for Triple Tap, and a box to try the formulas on offer text.

## 2b. Older: Back Tap Shortcut that opens the app in Safari

1. Open the **Shortcuts** app → **+** → name it **Shipt Check**.
2. Add **Take Screenshot**.
3. Add **Extract Text from Image** (input: Screenshot).
4. Add **URL Encode** (input: Text).
5. Add **Text** and type your address followed by `#ocr=`, for example
   `https://YOUR-USERNAME.github.io/shipt-check/#ocr=`
   then insert the **URL Encoded Text** variable right after it (no space).
   The app's ⚙︎ Settings screen shows this address with a Copy button.
6. Add **Open URLs** (input: Text).
7. iPhone **Settings → Accessibility → Touch → Back Tap → Double Tap** → choose **Shipt Check**.

Now, with a Shipt offer on screen: double-tap the back of the phone → Safari opens with the verdict →
swipe back to Shipt and claim (or don't).

## 3. Other ways in

- **📷 Screenshot**: take a normal screenshot, open the app, tap 📷 and pick it.
- **📋 Paste**: copy a screenshot (or text) and tap Paste.
- **Type it**: every number box is editable, and the verdict updates as you type.

## How it decides

- Time = Shipt's estimate (adjusted to your real speed once you've timed 3+ orders)
  + drive to the store (if you're not there) + drive back.
- Drive back = offer miles × 80% for "Back to store", × 40% for "Next nearby", 0 for "Done / home".
  Drive time uses 30 mph. All of these can be changed in ⚙︎ Settings.
- Green at or above $25/hr, yellow at or above $20/hr (80%), red below.
- The estimated tip is counted in full, and the "Without tip" line shows the base-pay rate.
- Under $1 per total mile shows a yellow warning but doesn't change the color.
- Tap **Claimed** when you accept and **Done** when you're free again. That's how it learns your real speed.
