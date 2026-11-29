# Raahe as an app: steps

## Step 1: Update the Google Apps Script (2 files)
1. In Apps Script, replace **Code** with `Raahe_App/Code.gs` and **App** with `Raahe_App/App.html`, then click 💾 **Save**.
   This lets the app open inside the Raahe app.
2. Go to **Deploy → Manage deployments → ✏️ → Version: New version → Deploy**. The link stays the same.

## Step 2: Put the start page on GitHub (free, about 10 minutes)
1. Create a free account at **github.com**. Pick a short username, e.g. `raahe-ekam`. You will use it below.
2. Click **+ → New repository**:
   - **Repository name:** exactly `<your-username>.github.io`, e.g. `raahe-ekam.github.io`. This exact name is required for the Android app.
   - **Public**, then click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
   - Drag in **everything inside this `Raahe_GitHub_Pages` folder**: `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `offline.html` and the `icons` folder.
   - Don't upload `HOW_TO_PUBLISH.md`, which is just these steps.
   - Click **Commit changes**.
4. **The two hidden items** (the dot means they don't show up in the drag-and-drop above):
   - Click **Add file → Create new file**, type the name `.nojekyll`, leave it empty, and click **Commit**.
   - Click **Add file → Create new file**, type the name `.well-known/assetlinks.json`, put `[]` inside, and click **Commit**. Step 3 replaces this.
5. Go to **Settings → Pages → Branch: main / (root) → Save**. After 1–2 minutes the start page is live at
   `https://<your-username>.github.io`
6. **Check the app link** in `config.js`. It must match **Raahe App → 3. Show app link** in the Google Sheet exactly.
   If it's different, edit `config.js` on GitHub (✏️ pencil), paste the right link, and commit.
7. Open `https://<your-username>.github.io` on your phone. You should see the burgundy Raahe screen, then the app.

## Step 3: Android app (APK)
Send me your GitHub page address (`https://<your-username>.github.io`). Then one of these:
- **A. I build the APK on this PC.** I download the Android build tools (about 600 MB) and accept Google's Android SDK licence on your behalf.
- **B. You build it on pwabuilder.com** (no downloads):
  1. Enter your GitHub page address and click **Start**.
  2. Click **Package for stores → Android → Generate package**.
  3. Package ID: `io.github.<your-username>.raahe`. App name: **Raahe by Ekam**. Short name: **Raahe**. Signing key: **Create new**.
  4. Download the zip. It contains the **.apk**, an **assetlinks.json**, and the **signing key**. Keep the signing key safe; updates need it.

Either way, the generated **assetlinks.json** replaces `.well-known/assetlinks.json` on GitHub. That removes the browser bar so the app opens full screen.

**Installing:** send the `.apk` on WhatsApp. On the phone, tap it, allow **Install unknown apps** once, then tap **Install**.

## iPhone
Apple doesn't allow APK files. On iPhone:
1. Open `https://<your-username>.github.io` in **Safari**.
2. Tap **Share ⬆ → Add to Home Screen → Add**.

The **Raahe** icon appears on the home screen and opens full screen like an app.
A real App Store app needs an Apple Developer account (US$99 a year) plus Apple's review.
