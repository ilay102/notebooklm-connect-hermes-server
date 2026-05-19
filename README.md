# notebooklm-headless-login

> Fix `notebooklm login` on a headless Linux VPS — solve the Xvfb crash and EOFError using a virtual display, noVNC, and a Playwright script that auto-detects login and saves the session.

---

## The Problem

When you run `notebooklm login` on a headless VPS, you hit two walls simultaneously:

1. **No display** — Playwright/Chromium crashes with `Xvfb failed to start` because there is no framebuffer.
2. **EOFError on stdin** — Even if the browser launches, the CLI waits for an interactive `ENTER` keypress (`input("[Press ENTER when logged in] ")`), which immediately throws `EOFError: EOF when reading a line` when stdin is not a real TTY (e.g., inside a background job, a Claude Code `!` command, or any non-interactive shell).

This guide solves both problems by:
- Creating a **virtual display** with Xvfb and exposing it via noVNC so you can see and interact with the browser from any local web browser.
- Replacing the interactive ENTER prompt with a **Playwright script** that automatically detects a successful Google login and saves the session — no keypress needed.

---

## Prerequisites

- A Linux VPS (Ubuntu 22.04+ recommended) with root or sudo access
- `pipx` installed (`apt install pipx` or `pip install pipx`)
- `notebooklm-py` installed (`pipx install notebooklm-py`)
- Port `6080` open in your server's firewall (for noVNC)
- A Google account for NotebookLM

---

## Step 1 — Install Playwright Browser Dependencies

```bash
~/.local/share/pipx/venvs/notebooklm-py/bin/python -m playwright install chromium
~/.local/share/pipx/venvs/notebooklm-py/bin/python -m playwright install-deps
```

---

## Step 2 — Install Virtual Display & VNC Packages

```bash
apt-get install -y x11vnc xvfb novnc websockify
```

| Package | Role |
|---|---|
| `xvfb` | Creates an in-memory virtual framebuffer (the "fake monitor") |
| `x11vnc` | Reads that framebuffer and serves it as a VNC stream |
| `websockify` | Bridges the VNC TCP stream to a WebSocket so browsers can connect |
| `novnc` | The browser-based VNC client (HTML/JS served by websockify) |

---

## Step 3 — Start the Virtual Display Stack

Run each of these in the background (or in a `tmux`/`screen` session for persistence):

```bash
# Remove any stale lock files from previous runs
rm -f /tmp/.X1-lock

# 1. Start the virtual framebuffer on display :1
Xvfb :1 -screen 0 1280x1024x24 &

# 2. Start the VNC server (no password — localhost only)
x11vnc -display :1 -forever -nopw -listen localhost -xkb &

# 3. Start the noVNC WebSocket bridge on port 6080
websockify --web /usr/share/novnc/ 6080 localhost:5900 &
```

> **Security note:** `x11vnc` is bound to `localhost` only, so external clients cannot reach it directly. noVNC on port 6080 is the only externally exposed service. Consider adding firewall rules or SSH port-forwarding (`ssh -L 6080:localhost:6080 user@<YOUR_SERVER_IP>`) to restrict access further.

Verify all three are running:

```bash
ps aux | grep -E "Xvfb|x11vnc|websockify" | grep -v grep
```

---

## Step 4 — Write the Auto-Save Session Script

This script replaces the broken interactive ENTER prompt. It:
1. Launches Chromium on the virtual display using the `notebooklm-py` browser profile
2. Navigates to NotebookLM
3. Polls every 3 seconds until Google login is detected
4. Saves `storage_state.json` automatically — no keypress required

Save this as `/tmp/auto_save_session.py`:

```python
import os
import sys
import time

# Point to the notebooklm-py virtual environment's site-packages
sys.path.insert(
    0,
    "/root/.local/share/pipx/venvs/notebooklm-py/lib/python3.12/site-packages",
)

from playwright.sync_api import sync_playwright

PROFILE_DIR    = "/root/.notebooklm/profiles/default/browser_profile"
STORAGE_PATH   = "/root/.notebooklm/profiles/default/storage_state.json"
NOTEBOOKLM_URL = "https://notebooklm.google.com/"

os.makedirs(os.path.dirname(STORAGE_PATH), exist_ok=True)

# Remove stale Chromium singleton locks so launch doesn't block
for lock in ("SingletonLock", "SingletonCookie", "SingletonSocket"):
    lock_path = os.path.join(PROFILE_DIR, lock)
    if os.path.exists(lock_path):
        os.remove(lock_path)

with sync_playwright() as p:
    context = p.chromium.launch_persistent_context(
        PROFILE_DIR,
        headless=False,
        args=["--no-sandbox", "--disable-setuid-sandbox"],
    )
    page = context.new_page()
    page.goto(NOTEBOOKLM_URL)

    print("Waiting for you to log in via noVNC... (checking every 3s)")
    while True:
        url   = page.url
        title = page.title()
        print(f"  URL: {url}  |  Title: {title}")

        # Detect successful login: on NotebookLM domain and NOT on the sign-in page
        if "notebooklm.google.com" in url and "Sign in" not in title:
            print("Logged in! Saving session...")
            context.storage_state(path=STORAGE_PATH)
            print(f"Session saved to {STORAGE_PATH}")
            context.close()
            break

        time.sleep(3)
```

