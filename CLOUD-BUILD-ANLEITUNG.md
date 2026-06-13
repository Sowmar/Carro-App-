# Build your .dmg in the cloud (no Terminal, no Mac needed to build)

GitHub will compile the Mac app on its own macOS servers and give you a
`.dmg` to download. You only click in the browser.

---

## Step 1 — Create a free GitHub account
Go to https://github.com and sign up (free). Verify your email.

## Step 2 — Create a new repository
1. Click the **+** in the top-right → **New repository**.
2. Name it e.g. `fahrtenbuch-generator`.
3. Leave it **Public** or **Private** (either works).
4. Click **Create repository**.

## Step 3 — Upload the project files
1. On the new repo page, click **"uploading an existing file"**
   (the link in the "Quick setup" box), or go to
   **Add file → Upload files**.
2. Unzip the project folder I gave you on your computer.
3. Drag **everything inside** the `tauri-app` folder into the browser
   upload area — including the hidden `.github` folder.
   - IMPORTANT: the `.github` folder must be uploaded. If your computer
     hides it, in the GitHub upload box you can drag the folder contents in;
     on macOS press **Cmd+Shift+.** in Finder to show hidden folders.
4. Scroll down, click **Commit changes**.

The structure in the repo should look like:
```
.github/workflows/build-macos.yml
package.json
src/index.html
src-tauri/...
BUILD-ANLEITUNG.md
```

## Step 4 — Run the build
1. Click the **Actions** tab at the top of your repo.
2. If asked, click **"I understand my workflows, enable them"**.
3. You should see **"Build macOS App"**. Click it.
4. Click **Run workflow → Run workflow** (green button).
   - It may also have started automatically after your upload.
5. Wait ~10–20 minutes. A yellow dot means running, green check means done.

## Step 5 — Download your .dmg
1. Click the finished (green ✓) workflow run.
2. Scroll to the **Artifacts** section at the bottom.
3. Click **Fahrtenbuch-Generator-macOS** to download a `.zip`.
4. Unzip it — inside is your `.dmg` (and the `.app`).

## Step 6 — Install on your Mac
1. Double-click the `.dmg`, drag the app to **Applications**.
2. First launch: **right-click the app → Open → Open** (because it isn't
   signed with a paid Apple Developer certificate).

---

## Updating later
Change `src/index.html` in the repo (Add file → Upload files, replace it),
commit, and the build runs again automatically. Download the new `.dmg`
from Actions.

## Want no security warning?
A fully signed/notarized app that opens with no warning needs a paid Apple
Developer account ($99/yr) plus signing secrets added to the repo. Ask and
I'll provide that version of the workflow.
