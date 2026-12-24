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

Keep `sw.js` in the repo next to `index.html`. It only removes the saved-copy helper an earlier version
put on your phone, so the app always loads fresh from GitHub.

To update the app later: in the repo click **Add file → Upload files**, drag in the new `index.html`,
and click **Commit changes**. The new file replaces the old one. It can take up to 10 minutes to show up
on your phone.

## 2. Back Tap Shortcut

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

If it starts to slow down, close the extra Shipt Check tabs in Safari: each double-tap opens a new one.

## 3. Other ways in

- **📷 Screenshot**: take a normal screenshot, open the app, tap 📷 and pick it.
- **📋 Paste**: copy a screenshot (or text) and tap Paste.
- **Type it**: every number box is editable, and the verdict updates as you type.

## Your log and stats

- **Done** opens a form with the pay, the tip the offer showed, the minutes, and the miles driven
  (the app's estimate: to the store, the deliveries, and back). Fix anything before saving.
- **Tip came in later?** Tap the order in the log and change **Tip received**. You can also fix the
  date, store, minutes and miles there, or delete the order.
- **+ Add order** logs an order you forgot to time. It counts in your stats but not in the speed learning.
- **📊** opens your stats for today, this week (Monday to Sunday), this month or all time: $/hr, earnings,
  tips (including tips on offers that showed no est. tip), miles and $/mile, what's left after car costs
  (enter your cost per mile there), and your best stores, days and times of day.
- Orders logged before this update only have the offer's miles, so their miles read low until you edit them.
- **Backup:** your log lives only in Safari on your phone, and Safari can erase it if you don't open the app
  for a while. ⚙︎ Settings → **💾 Save backup** → pick **Save to Files** (or email it to yourself).
  **Restore backup** picks that file and adds back any orders that aren't already in the log (and your
  settings, if the log was empty). A yellow reminder shows in the log when you've never backed up, or when
  it's been a week and you've logged new orders since.

## How it decides

- Time = Shipt's estimate (adjusted to your real speed once you've timed 3+ orders)
  + drive to the store (if you're not there) + drive back.
- Drive back = offer miles × 80% for "Back to store", × 40% for "Next nearby", 0 for "Done / home".
  Drive time uses 30 mph. All of these can be changed in ⚙︎ Settings.
- Green at or above $25/hr, yellow at or above $20/hr (80%), red below.
- The estimated tip is counted in full, and the "Without tip" line shows the base-pay rate.
- Under $1 per total mile shows a yellow warning but doesn't change the color.
- Tap **Claimed** when you accept and **Done** when you're free again. That's how it learns your real speed.
