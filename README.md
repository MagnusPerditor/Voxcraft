# Voxcraft

A Minecraft-style voxel world in a single web page: explore endless biomes, mine down through the ore layers, farm, craft, forge weapons and armor, and trade and take quests in villages and towns. Runs on desktop, phones/tablets (touch controls) and Meta Quest 2 (WebXR VR).

## Play

- **Desktop / Quest 2:** open the GitHub Pages site (Settings → Pages → *Deploy from a branch* → `main` / root). VR needs https, which Pages provides; in the Quest Browser press **Enter VR**.
- **iPhone / iPad:** open the Pages site in Safari → Share → **Add to Home Screen**. It runs full screen with its own icon and works offline after the first load.
- **Android:** download the APK from the latest *Android APK* run under the **Actions** tab (artifact `Voxcraft-apk`), or use Add to Home Screen in Chrome.
- **Locally:** any static file server, e.g. `python -m http.server`, then open `http://localhost:8000`.

## Controls

| | Desktop | Touch | Quest 2 |
|---|---|---|---|
| Move / look | WASD + mouse | left-thumb joystick · drag with right thumb | left stick · right stick snap-turns |
| Jump | Space | Jump button | A |
| Sneak / sprint | hold Shift / Ctrl | Sneak button / push the stick all the way | click left stick |
| Mine / attack | hold left mouse | hold Mine, or hold on the screen | hold right grip (or swing your hand) |
| Place / use / eat | right mouse | tap the screen or Use | right trigger |
| Hotbar | 1-9 / wheel | tap a slot | B / Y |
| Inventory · character · quests | E · C · J | 🎒 · 👤 | X |

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | the whole game (HTML + JS) |
| `three.module.js` | three.js r160, bundled so the game works offline |
| `manifest.webmanifest`, `sw.js`, `icons/` | installable web app + offline cache (bump `VERSION` in `sw.js` on each release) |
| `android/` | Android WebView wrapper; the workflow copies the game in and builds the APK |
| `.github/workflows/android-apk.yml` | builds the APK on every push that changes the game |

## Saving

- The world autosaves every 20 seconds, when you pause, and when you switch away from the app. Saves stay on each device (no sync).
- **iPhone/iPad:** play from the Home Screen icon, not a Safari tab. Home Screen web apps keep their data; Safari tabs can lose site data after about 7 days unused. The Home Screen app and Safari keep separate worlds.
- **Updates:** when a new version is pushed, the game shows *New version ready → Update now* (it saves first, then reloads). Never delete the Home Screen app to update; that deletes its world.
- **Backups / moving a world:** title screen → **Export save** (on phones this opens the share sheet: *Save to Files* puts it in iCloud Drive) and **Import save** to load it on another device.
