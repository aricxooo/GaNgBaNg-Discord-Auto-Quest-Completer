# **GaNgBaNg**: Discord Quest Dashboard (Liquid Glass UI)

> **by aricxoo**

**GaNgBaNg** is a lightweight, self-contained Discord Quest helper script featuring a translucent **Liquid Glass UI** floating HUD, concurrent quest execution, automatic reward claiming, and a **Manual Claim** Markdown checklist for CAPTCHA-gated rewards.

> [!WARNING]
> **Disclaimer:** Using automation scripts in Discord may violate Discord's Terms of Service and can lead to account restrictions or enrollment blocks. Use at your own risk.

---

## Features

- **Liquid Glass UI**: Frosted translucent glass panel (`backdrop-filter`), draggable header, double-click collapse, and glossy pill controls.
- **Quest Picker & Filters**: Select/deselect quests, filter by reward type (`IN-GAME`, `AVATAR DECORATION`, `ORBS`, `OTHER`) or task type (`VIDEO`, `GAME`, `STREAM`, `ACTIVITY`, `ACHIEVEMENT`).
- **Supported Quest Types**
  - **Video (`WATCH_VIDEO`)**: Reports video watch progress at Discord's native cadence.
  - **Game (`PLAY_ON_DESKTOP`)**: Temporarily patches `RunningGameStore` on Discord Desktop/Canary/PTB.
  - **Stream (`STREAM_ON_DESKTOP`)**: Spoofs active stream metadata via `ApplicationStreamingStore`.
  - **Activity (`PLAY_ACTIVITY`)**: Sends activity heartbeats using an available DM or guild voice channel.
  - **Launch / Achievement Quests (`ACHIEVEMENT_IN_ACTIVITY`)**: Cannot be auto-completed by **GaNgBaNg**; launch-type quests must be launched and completed manually.
- **Auto-Claim + Manual Claim Markdown Tracker**
  - When **Auto-claim rewards** is enabled, rewards without CAPTCHA are claimed automatically.
  - Any reward that requires **CAPTCHA** or fails auto-claim is automatically marked in the **Manual Claim** drawer with:
    - Interactive checkboxes to track what you've claimed
    - **`Copy MD`** button to copy a Markdown checklist (`- [ ] Quest Name (CAPTCHA)`)
    - **`Open Quests`** button to jump straight to Discord's Quests page
- **Safe Re-Paste (`RUN_ID` Isolation)**: Pasting the script again cleanly shuts down the previous instance before starting a fresh one.
- **Rate-Limit Aware Queue**: Serializes `POST` requests with retry/backoff on `HTTP 429` and `5xx`.

---

## Files

| File | Description |
| --- | --- |
| [`gangbang.js`](gangbang.js) | Self-contained script ready to paste into Discord DevTools Console or Snippets. |

---

## How to Use

### Method 1: DevTools Snippets (Recommended, No Paste Truncation)
1. Copy the contents of [`gangbang.js`](gangbang.js).
   - Quick PowerShell copy:
     ```powershell
     Get-Content -Raw "gangbang.js" | Set-Clipboard
     ```
2. Open Discord (Desktop, PTB, or Canary) and press **`Ctrl + Shift + I`** to open DevTools.
3. Go to the **Sources** tab → **Snippets** (left sidebar) → **+ New snippet**.
4. Paste (`Ctrl + V`) and press **`Ctrl + Enter`** to run.

### Method 2: DevTools Console
1. Open DevTools (`Ctrl + Shift + I`) → **Console** tab.
2. If Discord shows a pasting warning, type `allow pasting` and press **`Enter`**.
3. Paste the contents of [`gangbang.js`](gangbang.js) and press **`Enter`**.

---

## Controls & Options

| Control | What it does |
| --- | --- |
| **Drag Header** | Move the floating panel anywhere on screen. |
| **Double-click Header** | Collapse/expand the panel. |
| **`STOP`** | Stops all running tasks, restores patched Discord stores, removes the UI, and clears `window.gangbangLock`. |
| **`HIDE`** (or **`Shift + .`**) | Hides/shows the panel without stopping running quests. |
| **`⚙` (Settings Icon)** | Opens filters & runtime options (works both before and after clicking `START`). |
| **Options Toggles** | `Auto-enroll in quests`, `Auto-claim rewards`, `Sound on completion`, `Random 1-30min delay between cycles`. |

---

## Troubleshooting / FAQ

- **Quests stay in `QUEUE` and Console shows `HTTP 429 (Too Many Requests)`:**
  - Discord rate-limits `POST /quests/{id}/enroll` when many quests are auto-enrolled back-to-back or the script is restarted repeatedly.
  - **Quick workaround:** Manually click **Accept Quest** on 2–3 quests inside Discord's Quests UI, then click `START` (or turn `Auto-enroll in quests` off). Already-accepted quests skip `/enroll` and start immediately.
- **`Achievement` quest aborted / `127.0.0.1:43210 ERR_CONNECTION_REFUSED`:**
  - Discord's Content Security Policy (CSP) blocks browser/Console scripts from calling `*.discordsays.com` directly, so `ACHIEVEMENT_IN_ACTIVITY` quests are skipped unless a Vencord native helper or local relay is running.
- **`Game` / `Stream` quests require Desktop app:**
  - Browser Discord (`discord.com/app`) cannot spoof desktop game/stream processes; use Discord Desktop, PTB, or Canary.

---

## License

[MIT](LICENSE)
