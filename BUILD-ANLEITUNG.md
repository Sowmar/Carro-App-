# Fahrtenbuch Generator → Mac-App (Tauri)

This turns your existing `index.html` app into a real macOS application
(`Fahrtenbuch Generator.app`) plus a `.dmg` installer. It keeps the online
features (OpenStreetMap address lookup and OSRM routing), so the Mac needs an
internet connection when loading the address pool and when the routing-check
box is on — exactly like the browser version.

---

## 1. One-time setup on your Mac

Open the **Terminal** app and install the two prerequisites.

### a) Xcode command-line tools (gives you a C compiler)
```
xcode-select --install
```
Click "Install" if a dialog appears, and wait for it to finish.

### b) Rust (the language Tauri's shell is written in)
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
Press Enter to accept the default option. When it finishes, close and reopen
Terminal (or run `source "$HOME/.cargo/env"`).

### c) Node.js
If you don't already have it, download the "LTS" installer from
https://nodejs.org and run it. Check it works:
```
node -v
```

---

## 2. Build the app

Unzip the project folder somewhere simple, e.g. your Desktop. Then in Terminal:

```
cd ~/Desktop/tauri-app
npm install
npm run tauri icon src-tauri/icons/icon.png
npm run build
```

The first build downloads and compiles dependencies and can take 5–15 minutes.
Later builds are much faster.

---

## 3. Where the app ends up

When the build finishes, look in:

```
src-tauri/target/release/bundle/
```

You'll find:
- `dmg/Fahrtenbuch Generator_1.0.0_aarch64.dmg`  ← double-click to install
- `macos/Fahrtenbuch Generator.app`              ← the app itself

Drag the `.app` into your **Applications** folder and you're done. It launches
like any normal Mac app, with the taxi icon in the Dock.

---

## 4. Live-preview while developing (optional)

To run the app without building the installer (faster, for testing changes):
```
npm run dev
```
Edit `src/index.html`, save, and the window reloads.

---

## 5. Opening it the first time (Gatekeeper)

Because the app isn't signed with an Apple Developer certificate, macOS may say
it "cannot be opened because the developer cannot be verified." To allow it:
**right-click the app → Open → Open**, or go to
**System Settings → Privacy & Security** and click "Open Anyway".

If you later want a fully signed/notarized app (no warning, distributable to
others), that needs a paid Apple Developer account ($99/yr) — ask and I'll add
the signing configuration.

---

## Notes
- All your data stays on the machine; only the map lookups go out to
  OpenStreetMap / OSRM, same as before.
- To update the app after changing the HTML, just replace `src/index.html`
  and run `npm run build` again.
- On an Intel Mac the `.dmg` filename will say `x64` instead of `aarch64`.
