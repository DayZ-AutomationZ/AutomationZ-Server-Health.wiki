# AutomationZ Server Health with (optional) discord webhook [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/R6R51QD7BU)
[![Dashboard_Server_Health.png](https://i.postimg.cc/c46CBGny/Dashboard_Server_Health.png)](https://postimg.cc/mtfTTqj8)

**AutomationZ Server Health** is a lightweight desktop tool that monitors your server logs (via FTP/FTPS or local files) and summarizes **errors**, **warnings**, and **crash hits** — with optional **Discord webhook alerts**.

Created by **Danny van den Brande** (DayZ-AutomationZ)

---

## Why this exists (and why it’s handy)

If you run one server it’s already annoying to keep checking logs…  
If you run multiple servers (or multiple game instances), it becomes a routine: download logs, search for errors, check crashes, repeat.

This tool automates the “boring part”:

- Pull the log(s) you care about
- Scan for problems
- Show the important lines in one place
- Notify you on Discord if you want

It’s **not DayZ-specific** — DayZ is just the reason it was built.

---

## What it does

- ✅ Supports **multiple profiles** (servers) using FTP or FTPS
- ✅ Supports **multiple watches** (logs to monitor) per profile
- ✅ “Fetch Now” to scan on demand
- ✅ “Start Monitor” to run continuously (tick-based)
- ✅ Health summary:
  - errors count
  - warnings count
  - crash hits count
  - last crash line detected
- ✅ Optional Discord webhook notifications:
  - fetch started
  - fetch success summary
  - fetch failures
  - errors/crash hits detected (configurable)

---

## What it does NOT do

- ❌ It does **NOT** modify server files
- ❌ It does **NOT** restart your server (only reads logs)
- ❌ It does **NOT** “fix” errors — it surfaces them faster

---

## Quick start

1. **Run the app**
   - Windows: run `run_windows.bat`
   - Linux/macOS: run `run_linux_mac.sh`

2. **Create a Profile**
   - Tab: **Profiles**
   - Add your FTP/FTPS host + login
   - Set **Remote root** (example for many DayZ hosts: `/dayzstandalone`)

3. **Add Watches (logs to monitor)**
   - Tab: **Watches**
   - Choose:
     - **Source** = `ftp` or `local`
     - **Path** = remote file path (FTP) or full local file path (local)
     - **Kind** = `log` or `crash` (use what makes sense for your setup)

4. **Fetch Now**
   - Tab: **Dashboard**
   - Click **Fetch Now** to pull + scan logs immediately

5. **Start Monitor (optional)**
   - Click **Start Monitor** to scan automatically every tick interval

---

## Clear Events behavior (important)

The **Recent Events** panel is designed to show **problems**.

- If your logs contain **no new errors/warnings/crash hits**, you may see:
  - “No events yet (no warnings/errors detected).”
- After clicking **Clear Events**, the list is emptied.
  - If the next fetch finds **nothing**, there will be nothing to display — that’s expected.

---

## Discord Webhook

Go to **Settings** and add your Discord webhook URL.

Tips:
- If Discord returns **403 Forbidden**, it usually means:
  - wrong webhook URL
  - webhook was deleted/rotated
  - the channel/webhook permissions changed

Use the **Test Discord Webhook** button to verify quickly.

---

## Auto-created folders

These folders are created automatically on first run (or when needed):

- `logs/` – application logs
- `reports/` – scan summaries / report outputs (if enabled by your build)
- `log_cache/` – local cached copies of downloaded logs

You don’t need to create them manually.

---

## DayZ: example watches (copy/paste)

See: **docs/LOG_PRESETS.md** for ready-to-copy examples.

---

## Buttons

- **Test Connection**  
  Tests FTP/FTPS login for the currently selected profile.

- **Fetch Now**  
  Downloads the enabled watches and scans them immediately.

- **Start Monitor / Stop**  
  Runs the same scan automatically every tick interval (see Settings).

## Health Summary

- **Status**: Stable / Warning / Error (based on findings)
- **Last crash**: last crash line detected (if any)
- **Crash hits (7d)**: crash patterns detected recently (simple rolling count)

## Recent Events

Shows only the important lines (warnings/errors/crash hits).  
If there are no problems, you’ll see a “No events” message — that’s normal.

[![Dashboard_Server_Health.png](https://i.postimg.cc/c46CBGny/Dashboard_Server_Health.png)](https://postimg.cc/mtfTTqj8)
# Dashboard

The Dashboard is where you run scans and see the overall health.

## Buttons

- **Test Connection**  
  Tests FTP/FTPS login for the currently selected profile.

- **Fetch Now**  
  Downloads the enabled watches and scans them immediately.

- **Start Monitor / Stop**  
  Runs the same scan automatically every tick interval (see Settings).

## Health Summary

- **Status**: Stable / Warning / Error (based on findings)
- **Last crash**: last crash line detected (if any)
- **Crash hits (7d)**: crash patterns detected recently (simple rolling count)

## Recent Events

Shows only the important lines (warnings/errors/crash hits).  
If there are no problems, you’ll see a “No events” message — that’s normal.

[![Profiles_Server_Health.png](https://i.postimg.cc/sfT1Wgv3/Profiles_Server_Health.png)](https://postimg.cc/mhFbfRYn)
# Profiles

A **Profile** is one server connection (FTP or FTPS).

## Fields

- **Name**: friendly label (example: `The Long Hunt`)
- **Host / Port / Username / Password**: your FTP credentials
- **Use FTPS**: enable if your host uses FTP over TLS
- **Remote root**: the base folder the app will use

### Remote root examples

Many DayZ hosts use:

- `/dayzstandalone`

If you set the root to `/dayzstandalone`, and your watch path is `profiles/server_console.log`,
the app reads:

- `/dayzstandalone/profiles/server_console.log`

## Tips

- Keep one profile per server (or per game instance).
- Use “Set Active” to control which profile is used on the Dashboard by default.

[![Watches_Server_Health.png](https://i.postimg.cc/BQtbBf1R/Watches_Server_Health.png)](https://postimg.cc/JGVRRgxQ)
# Watches

A **Watch** is one log file (or crash file) you want to monitor.

## Fields

- **Name**: label you’ll recognize later
- **Enabled**: only enabled watches are scanned
- **Source**
  - `ftp` = download from the server
  - `local` = read from a local file path
- **Path**
  - FTP: path relative to the profile root
  - Local: full absolute path
- **Kind**
  - `log` = normal log scanning
  - `crash` = crash scanning (depends on how you want to classify it)

## Best practice

Start simple:
- Add **one** watch you know exists (verify in FileZilla)
- Fetch Now
- Then add more watches


[![Settings_Server_Health.png](https://i.postimg.cc/kMTDSgBn/Settings_Server_Health.png)](https://postimg.cc/23BzRmQJ)
# Settings

## App

- **FTP timeout (seconds)**  
  How long the app waits for FTP/FTPS operations.

- **Monitor tick (seconds)**  
  How often the automatic monitor runs when enabled.

- **Auto-start monitor on launch**  
  Starts monitoring automatically when you open the app.

## Discord Webhook

You can enable Discord alerts for:
- fetch start
- fetch success summary
- failures
- errors/crash hits

Use **Test Discord Webhook** to verify.

[![Discord_Server_Health.png](https://i.postimg.cc/SNjRfbzw/Discord_Server_Health.png)](https://postimg.cc/yk4775jP)
Discord Webhook Example.

# FAQ

## “I clicked Clear Events and now I don’t see anything”
That’s normal if your next fetch finds **no new warnings/errors/crash hits**.  
This app is meant to show *problems*. If there are no problems, the event list stays empty.

## Discord webhook returns 403 Forbidden
Common causes:
- Wrong webhook URL
- Webhook was deleted/rotated
- Permissions/channel changed

Use the **Test Discord Webhook** button to confirm.

## Where do logs / cache folders come from?
They are created automatically:
- `logs/`
- `reports/`
- `log_cache/`

## Is this DayZ-only?
No. It can monitor **any** server logs you can reach via FTP/FTPS or local file paths.