> **Python version note:** Adjust the `python3.12` path segment to match your installed version. Check with:
> ```bash
> ls ~/.local/share/pipx/venvs/notebooklm-py/lib/
> ```

---

## Step 5 — Open noVNC in Your Browser

Open the following URL in your local browser, replacing `<YOUR_SERVER_IP>` with your VPS's public IP:

```
http://<YOUR_SERVER_IP>:6080/vnc.html?autoconnect=true
```

You should see a blank virtual desktop. The Chromium window will appear there once the script starts.

---

## Step 6 — Run the Script and Log In

On the server, run the script with the virtual display set:

```bash
DISPLAY=:1 ~/.local/share/pipx/venvs/notebooklm-py/bin/python /tmp/auto_save_session.py
```

You will see output like:

```
Waiting for you to log in via noVNC... (checking every 3s)
  URL: https://accounts.google.com/...  |  Title: Sign in - Google Accounts
  URL: https://accounts.google.com/...  |  Title: Sign in - Google Accounts
```

Switch to your browser's noVNC tab and complete the Google sign-in in the Chromium window. Once you reach the NotebookLM homepage, the script detects it automatically:

```
  URL: https://notebooklm.google.com/  |  Title: NotebookLM
Logged in! Saving session...
Session saved to /root/.notebooklm/profiles/default/storage_state.json
```

---

## Step 7 — Verify Authentication

```bash
notebooklm list
```

Expected output — a table of your notebooks:

```
                              Notebooks
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━┳━━━━━━━━━━━━┓
┃ ID                         ┃ Title                      ┃ Owner ┃ Created    ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━╇━━━━━━━━━━━━┩
│ ...                        │ My Notebook                │ me    │ 2026-...   │
...
```

If you see `Not logged in`, the session file wasn't written — re-run the script and wait until the full NotebookLM homepage loads.

---

## Bonus — Install the NotebookLM Skill for Claude Code

If you're connecting NotebookLM to an AI agent running on Claude Code (e.g., Hermes), install the native skill:

```bash
notebooklm skill install
```

This drops a `SKILL.md` into your Claude Code user skills directory. Claude Code picks it up automatically on the next run, giving your agent full knowledge of how to use the `notebooklm` CLI (listing notebooks, adding sources, generating podcasts/reports, etc.).

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Xvfb failed to start` | Remove stale lock: `rm -f /tmp/.X1-lock` |
| noVNC asks for a VNC password | Restart x11vnc with `-nopw`: `pkill -9 x11vnc && x11vnc -display :1 -forever -nopw -listen localhost -xkb &` |
| Black screen in noVNC | Chromium closed — re-run the Python script |
| `EOFError: EOF when reading a line` | Do **not** use `notebooklm login` in non-interactive shells; use `auto_save_session.py` instead |
| `Page title: Sign in` after script exits | Script saved before login completed — wait for the NotebookLM homepage to fully render |
| Session expires later | Re-run Steps 5–6. Sessions typically last weeks unless Google invalidates them. |

---

## How It Works

```
Local Browser
     │  HTTP (port 6080)
     ▼
 websockify / noVNC      ← translates WebSocket ↔ VNC TCP
     │  VNC (port 5900, localhost only)
     ▼
   x11vnc               ← reads the virtual framebuffer
     │
     ▼
   Xvfb :1              ← in-memory display (no physical monitor needed)
     │  DISPLAY=:1
     ▼
  Chromium (Playwright) ← auto_save_session.py launches this
     │  navigates to
     ▼
 NotebookLM / Google Login
     │  on success
     ▼
 storage_state.json     ← saved automatically, no ENTER required
```

---

## License

MIT
